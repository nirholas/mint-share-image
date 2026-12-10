# Mint Share Image

Mint Share Image is a static browser tool that wraps `key: value` lines about a token (the default text is name, symbol, supply, decimals, fixedSupply) in a SHA-256 hashed JSON envelope under a `token2022` object, next to a fixed four-step `atomicPlan` list, and shows the envelope size against the 4,096-byte Solana transaction v1 limit.

Open it at https://nirholas.github.io/mint-share-image/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it makes no image. There is no SVG, canvas or screenshot code: the output is JSON text. The only deterministic parts are the `contentHash` (SHA-256 of your trimmed text) and the constant `atomicPlan`. It does not read a mint from a chain either, so every field is whatever you typed.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   name: First Culture Coin
   symbol: FIRST
   supply: 1000000
   decimals: 6
   fixedSupply: true
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`token`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as a `token2022` object, and `atomicPlan`, a fixed array of four step names (`createMint`, `createATA`, `mintTo`, `setAuthority`). The list does not change with your input, and none of the steps is built or run.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `mint-share-image-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not generate an SVG or any other image, read a mint from a chain, or build or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/mint-share-image
cd mint-share-image
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Mint Share Image?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records token facts you type as a hashed JSON envelope with a constant step list and shows how it sizes against the Solana transaction v1 and legacy limits.

### Does it create a share image?

No. The code has no image or SVG generation. It prints JSON. If you want a share image, you would use the facts in the JSON as input to a separate renderer. The tagline about SVG share images is not implemented.

### Does it look up a mint?

No. It has no network code and no address field. `name`, `symbol` and `supply` are text you enter, copied under `token2022` without any lookup or validation.

### What is the atomicPlan field?

A constant list of four labels (`createMint`, `createATA`, `mintTo`, `setAuthority`) written into every envelope. It is not computed from your fields, and no step is built or sent.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs. Lines with no separator are left out of the `token2022` object (they still count toward the content hash), and a repeated key keeps its last value. The facts are not checked: a made-up supply is accepted.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/mint-share-image&type=Date)](https://www.star-history.com/#nirholas/mint-share-image&Date)

<!-- three.ws:growth -->
## Support the project

If mint-share-image saves you time, **[star it on GitHub](https://github.com/nirholas/mint-share-image)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=mint-share-image%3A%20Wrap%20token%20facts%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmint-share-image) · [Share on Bluesky](https://bsky.app/intent/compose?text=mint-share-image%3A%20Wrap%20token%20facts%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fmint-share-image) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmint-share-image) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmint-share-image&t=mint-share-image%3A%20Wrap%20token%20facts%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmint-share-image&title=mint-share-image%3A%20Wrap%20token%20facts%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/mint-share-image` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/mint-share-image/issues) or [start a discussion](https://github.com/nirholas/mint-share-image/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/mint-share-image)](https://github.com/nirholas/mint-share-image/graphs/contributors)

<!-- /three.ws:growth -->
