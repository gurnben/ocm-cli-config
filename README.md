# OCM CLI Configuration library

This project contains the `ocm-cli-config` library that simplifies loading and
saving the configuration files used by the `ocm` command line tool.

## Installation

```bash
go get github.com/openshift-online/ocm-cli-config
```

## Usage

```go
import "github.com/openshift-online/ocm-cli-config"

// Load the default OCM CLI configuration
cfg, err := config.Load()
if err != nil {
    log.Fatal(err)
}

// Access configuration values
fmt.Println(cfg.URL)
fmt.Println(cfg.AccessToken)

// Save updated configuration
err = config.Save(cfg)
```

The configuration file is located at `~/.config/ocm/ocm.json` by default.

## Development

```bash
make fmt              # Format Go source code
make test             # Run all tests
```

### Contributing

1. Fork this repository
2. Make your changes
3. Run `make test`
4. Submit a pull request
