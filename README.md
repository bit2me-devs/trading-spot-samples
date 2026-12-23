# Bit2Me Trading Spot API sample library

## Prerequisites

The samples read their configuration from a local `.env` file, which is not in the repository. Create it from the template [`.env.example`](/.env.example):

```sh
cp .env.example .env
```

Then generate a new API Key from your [Bit2Me account](https://account.bit2me.com/api-keys) and copy the key and the secret to your `.env`:

```
BIT2ME_API_KEY="HERE_YOUR_API_KEY"
BIT2ME_API_SECRET="HERE_YOUR_SECRET"
```

The `.env` file is ignored by git, so your credentials stay on your computer. Never write them in `.env.example`, which is committed.

> Important Note: Do not reveal your `API Key` and `secret` to anyone. They are as important as your password.

## Node

* [API REST samples](/node/rest/)
* [API Websocket samples](/node/ws/)

### Authorization

[Auth module](/node/auth/) is a library needed to authorize private API (REST and Websocket) calls with API Key. This module lets us to generate required authorization HTTP headers `x-api-key`, `api-signature` and `nonce` by calling `getAuthHeaders` with a valid API Key, secret, url path and optional body.