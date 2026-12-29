# actions

GitHub Actions that pyca's workflows share.

To load an action, the runner downloads the whole tree of the commit that
holds it, so this repository stays small.

## checkout

[`actions/checkout`](https://github.com/actions/checkout), with slow downloads
from GitHub retried ([`checkout/action.yml`](checkout/action.yml) says how).

```yaml
- uses: pyca/actions/checkout@<commit>
  timeout-minutes: 5
```

It takes `actions/checkout`'s `repository`, `ref`, `path`, `fetch-depth`,
`sparse-checkout` and `sparse-checkout-cone-mode`, and never persists
credentials.
