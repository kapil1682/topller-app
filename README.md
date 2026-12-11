# Topller app

The Topller company app (orders, outstanding, dispatches, exhibitions, shop app "Topller 2.0").

- `public/` holds the app exactly as it is served at topller.kapil-c91.workers.dev.
- Cloudflare puts every change on the main branch live automatically.
- Data lives in Supabase and is protected there by access rules. No secret keys, passwords or Pratham data are kept in this repository.

Auto-deploy: every push to main is built and published by Cloudflare Workers Builds.
