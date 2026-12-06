[Русский](API.md) · **English**

# Game Coordinator API

Documentation for the self-hosted backend of NextClient CS 1.6: the client talks to your server,
you implement the `/gc` endpoint and the methods below.

Every method states the client version it is available from.

## Basics

- **Base URL:** `http://your-domain.com`
- **Endpoint:** `POST /gc` — a single endpoint for every method
- **Content-Type:** `application/json`

The endpoint path is not fixed: `/gc` is the default used throughout the examples. You may serve
the methods on any path of your own — it only has to match the address the client is configured
with.

> The backend address is set on the client side, in `platform/defaults/backend.json`
> (the `payload.addresses` field; the protocol is written explicitly as `http://`, and the path is
> included in full — `/gc` or your own). Details and an example with several addresses are in the
> [README](README.en.md), section "Step 2. Your domain".

### Health check (GET)

The same address must also answer a `GET` request, as a health check:

```
GET http://your-domain.com/gc   →   200, body: OK
```

No encryption, no headers, no `method`: a plain text `OK` with status `200`. So one and the same
path serves both verbs: `POST` for the real, encrypted requests and `GET` for the plaintext
availability check.

**This endpoint is mandatory:** the client pings the address itself before it starts working, so
implement it before anything else — without it no method will work, even with the correct keys.

If the ping fails, the client moves on to the next address in `addresses`. When none of them
answer, the backend is considered unavailable **for the whole session**, until the game is
restarted. That is also why it is worth keeping a spare address or a mirror in `addresses`: it is
the only safety net if the main node goes down.

### About the data

All data is transferred encrypted with AES-128-CBC. The client and the server share a secret key
that is never sent over the network. The client puts the initialization vector `iv` and the
encrypted block `data` in the request body.

**The server's response is encrypted exactly the same way** — the same envelope
`{ "iv": "...", "data": "..." }` with its own one-time `iv`. In the method sections below the
responses are shown already decrypted.

