# Build (Go)

## Inputs

| name                   | description                                                           | type      | required | default    |
| ---------------------- | --------------------------------------------------------------------- | --------- | -------- | ---------- |
| `ref`                  | <p>Git ref to checkout (empty = checkout action default)</p>          | `string`  | `false`  | `""`       |
| `go-version-file`      | <p>Path to the go.mod file that selects the Go toolchain</p>          | `string`  | `false`  | `go.mod`   |
| `working-directory`    | <p>Directory containing the Go module</p>                             | `string`  | `false`  | `.`        |
| `binary-package`       | <p>Go package to build as the distributable binary</p>                | `string`  | `true`   | `""`       |
| `binary-name`          | <p>Name of the distributable binary</p>                               | `string`  | `false`  | `app`      |
| `goos`                 | <p>Target operating system for the binary artifact</p>                | `string`  | `false`  | `linux`    |
| `goarch`               | <p>Target architecture for the binary artifact</p>                    | `string`  | `false`  | `amd64`    |
| `cgo-enabled`          | <p>Enable cgo for the distributable binary</p>                        | `boolean` | `false`  | `false`    |
| `cache`                | <p>Cache Go modules and build outputs</p>                             | `boolean` | `false`  | `true`     |
| `publish-output`       | <p>Directory for the distributable binary (relative to workspace)</p> | `string`  | `false`  | `dist`     |
| `upload-artifact-name` | <p>Name of the uploaded build artifact</p>                            | `string`  | `false`  | `go-build` |

## Outputs

| name                   | description                                |
| ---------------------- | ------------------------------------------ |
| `upload-artifact-name` | <p>Name of the uploaded build artifact</p> |

## Usage

```yaml
jobs:
  job1:
    uses: infinite-automations/workflows/.github/workflows/build-go.yml@VERSION
    with:
      ref:
      # Git ref to checkout (empty = checkout action default)
      #
      # Type: string
      # Required: false
      # Default: ""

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

      goos:
      # Target operating system for the binary artifact
      #
      # Type: string
      # Required: false
      # Default: linux

      goarch:
      # Target architecture for the binary artifact
      #
      # Type: string
      # Required: false
      # Default: amd64

      cgo-enabled:
      # Enable cgo for the distributable binary
      #
      # Type: boolean
      # Required: false
      # Default: false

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

      upload-artifact-name:
      # Name of the uploaded build artifact
      #
      # Type: string
      # Required: false
      # Default: go-build
```
