# Oak Chain Documentation (retired)

This VitePress site was retired on 2026-12-18. The Oak Chain docs live at
https://oakchain.net/, built from
[somarc/oak-chain-docs-eds](https://github.com/somarc/oak-chain-docs-eds).

`somarc.github.io/oak-chain-docs` now only redirects: each old path goes to the
same path on oakchain.net, which redirects pages that moved. The stub is in
`redirect/` and `.github/workflows/deploy.yml` publishes it.

The OpenAPI contracts moved to the repositories that serve the routes:

- Validator source routes:
  [`oak-segment-consensus/docs/openapi-validator-source.yaml`](https://github.com/somarc/jackrabbit-oak/blob/trunk/oak-segment-consensus/docs/openapi-validator-source.yaml)
  in somarc/jackrabbit-oak
- Edge `/ops/v1/*` routes:
  [`openapi.yaml`](https://github.com/somarc/oak-chain-edge-worker/blob/main/openapi.yaml)
  in somarc/oak-chain-edge-worker

The rest of this repository is kept, unmaintained, as history.
