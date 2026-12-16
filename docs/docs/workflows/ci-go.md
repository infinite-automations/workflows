# CI (Go)

## Inputs

| name                | description                                                                                 | type      | required | default                            |
| ------------------- | ------------------------------------------------------------------------------------------- | --------- | -------- | ---------------------------------- |
| `ref`               | <p>Git ref to checkout in child workflows (empty = checkout action default)</p>             | `string`  | `false`  | `""`                               |
| `skip-lint`         | <p>Skip the lint job (useful when lint is run separately)</p>                               | `boolean` | `false`  | `false`                            |
| `go-version-file`   | <p>Path to the go.mod file that selects the Go toolchain</p>                                | `string`  | `false`  | `go.mod`                           |
| `working-directory` | <p>Directory containing the Go module</p>                                                   | `string`  | `false`  | `.`                                |
| `binary-package`    | <p>Go package to build as the distributable binary</p>                                      | `string`  | `true`   | `""`                               |
| `binary-name`       | <p>Name of the distributable binary</p>                                                     | `string`  | `false`  | `app`                              |
| `cache`             | <p>Cache Go modules and build outputs</p>                                                   | `boolean` | `false`  | `true`                             |
| `publish-output`    | <p>Directory for the distributable binary (relative to workspace)</p>                       | `string`  | `false`  | `dist`                             |
| `artifact-name`     | <p>Name shared by the Go build and Docker jobs</p>                                          | `string`  | `false`  | `go-build`                         |
| `skip-docker`       | <p>Skip building the container image</p>                                                    | `boolean` | `false`  | `false`                            |
| `docker-image`      | <p>Full Docker image name</p>                                                               | `string`  | `false`  | `ghcr.io/${{ github.repository }}` |
| `docker-context`    | <p>Docker build context path</p>                                                            | `string`  | `false`  | `.`                                |
| `docker-file`       | <p>Path to the Dockerfile (relative to the context)</p>                                     | `string`  | `false`  | `""`                               |
| `attest-release`    | <p>Attach SBOM, BuildKit provenance, and a GitHub build attestation to published images</p> | `boolean` | `false`  | `false`                            |
| `publish-release`   | <p>Publish a semantic release; only honored on protected main via workflow_dispatch</p>     | `boolean` | `false`  | `false`                            |
| `node-version`      | <p>Node.js version used by semantic-release</p>                                             | `string`  | `false`  | `lts/*`                            |

## Secrets

| name              | description                                                         | required |
| ----------------- | ------------------------------------------------------------------- | -------- |
| `APP_ID`          | <p>GitHub App ID for release authentication (optional)</p>          | `false`  |
| `APP_PRIVATE_KEY` | <p>GitHub App private key for release authentication (optional)</p> | `false`  |

## Outputs

| name            | description                                                |
| --------------- | ---------------------------------------------------------- |
| `build-status`  | <p>Build and test result</p>                               |
| `docker-digest` | <p>Published Docker image digest</p>                       |
| `version`       | <p>Released version, empty if no release was published</p> |
| `published`     | <p>Whether a semantic release was published</p>            |

## Usage

```yaml
jobs:
  job1:
    uses: infinite-automations/workflows/.github/workflows/ci-go.yml@VERSION
    with:
      ref:
      # Git ref to checkout in child workflows (empty = checkout action default)
      #
      # Type: string
      # Required: false
      # Default: ""

      skip-lint:
      # Skip the lint job (useful when lint is run separately)
      #
      # Type: boolean
      # Required: false
      # Default: false

      go-version-file:
      # Path to the go.mod file that selects the Go toolchain
      #
      # Type: string
      # Required: false
      # Default: go.mod

      working-directory:
      # Directory containing the Go module
      #
      # Type: string
      # Required: false
      # Default: .

      binary-package:
      # Go package to build as the distributable binary
      #
      # Type: string
      # Required: true
      # Default: ""

      binary-name:
      # Name of the distributable binary
      #
      # Type: string
      # Required: false
      # Default: app

      cache:
      # Cache Go modules and build outputs
      #
      # Type: boolean
      # Required: false
      # Default: true

      publish-output:
      # Directory for the distributable binary (relative to workspace)
      #
      # Type: string
      # Required: false
      # Default: dist

      artifact-name:
      # Name shared by the Go build and Docker jobs
      #
      # Type: string
      # Required: false
      # Default: go-build

      skip-docker:
      # Skip building the container image
      #
      # Type: boolean
      # Required: false
      # Default: false

      docker-image:
      # Full Docker image name
      #
      # Type: string
      # Required: false
      # Default: ghcr.io/${{ github.repository }}

      docker-context:
      # Docker build context path
      #
      # Type: string
      # Required: false
      # Default: .

      docker-file:
      # Path to the Dockerfile (relative to the context)
      #
      # Type: string
      # Required: false
      # Default: ""

      attest-release:
      # Attach SBOM, BuildKit provenance, and a GitHub build attestation to published images
      #
      # Type: boolean
      # Required: false
      # Default: false

      publish-release:
      # Publish a semantic release; only honored on protected main via workflow_dispatch
      #
      # Type: boolean
      # Required: false
      # Default: false

      node-version:
      # Node.js version used by semantic-release
      #
      # Type: string
      # Required: false
      # Default: lts/*
```
