# app
app ci

## Production image release

The workflow is located at `.github/workflows/ci.yml` and runs from the repository root.
Pull requests to `main` run formatting, `go vet`, race-enabled tests with coverage,
`golangci-lint`, `govulncheck`, `gosec`, and a build. Security scans also run
weekly and can be started manually. A push to `main` publishes only after all
checks pass, then builds and pushes
`denyyulianto/test-deni` for AMD64 and ARM64, using `sha-<full commit SHA>` as the
deployment tag. It also publishes `latest` as a convenience tag; production
deployments use the immutable SHA tag.

After publishing the image, the workflow uses a GitHub App to open a pull request
against `juliantodeni/infra`, updating `helm_chart/goapp/values.yaml`. Configure
these GitHub Actions values and secrets in this repository:

- `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` for Docker Hub.
- `INFRA_APP_ID` as an Actions variable. Use the GitHub App's **App ID**, not
  its Client ID.
- `APP_PRIVATE_KEY` as an Actions secret for a GitHub App installed on
  `juliantodeni/infra` with Contents: write and Pull requests: write permissions.

The App private key must never be committed to the repository.

Done:

- Add multiarch Docker images for AMD64 and ARM64.
- Publish immutable commit-SHA tags and a `latest` convenience tag.
- Open a GitHub App-authenticated infra PR to update the deployed image.

Next progress:

- will add observation middleware part on go app
- will add consumer app with python app
- will add message broker
- will add version modifier on cd part
