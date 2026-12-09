[12/9/26 4:41 PM] Instinct: # AuthApi

A small auth API in ASP.NET Core. Users register, log in with an email and password, and get a JWT they can use on protected endpoints. Access tokens are short-lived and get replaced using a refresh token that rotates on every use, and some endpoints need the Admin role.

I built this as a practice project to work through the parts of auth that tutorials skip: what happens when an access token expires, and what a stolen refresh token can actually do.

## Features

- Register with email and password. Passwords are hashed with ASP.NET Core's `PasswordHasher<T>` and never stored or logged in plain text.
- Log in and get an access token (15 minutes) plus a refresh token (7 days).
- Refresh the pair. The refresh token you send gets revoked and a new one comes back, so each token works exactly once.
- Log out, which revokes the refresh token it is given.
- `GET /me` returns the id, email and role from the token claims.
- `GET /admin/users` lists every user. Admin only.

## Tech stack

- ASP.NET Core Web API on .NET 10
- EF Core with SQLite (`auth.db`, created on first run)
- JWT bearer auth from `Microsoft.AspNetCore.Authentication.JwtBearer`
- `PasswordHasher<User>` from `Microsoft.Extensions.Identity.Core`, which is the hashing part of ASP.NET Identity without the rest of it
- OpenAPI document, development only

## How to run

You need the .NET 10 SDK. If you want to handle migrations yourself, also `dotnet tool install --global dotnet-ef --version "10.*"`.

```
git clone https://github.com/MohammedAtaaaa/AuthApi.git
cd AuthApi
```

### Put the JWT key in user secrets

The signing key is the one value that must stay out of the repo. Anything in `appsettings.json` is committed, so a key there is a key on GitHub, and anyone who reads it can mint tokens this API will accept. `appsettings.json` therefore keeps `"Jwt:Key": ""` as an empty placeholder, and the real key goes into user secrets, which are stored outside the project folder.

Run these inside the project folder, the one with `AuthApi.csproj` in it:

```
dotnet user-secrets set "Jwt:Key" "$(openssl rand -base64 64)"
dotnet user-secrets list
```

The second command should print `Jwt:Key = <your key>`. `openssl rand -base64 64` gives 64 random bytes, base64-encoded, comfortably above the 256 bits HS256 needs. On Windows PowerShell:

```
dotnet user-secrets set "Jwt:Key" ([Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(64)))
```

No `dotnet user-secrets init` needed here. `AuthApi.csproj` already has a `UserSecretsId`, which is how the tool knows which file to write. On Linux and macOS that file is `~/.microsoft/usersecrets/fc23641d-f342-4c96-8f81-587d377de4b4/secrets.json`, on Windows it sits under `%APPDATA%\Microsoft\UserSecrets\`.

### Start it

```
dotnet run
```

It listens on `http://localhost:5251`. Migrations run at startup, so `auth.db` is created the first time. Skip the secrets step and the app still starts, but the first login comes back as a 500 because the signing key is empty.

When you change the model, add a migration and restart:

```
dotnet ef migrations add SomethingDescriptive
dotnet ef database update
```
[12/9/26 4:41 PM] Instinct: ## Endpoints

| Method | Route | Auth | Body | Returns |
| --- | --- | --- | --- | --- |
| POST | `/auth/register` | no | `{ email, password }` | 200 `{ id, email }`, 400 for a bad email or a password under 8 characters, 409 if the email is taken |
| POST | `/auth/login` | no | `{ email, password }` | 200 `{ accessToken, refreshToken }`, 401 for wrong credentials |
| POST | `/auth/refresh` | no | `{ refreshToken }` | 200 a new `{ accessToken, refreshToken }`, 401 if the token is unknown, expired or already used |
| POST | `/auth/logout` | no | `{ refreshToken }` | 204 |
| GET | `/me` | Bearer | none | 200 `{ id, email, role }`, 401 without a valid token |
| GET | `/admin/users` | Bearer, Admin role | none | 200 an array of `{ id, email, role, createdAt }`, 401 without a token, 403 without the role |

The curl examples below are from a local run.

**Register**

```
curl -i -X POST http://localhost:5251/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"test@test.com","password":"Passw0rd!"}'
```

```
HTTP/1.1 200 OK
{"id":1,"email":"test@test.com"}
```

**Login**

