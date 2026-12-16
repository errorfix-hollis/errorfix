---
error: "Error: Invalid src prop on `next/image`, hostname is not configured under images in your `next.config.js`"
error_full: |
  Error: Invalid src prop (https://images.example.com/photo.jpg) on `next/image`, hostname "images.example.com" is not configured under images in your `next.config.js`
  See more info: https://nextjs.org/docs/messages/next-image-unconfigured-host
cat: javascript
description: "Next.js only optimizes remote images from hosts you explicitly allow. The `src` of an `<Image>` points to a host that is not listed in `images.remotePatterns` (or the older `images.domains`) in `next.config.js`."
tldr: "Add the host to `next.config.js`: `images: { remotePatterns: [{ protocol: 'https', hostname: 'images.example.com' }] }`, then restart `next dev` (config changes are not hot-reloaded). Or render it with `unoptimized` / a plain `<img>`."
keywords: nextjs next/image invalid src prop hostname is not configured under images next.config.js remotePatterns domains next-image-unconfigured-host external image
related: [js-hydration-failed-initial-ui-does-not-match, js-nextjs-dynamic-server-usage, js-module-not-found-error-cant-resolve]
---
## What it means

`next/image` resizes and serves images through the Next.js image optimizer (`/_next/image?url=...`). To stop anyone from using your server as a free image proxy, Next.js refuses remote URLs whose host is not allow-listed in the config. The error names the exact hostname it rejected.

## Fix 1: add the host to `remotePatterns`

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.example.com',
      },
      {
        protocol: 'https',
        hostname: '**.cloudfront.net', // wildcard subdomains
        pathname: '/uploads/**',       // optional: limit the path
      },
    ],
  },
};

module.exports = nextConfig;
```

With `next.config.mjs` or `next.config.ts`, use `export default nextConfig` instead of `module.exports`.

**Restart the dev server** after editing the config. `next dev` does not pick up `next.config.js` changes live, which is why people often think the fix "didn't work".

Wildcards: `*` matches a single subdomain or path segment, `**` matches any number. The hostname must match exactly otherwise — `example.com` does not cover `www.example.com` or `cdn.example.com`.

## Fix 2: the older `images.domains` setting

Older guides use:

```js
images: { domains: ['images.example.com'] }
```

It still works in many versions but is deprecated in favour of `remotePatterns`, which is stricter (protocol, port, path). Use `remotePatterns` for new code.

## Fix 3: the host differs from what you think

Copy the hostname from the error message itself, not from your data. Typical surprises:

- Redirects or CDN URLs: avatars from `lh3.googleusercontent.com`, `avatars.githubusercontent.com`, S3 URLs like `my-bucket.s3.amazonaws.com` vs `s3.eu-west-1.amazonaws.com`.
- `http://` vs `https://` — `protocol` must match if you set it.
- A port in the URL (`localhost:1337` for a local CMS) needs `port: '1337'` in the pattern.

```js
{ protocol: 'http', hostname: 'localhost', port: '1337', pathname: '/uploads/**' }
```

## Fix 4: don't optimize this image

If you can't know the hosts in advance (user-supplied URLs), skip the optimizer:

```jsx
<Image src={url} alt="" width={400} height={300} unoptimized />
```

or for all images, `images: { unoptimized: true }` (required anyway for `output: 'export'` static builds unless you use a custom loader). A plain `<img>` tag also works; ESLint may warn about it, but it's valid.

## Fix 5: it works locally but fails in production

Make sure the deployed build uses the same config file (monorepos often have several), and rebuild — `next build` bakes the image config into the build output.
