# sigv4-lite

[![npm version](https://img.shields.io/npm/v/sigv4-lite)](https://www.npmjs.com/package/sigv4-lite)
[![bundle size](https://img.shields.io/bundlephobia/minzip/sigv4-lite)](https://bundlephobia.com/package/sigv4-lite)
[![license](https://img.shields.io/npm/l/sigv4-lite)](./LICENSE)

AWS SigV4 signing for runtimes without Node's `crypto` module — Cloudflare Workers, Deno, Bun, and browsers. Works with S3, Cloudflare R2, Backblaze B2, Wasabi, and any other SigV4-compatible endpoint.

**~3.4 kB unpacked • Zero dependencies • 100% Web Crypto (`crypto.subtle`)**

By [ProfessionalFlare](https://proflare.dev).

## Why `sigv4-lite`?

* **Edge-native:** Uses standard Web Crypto (`crypto.subtle`) with zero Node.js polyfills required.
* **Ultra-lightweight:** Avoids the megabytes of overhead from `@aws-sdk/signature-v4`.
* **Built-in presigning:** Supports both request header signing (`signRequest`) and presigned URLs (`presignUrl`) out of the box.

## Install

```bash
npm install sigv4-lite
```

## Usage

### Sign a request

```js
import { signRequest } from "sigv4-lite";

const headers = await signRequest({
  method: "PUT",
  url: "[https://s3.us-west-002.backblazeb2.com/my-bucket/my-file.txt](https://s3.us-west-002.backblazeb2.com/my-bucket/my-file.txt)",
  body: "hello world",
  accessKeyId: env.B2_KEY_ID,
  secretAccessKey: env.B2_APP_KEY,
  region: "us-west-002",
});

const response = await fetch("[https://s3.us-west-002.backblazeb2.com/my-bucket/my-file.txt](https://s3.us-west-002.backblazeb2.com/my-bucket/my-file.txt)", {
  method: "PUT",
  headers,
  body: "hello world",
});
```

### Presign a URL

```js
import { presignUrl } from "sigv4-lite";

const url = await presignUrl({
  method: "GET",
  url: "[https://s3.us-west-002.backblazeb2.com/my-bucket/my-file.txt](https://s3.us-west-002.backblazeb2.com/my-bucket/my-file.txt)",
  accessKeyId: env.B2_KEY_ID,
  secretAccessKey: env.B2_APP_KEY,
  region: "us-west-002",
  expiresIn: 3600,
});
```

## API

### `signRequest(options)`

Returns a headers object with `authorization`, `x-amz-date`, and `x-amz-content-sha256` set.

| option | type | default | required |
| :--- | :--- | :--- | :--- |
| `method` | `string` | `"GET"` | no |
| `url` | `string` | — | yes |
| `headers` | `object` | `{}` | no |
| `body` | `string` | `""` | no |
| `accessKeyId` | `string` | — | yes |
| `secretAccessKey` | `string` | — | yes |
| `region` | `string` | — | yes |
| `service` | `string` | `"s3"` | no |
| `date` | `Date` | `new Date()` | no |

### `presignUrl(options)`

Returns a signed URL string valid for `expiresIn` seconds.

| option | type | default | required |
| :--- | :--- | :--- | :--- |
| `method` | `string` | `"GET"` | no |
| `url` | `string` | — | yes |
| `accessKeyId` | `string` | — | yes |
| `secretAccessKey` | `string` | — | yes |
| `region` | `string` | — | yes |
| `service` | `string` | `"s3"` | no |
| `expiresIn` | `number` | `3600` | no |
| `date` | `Date` | `new Date()` | no |

## Documentation

Full API reference and Cloudflare Worker + R2 walkthrough available at **[docs.proflare.dev/npm/sigv4-lite](https://docs.proflare.dev/npm/sigv4-lite)**.

## License

MIT