The secret encryption key can be obtained from [@eto_bylo_letom](https://t.me/eto_bylo_letom) on
Telegram.

<details>
<summary><b>Envelope details: how to encrypt and decrypt (read this before implementing)</b></summary>

The transport is JSON `{ "iv": "...", "data": "..." }`, both fields base64.

| Parameter | Value | Why |
|---|---|---|
| Algorithm | AES-128-CBC | the key is exactly 16 bytes |
| Key | 16 bytes = 32 hex characters | validate the length up front |
| Padding | zero-pad to a multiple of **32** | the client's block is 32, **not** 16 |
| IV | 16 random bytes per message | CBC requires a unique IV |
| Auto-padding | **off** | otherwise the runtime adds its own PKCS#7 |
| Encoding | standard base64 (`+/`, with `=`), not url-safe | like Go's `base64.StdEncoding` |

**The main traps**

1. **Pad to 32, not to 16.** The AES block size is 16 bytes, but the alignment goes to 32. The
   formula `pad = 32 - (len % 32)` yields `1..32`, which means **there is always at least one
   padding byte**, and when `len % 32 == 0` a whole block of zeros is appended. That is
   deliberate: on decode there is always something to trim.
2. **Zero padding, not PKCS#7.** So auto-padding must be switched off on both sides
   (`setAutoPadding(false)` in Node), otherwise `final()` throws or returns garbage.
3. **Removing the padding means trimming trailing `0x00` bytes.** That is only safe because the
   payload is always JSON and never legitimately ends with a zero byte. For arbitrary binary data
   such a trim would be wrong — it is an assumption baked into the protocol.
4. **The IV is random and single-use**, never reused with the same key. It is not a secret and
   travels in the clear next to `data`.
5. **Validate on decode:** the IV must be exactly 16 bytes and the ciphertext length a multiple of
   16. An explicit check beats a "bad decrypt" thrown from deep inside the crypto library.

**Example (Node.js / Bun)**

```ts
import { createCipheriv, createDecipheriv, randomBytes } from "node:crypto";

const BLOCK_SIZE = 32;     // IMPORTANT: 32, not 16 — the client's contract
const IV_LEN = 16;
const ALGO = "aes-128-cbc";

export function keyFromHex(hex: string): Buffer {
  const key = Buffer.from(hex.trim(), "hex");
  if (key.length !== 16) throw new Error(`AES key must be 16 bytes (32 hex), got ${key.length}`);
  return key;
}

export function encrypt(plaintext: Buffer, key: Buffer): { iv: string; data: string } {
  const pad = BLOCK_SIZE - (plaintext.length % BLOCK_SIZE);   // 1..32, at least 1 byte
  const padded = Buffer.concat([plaintext, Buffer.alloc(pad, 0)]);

  const iv = randomBytes(IV_LEN);
  const cipher = createCipheriv(ALGO, key, iv);
  cipher.setAutoPadding(false);
  const ct = Buffer.concat([cipher.update(padded), cipher.final()]);

  return { iv: iv.toString("base64"), data: ct.toString("base64") };
}

export function decrypt(body: { iv: string; data: string }, key: Buffer): Buffer {
  const iv = Buffer.from(body.iv, "base64");
  const ct = Buffer.from(body.data, "base64");

  if (iv.length !== IV_LEN) throw new Error("IV must be 16 bytes");
  if (ct.length === 0 || ct.length % 16 !== 0) throw new Error("ciphertext length not multiple of block size");

  const decipher = createDecipheriv(ALGO, key, iv);
  decipher.setAutoPadding(false);
  const pt = Buffer.concat([decipher.update(ct), decipher.final()]);

  let end = pt.length;                      // trim the trailing zeros
  while (end > 0 && pt[end - 1] === 0) end--;
  return pt.subarray(0, end);
}
```

Usage:

```ts
const key = keyFromHex("00112233445566778899aabbccddeeff");

const payload = JSON.stringify({ method: "server_list", data: null });
const env = encrypt(Buffer.from(payload, "utf8"), key);   // the POST request body

const text = decrypt(env, key).toString("utf8");
const json = JSON.parse(text);
```

**Checking compatibility.** A round-trip inside your own implementation proves nothing: the IV is
random, so the ciphertext differs every time. You have to verify **cross-wise** — encrypt on one
side, decrypt on the other, and then the other way around.

</details>

### Data format after decryption

Every method goes through the single `/gc` endpoint, with the method named in the request body:

```json
{
  "method": "method_name",
  "data": { /* method-specific data */ }
}
```

## Headers sent by the client

| Field | Description |
|---|---|
| `branch` | Name of the game branch, for example "release" or "development" |
| `buildversion` | Short client version, for example "2.4.0" |
| `launchgamecount` | How many times the player has launched the game (with the `launcher_update` method it is one lower, because it is incremented after the method is handled) |
| `partner` | Partner tag. The value is loaded from the `partner.id` file and is used to track where the client was distributed from: a site, a build, a distribution platform or any other custom tag. |
| `uid` | The player's unique GUID. |
| `kind` | Marks that `AES_LAUNCHER_KEY` is the key needed to decrypt this data. |
| `self-hosted` | Indicates that the client runs in self-hosted mode. |

### Additionally, when running behind Cloudflare

| Header | Description |
|---|---|
| `cf-connecting-ip` | The player's real IP address |
| `cf-ipcountry` | The player's country, ISO 3166-1 alpha-2 |

## Reference

### Data types

| Type | Description |
|---|---|
| `timestamp` | Unix timestamp (seconds since 01.01.1970) |
| `address` | Server address in `IP:PORT` form (for example `192.168.1.1:27015`) |
| `hash` | MD5 hash |

### File state codes

| Code | Description |
|---|---|
| `0` | File not downloaded |
| `1` | File downloaded |

### Connection sources

| Code | Source |
|---|---|
| `0` | unknown |
| `1` | console |
| `2` | search tab |
| `3` | favorites tab |
| `4` | history tab |
| `5` | game menu tab |
| `6` | game menu tab |

### Notes

| Rule | Description |
|---|---|
| Scheme | Write the domain with the `http://` protocol. |
| Time format | All time values are Unix timestamps. |
| Callback responses | Methods that return `"OK"` are notifications and need no further handling on the client. |
| Server addresses | All game addresses are in `IP:PORT` form. Addresses received from the client may come in an arbitrary format, especially in connection data. |
| AES KEYS | `AES_CLIENT_KEY` — the main key for the client's data.<br />`AES_LAUNCHER_KEY` — the key used when working through the launcher. |

---

## Methods

| Method | Purpose | Since |
|---|---|---|
| [`branch_list`](#branch_list) | List of available branches | 2.4.0 |
| [`config`](#config) | Client configuration | 2.4.0 |
| [`favorite_add`](#favorite_add) | Add to favorites | 2.4.0 |
| [`favorite_remove`](#favorite_remove) | Remove from favorites | 2.4.0 |
| [`favorites`](#favorites) | List of favorite servers | 2.4.0 |
| [`launcher_update`](#launcher_update) | List of update files | 2.4.0 |
| [`gamemenu`](#gamemenu) | Random server | 2.4.0 |
| [`internet_refresh`](#internet_refresh) | Poll finished | 2.4.0 |
| [`server_list`](#server_list) | Server list | 2.4.0 |
| [`session_end`](#session_end) | Disconnected from a server | 2.4.0 |
| [`user_activity`](#user_activity) | Player state | 2.4.0 |
| [`user_log`](#user_log) | Player log | 2.4.0 |

---

<a id="branch_list"></a>
### `branch_list` — List of available branches

`2.4.0 and above`

The client asks the server for the list of available client branches (release, development and
others) that the player can choose with the **branch** console command.

**Request**

```json
{
  "method": "branch_list",
  "data": null
}
```

**Response**

```json
[
  {
    "name": "string",      // Branch name
    "desc": "string",      // Branch description
    "visible": true         // Show it when the branch command is used
  }
]
```

---

<a id="config"></a>
### `config` — Client configuration

`2.4.0 and above`

The client asks for its basic configuration.

**Request**

```json
{
  "method": "config",
  "data": null
}
```

**Response**

```json
{}
```

> **Note.** The method is reserved for future use and in the current version returns nothing but
> an empty object.

---

<a id="favorite_add"></a>
### `favorite_add` — Add to favorites

`2.4.0 and above`

The client tells the server that the player added a game server to favorites.

**Request**

```json
{
  "method": "favorite_add",
  "data": {
    "server": "192.168.1.1:27015"
  }
}
```

**Response**

```json
"OK"
```

---

<a id="favorite_remove"></a>
### `favorite_remove` — Remove from favorites

`2.4.0 and above`

The client tells the server that the player removed a game server from favorites.

**Request**

```json
{
  "method": "favorite_remove",
  "data": {
    "server": "192.168.1.1:27015"
  }
}
```

**Response**

```json
"OK"
```

---

<a id="favorites"></a>
### `favorites` — List of favorite servers

`2.4.0 and above`

The client sends the server its current list of favorite servers.

**Request**

```json
{
  "method": "favorites",
  "data": [
    "192.168.1.1:27015",
    "192.168.1.2:27015"
  ]
}
```

**Response**

```
a string of addresses, separated by \n
```

> **Note.** The client also requests the favorites list to apply it locally, by passing `null` in
> the `data` field.

---

<a id="launcher_update"></a>
### `launcher_update` — List of update files

`2.4.0 and above`

The client asks the server for the base URL and the list of files needed to update the game client.

**Request**

```json
{
  "method": "launcher_update",
  "data": null
}
```

**Response**

```json
{
  "hostname": "http://cdn.example.com",
  "files": [
    {
      "filename": "cs.exe",
      "size": 1024000,
      "hash": "5d41402abc4b2a76b9719d911017c592"
    }
  ]
}
```

> **Important.** On the update server the launcher file must **always be named `cs.exe`** — no
> matter what it is called in the build itself (`cstrike.exe` or anything else). The client maps it
> on its own, so in your distribution the launcher may carry any name, while in the update list the
> name is fixed.

---

<a id="gamemenu"></a>
### `gamemenu` — Random server

`2.4.0 and above`

The client asks for the list of game servers used by the "random server" feature in the game menu.

**Request**

```json
{
  "method": "gamemenu",
  "data": null
}
```

**Response**

```
a string of addresses, separated by \n
```

> **Note.** The client requests the list at startup and refreshes it periodically.

---

<a id="internet_refresh"></a>
### `internet_refresh` — Poll finished

`2.4.0 and above`

The client reports that it finished polling game servers, along with statistics about the poll.

**Request**

```json
{
  "method": "internet_refresh",
  "data": {
    "answered": 150,
    "completed_reason": 0 - poll finished, 1 - connecting to a server, 2 - cancelled by the user, 3 - other
    "from_cache": false,
    "not_answered_addr": [
      "192.168.1.50:27015",
      "192.168.1.51:27015"
    ],
    "servers_tab": 0 - Internet tab, 1 - Unique tab. Other tabs do not send this event.
    "total": 200
  }
}
```

**Response**

```json
"OK"
```

---

<a id="server_list"></a>
### `server_list` — Server list

`2.4.0 and above`

The client asks the server for the list of game servers to show in the "Internet" tab.

**Request**

```json
{
  "method": "server_list",
  "data": null
}
```

**Response**

```
a string of addresses, separated by \n
```

---

<a id="session_end"></a>
### `session_end` — Disconnected from a server

`2.4.0 and above`

The client reports that the game session ended and it disconnected from the game server.

**Request**

```json
{
  "method": "session_end",
  "data": {
    "connecting_start": 1672531200,
    "server": "192.168.1.1:27015"
  }
}
```

**Response**

```json
"OK"
```

---

<a id="user_activity"></a>
### `user_activity` — Player state

`2.4.0 and above`

The client sends the player's current state (in the menu, connecting, playing), including the
server, the map and the connection details.

**Request**

```json
{
  "method": "user_activity",
  "data": {
    "connecting_duration": 45,
    "connecting_start": 1672531200,
    "connection_source": 2,
    "map": "de_dust2",
    "server": "192.168.1.1:27015",
    "user_activity": "0",  // 0 - in the menu, 1 - on a server, 2 - connecting to a server
    "username": "Player",
  }
}
```

**Response**

```json
"OK"
```

---

<a id="user_log"></a>
### `user_log` — Player log

`2.4.0 and above`

The client sends an extended activity log: system information, commands, file downloads and
errors, MOTD contents and the player's list of connections.

**Request**

```json
{
  "method": "user_log",
  "data": {
    "is_first_report": true,
    "user_info": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "mon": "1920x1080",
      "name": "Player",
      "partner_id": "partner123",
      "protector_version": "2.4.0 (build 12 December 2025)",
      "run": 42,
      "win": "Windows 10"
    },
    "logs": {
      "commands": [
        {
          "command": "sensitivity",
          "value": 2.5,
          "type": 0, // 0 - allowed command, 1 - blocked (client_cmd), 2 - blocked (svc_director), 3 - blocked (stufftext), 4 - blocked (banner)
        }
      ],
      "download_aborted_reason": 0,
      "files": [
        {
          "error_code": null,
          "filename": "maps/de_dust2.bsp",
          "http_code": 200,
          "size": 2048000,
          "type": 0, // 0 - downloaded, 1 - consistency
        }
      ],
      "error_files": [
        {
          "error_code": CURL_ERROR, from 1 to 17, 1000 - for unknown error
          "filename": "models/player.mdl",
          "http_code": 404,
          "size": 0,
          "type": 0, // 0 - not found on fastdl, 1 - not found on the server, 2 - blocked, 3 - http error, 4 - error while downloading over http
        }
      ],
      "motds": "<html><body>Welcome!</body></html>",
      "warnings": []
    },
    "connects": [
      {
        "from": 1,
        "ip": "192.168.1.1:27015",
        "time": 1672531200
      }
    ]
  }
}
```

**Response**

```json
"OK"
```
