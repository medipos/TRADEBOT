# CORS Proxy Setup for Groww API & Delta Exchange API

Direct browser `fetch()` requests from GitHub Pages (`https://medipos.github.io/TRADEBOT/`) to authenticated endpoints on `api.groww.in`, `cdn-ind.testnet.deltaex.org`, or `api.india.delta.exchange` may be blocked by browser CORS policy.

You have two options:
1. Deploy the two Firebase Cloud Functions below in `asia-south1` (`auth.js` already wires `window.paisaGroww` and `window.paisaDelta`).
2. Or deploy any HTTPS proxy you control and paste its URL into **Settings → CORS Proxy URL**.

> **Security:** Never hardcode API keys/secrets inside GitHub Pages files, proxy source code, or Firestore `state/main`. Forward only the current signed-in user's request over HTTPS, and restrict allowed paths to read/trade endpoints (never withdrawals/transfers).

## 1. Firebase Cloud Function: `groww` (`functions/index.js`)

```js
const { onCall, HttpsError } = require('firebase-functions/v2/https');

const GROWW_ALLOWED = [/^\/v1\/live-data\/quote\?/, /^\/v1\/historical\/candle\/range\?/];

exports.groww = onCall({ region: 'asia-south1', timeoutSeconds: 30, cors: true }, async req => {
  if (!req.auth) throw new HttpsError('unauthenticated', 'Sign in first.');
  const path = String((req.data && req.data.path) || '');
  const token = String((req.data && req.data.token) || '').trim();
  if (!token) throw new HttpsError('invalid-argument', 'Missing Groww access token.');
  if (!GROWW_ALLOWED.some(rx => rx.test(path))) {
    throw new HttpsError('permission-denied', 'Path not allowed.');
  }
  const r = await fetch('https://api.groww.in' + path, {
    headers: {
      Accept: 'application/json',
      Authorization: 'Bearer ' + token,
      'X-API-VERSION': '1.0',
    },
  });
  const text = await r.text();
  let body;
  try { body = JSON.parse(text); } catch (e) { body = { raw: text }; }
  return { status: r.status, body };
});
```

## 2. Firebase Cloud Function: `delta` (`functions/index.js`)

Delta Exchange signatures are valid for **5 seconds** (`method + timestamp + path + queryString + body` in Unix epoch seconds). Signing inside the Cloud Function guarantees zero clock-skew errors between phone and exchange.

```js
const crypto = require('crypto');
const { onCall, HttpsError } = require('firebase-functions/v2/https');

const DELTA_BASES = {
  testnet: 'https://cdn-ind.testnet.deltaex.org',
  prod: 'https://api.india.delta.exchange',
};

const DELTA_ALLOWED = [
  ['GET', /^\/v2\/products$/],
  ['GET', /^\/v2\/wallet\/balances$/],
  ['GET', /^\/v2\/positions\/margined$/],
  ['GET', /^\/v2\/orders$/],
  ['POST', /^\/v2\/orders$/],
  ['DELETE', /^\/v2\/orders$/],
  ['DELETE', /^\/v2\/orders\/all$/],
];

exports.delta = onCall({ region: 'asia-south1', timeoutSeconds: 30, cors: true }, async req => {
  if (!req.auth) throw new HttpsError('unauthenticated', 'Sign in first.');
  const { env = 'testnet', method = 'GET', path = '', qs = '', body = '', apiKey = '', apiSecret = '' } = req.data || {};
  const m = String(method).toUpperCase();
  const base = DELTA_BASES[env === 'prod' ? 'prod' : 'testnet'];
  if (!apiKey || !apiSecret) throw new HttpsError('invalid-argument', 'Missing Delta API credentials.');
  if (!DELTA_ALLOWED.some(([am, rx]) => am === m && rx.test(String(path)))) {
    throw new HttpsError('permission-denied', `Blocked Delta endpoint: ${m} ${path}`);
  }
  const ts = String(Math.floor(Date.now() / 1000));
  const bodyStr = body ? String(body) : '';
  const queryStr = qs ? String(qs) : '';
  const sigMsg = m + ts + path + queryStr + bodyStr;
  const signature = crypto.createHmac('sha256', apiSecret).update(sigMsg).digest('hex');

  const r = await fetch(base + path + queryStr, {
    method: m,
    headers: {
      Accept: 'application/json',
      'api-key': apiKey,
      timestamp: ts,
      signature,
      ...(bodyStr ? { 'Content-Type': 'application/json' } : {}),
    },
    ...(bodyStr ? { body: bodyStr } : {}),
  });
  const text = await r.text();
  let parsed;
  try { parsed = JSON.parse(text); } catch (e) { parsed = { raw: text }; }
  return { status: r.status, body: parsed };
});
```

## 3. Deploy & Notes
```bash
cd functions
npm install
cd ..
firebase deploy --only functions:groww,functions:delta
```

- **Delta API Key permissions:** Create keys with **Trading** only (no withdrawals). For Production, whitelist your Cloud Function egress IP (or Cloud NAT static IP) in Delta API settings if IP restriction is enabled.
- **Groww daily token:** Groww access tokens expire daily at **6:00 AM IST** — paste a fresh token each morning in Settings → Groww API.
- **Custom HTTPS proxy option:** If you paste a custom `https://` URL in `Settings → CORS Proxy URL`, TradeBot posts `{ env, method, path, headers, body }` (Delta) or sends `GET <proxyUrl>?path=<encoded>` (Groww).
