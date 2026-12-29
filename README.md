# Open Collective GraphQL v2

The Open Collective GraphQL API v2 schema, copied unchanged from the [opencollective-api repository](https://github.com/opencollective/opencollective-api/blob/739242b56926bcbf2f2a3492ae8c1e36bea945ba/server/graphql/schemaV2.graphql) (MIT licensed; its license is in `LICENSE-opencollective-api`).

Source: [pinned upstream SDL](https://raw.githubusercontent.com/opencollective/opencollective-api/739242b56926bcbf2f2a3492ae8c1e36bea945ba/server/graphql/schemaV2.graphql), retrieved 2026-12-29T21:00:17Z. SHA-256: `35b9213a7c04cf958cd2de3d4447ff2c8b899a29164fc53c4c935423780e61e9` (719,514 bytes). The live API can change after this revision.

Installing this package supplies the schema only; it does not authenticate to or call the API.

## Using it

- Accounts are referenced by slug: `{ slug: "my-collective" }` (the part after `opencollective.com/`).
- `expenses(account:, fromAccount:, searchTerm:)` lists a collective's expenses; `createExpense` files one and `processExpense(action: APPROVE)` approves it.
- `account(slug:) { payoutMethods { id type name } }` lists the payout methods to pay an expense into.
- Amounts are `{ valueInCents, currency }`.
- `uploadFile` takes a file in a GraphQL multipart request. Open Collective refuses multipart requests without an `Authorization` header, which this package does not send.

## Authentication

Create a personal token in Open Collective under Settings > For developers > Personal Tokens, with only the scopes you need (`expenses` to file and approve expenses). If your account uses 2FA and the token approves expenses, tick "Allow this token to directly use operations that would normally require 2FA". Wunder sends the token as the `Personal-Token` header.

The staging API (`api-staging.opencollective.com`) is a separate resource; it needs a token created on staging.

## Publishing

A push to `main` that changes `wunder.json`, `README.md` or `schema.graphql` publishes a new version from GitHub Actions (`.github/workflows/publish.yml`), using Wunder trusted publishing: no stored secret. `wunder publish` picks the version bump from the changes; `version` in `wunder.json` is only a floor.
