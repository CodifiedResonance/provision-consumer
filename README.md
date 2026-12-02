# PROVISION — Live Network v5

Consumer surface for the Provision Network.

## This release
- Reads commitment fields from `current_offers`: physical quantity, reserved quantity and available-to-claim.
- Claim / hold requests use `request_claim`; cancellation uses `cancel_claim`.
- Consumer authentication appears only when a commitment or private demand signal is created.
- `I want this` creates privacy-preserving demand through `upsert_demand_signal`.
- Reads `public_evidence` and creates short-lived signed URLs for evidence assets in the private bucket.
- Live Source records no longer invent chain steps when supply-chain evidence is absent.
- Unknown source coordinates display as `Location not yet resolved`.
- Live evidence is separated cleanly from `How Provision knows` provenance.
- Realtime offer/source/evidence updates remain active; authenticated consumers also listen for claim changes.

Database: the live Supabase project `qaaskvbhssonbktdjdki`, shared with the trader app. The database contract (migrations) lives in [provision-source](https://github.com/CodifiedResonance/provision-source/tree/main/supabase/migrations); this app uses the original contract (`request_claim`, `cancel_claim`, `upsert_demand_signal`, `cancel_demand_signal`, `current_offers`, `public_evidence`).

The Supabase library is bundled in `vendor/` and cached by the service worker, so the app opens without a network connection.

Deploy all files at repo root on GitHub Pages. Supabase → Authentication → URL configuration must list `https://codifiedresonance.github.io/provision-consumer/**` under Redirect URLs for magic-link sign-in.
