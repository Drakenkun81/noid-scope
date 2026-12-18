# NOID Scope — Parano1d Developer Console

Track: Developer Tools and Infrastructure · Parano1d Global Hackathon

Read-only developer console for the Parano1d proof-native L1:
- **Live chain state** — tip height, NOID price, wallets, tokens, NFTs, circulating supply (Noidium API `/v1/overview`, refreshes every 30s)
- **Token risk checker** — fake-token verdict, venue (curve/DEX), liquidity, holders, top-10 concentration (`/v1/tokens`)
- **Pruv budget contract generator** — emits a proof-native ABI 3 budget contract skeleton with build/fund commands (`pruv build`, `parano1d-cli contract fund`)

No keys, no signing, no deposit: everything runs client-side against the public read API. Powered by Noidium.

## Run
Open `index.html` in any browser, or serve statically:
`python3 -m http.server 8000`

## Integration
- Docs: https://docs.parano1d.org · Pruv: https://docs.parano1d.org/contracts/pruv
- API: https://api.noidium.com/v1 (CORS-open GET endpoints)
- Chain ID: `860e70453390bf815718e933aa4927167a13d098b0151391eefd722ee1add610`

Team: Ryugujiken (drakenkun81) · X @0xaine