```
curl -s -X POST http://localhost:5251/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"test@test.com","password":"Passw0rd!"}'
```

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "k3Jk9Q..."
}
```

The rest of the examples use shell variables, so set those first:

```
ACCESS=$(curl -s -X POST http://localhost:5251/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"test@test.com","password":"Passw0rd!"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['accessToken'])")

REFRESH=$(curl -s -X POST http://localhost:5251/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"test@test.com","password":"Passw0rd!"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['refreshToken'])")
```
[12/9/26 4:41 PM] Instinct: **Refresh**

Keep the token you have now, send it, and read the new pair out of the response:

```
OLD_REFRESH=$REFRESH

PAIR=$(curl -s -X POST http://localhost:5251/auth/refresh \
  -H 'Content-Type: application/json' \
  -d "{\"refreshToken\":\"$OLD_REFRESH\"}")

echo "$PAIR"
```

```json
{"accessToken":"eyJ...","refreshToken":"..."}
```

That call revoked `$OLD_REFRESH`. Move the new pair into the variables so the rest of the examples use the live ones:

```
ACCESS=$(echo "$PAIR" | python3 -c "import sys,json;print(json.load(sys.stdin)['accessToken'])")
REFRESH=$(echo "$PAIR" | python3 -c "import sys,json;print(json.load(sys.stdin)['refreshToken'])")
```

Now send the revoked one again. This is what a replay looks like:

```
curl -i -X POST http://localhost:5251/auth/refresh \
  -H 'Content-Type: application/json' \
  -d "{\"refreshToken\":\"$OLD_REFRESH\"}"
```

```
HTTP/1.1 401 Unauthorized
"Invalid refresh token"
```

**Who am I**

```
curl -s http://localhost:5251/me -H "Authorization: Bearer $ACCESS"
```

```
{"id":"1","email":"test@test.com","role":"User"}
```

`id` is a string here because it is read from a claim, and claim values are always strings.

**Logout**

```
curl -i -X POST http://localhost:5251/auth/logout \
  -H 'Content-Type: application/json' \
  -d "{\"refreshToken\":\"$REFRESH\"}"
```

```
HTTP/1.1 204 No Content
```

This revokes the refresh token you sent it. The one in `$REFRESH` is the live one from the refresh above, so after this the client has nothing left to renew with, and sending it to `/auth/refresh` returns 401. Any access token already handed out keeps working until it expires, which is the reason for keeping them short.

**Admin list**

```
curl -i http://localhost:5251/admin/users -H "Authorization: Bearer $ACCESS"
```

With a normal user token that returns `403 Forbidden`. There is no endpoint for promoting someone to admin, so for local testing change the role in the database and log in again:

```
python3 -c "import sqlite3;c=sqlite3.connect('auth.db');c.execute(\"UPDATE Users SET Role='Admin' WHERE Email='test@test.com'\");c.commit()"
```

Then log in again and repeat the call. The old token still says `User`, because the role comes from the token and not from the database.

```
HTTP/1.1 200 OK
[{"id":1,"email":"test@test.com","role":"Admin","createdAt":"2026-12-09T14:01:35.1234567Z"}]
```
[12/9/26 4:41 PM] Instinct: ## Security notes

### The login error is the same for a wrong email and a wrong password

Both return `401` with `"Invalid email or password"`. If the API answered "no user with that email" for an unknown address, anyone could feed it a list of emails and learn which ones have accounts. That is half of a login attack done for free, and it also tells you who your users are. One message for both cases says nothing useful.

### The access token is short on purpose

A JWT is trusted because of its signature, not because the server looked it up, so nothing can revoke one that has already been handed out. Logout kills the refresh token, but an access token stays valid until its `exp` passes. Fifteen minutes caps how long a stolen token is useful, and the client gets a fresh one with the refresh token when it runs out.

Roles work the same way. The role is inside the token, so changing a user's role in the database does nothing to tokens already issued. The user keeps the old role until the current token expires and they log in or refresh again.

### The refresh token is not a JWT

It is 64 random bytes, base64-encoded, stored in the `RefreshTokens` table. A JWT would be self-contained and signed, which is the wrong shape for something that has to be revocable: the server looks it up anyway to know whether it has been used, so a signature buys nothing. Random bytes also mean there is nothing to decode if one leaks. No user id, no email, no expiry claim inside.

## What is not implemented yet

- Refresh tokens are stored as plain text. If `auth.db` leaks, every live session in it is usable by whoever has the file. Storing a SHA-256 hash of the token and looking it up by hash is the fix, so the database never holds a value that works on its own.
- A replayed refresh token does not kill the chain. Sending a used token gets a 401 and that is all. If someone steals a token and uses it, the real user's next refresh also fails, but the thief's freshly issued token keeps working. Revoking the whole family on a replay is what a production setup does, since a replay means two parties hold the same token.
- No rate limiting. `/auth/login` and `/auth/register` take as many requests as you send them, so nothing slows down password guessing or bulk signups.

Smaller gaps: no email verification, no password reset, no account lockout, no tests.