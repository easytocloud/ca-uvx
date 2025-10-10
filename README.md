![release workflow](https://github.com/easytocloud/ca-uvx/actions/workflows/release.yml/badge.svg)

# ca-uvx

CodeArtifact index wrapper for uv/uvx - seamlessly use AWS CodeArtifact as a Python package index with uv and uvx.

## Install

Use homebrew to install:

```bash
brew tap easytocloud/tap
brew install ca-uvx
```

Or copy the script from distribution/bin/ca-uvx somewhere in your path:

```bash
cp distribution/bin/ca-uvx /usr/local/bin
```

## Usage

`ca-uvx` provides a convenient wrapper around `uvx` (and `uv`) that automatically configures AWS CodeArtifact as the package index.

### Prerequisites

- AWS CLI configured with appropriate credentials
- Access to an AWS CodeArtifact repository
- `uv` or `uvx` installed

### Basic Usage

Use `ca-uvx` exactly like you would use `uvx`, but with automatic CodeArtifact authentication:

```bash
# Run a package from CodeArtifact
ca-uvx package-name

# Pass arguments to the package
ca-uvx package-name --help
```

### Configuration

Configure your CodeArtifact settings using environment variables or a configuration file.

#### Environment Variables

```bash
export AWS_CODEARTIFACT_DOMAIN=your-domain
export AWS_CODEARTIFACT_REPOSITORY=your-repo
export AWS_CODEARTIFACT_REGION=us-east-1  # optional, defaults to us-east-1
export AWS_CODEARTIFACT_ACCOUNT_ID=123456789012  # optional, auto-detected if not set
export AWS_CODEARTIFACT_VERBOSE=true  # optional, enables verbose output
```

#### Configuration File

You can also create a `~/.ca-uvxrc` file with your settings:

```bash
# CodeArtifact Configuration
AWS_CODEARTIFACT_DOMAIN=your-domain
AWS_CODEARTIFACT_REPOSITORY=your-repo
AWS_CODEARTIFACT_REGION=us-east-1
# AWS_CODEARTIFACT_ACCOUNT_ID=123456789012  # optional

# You can also use export syntax
export AWS_CODEARTIFACT_VERBOSE=true
```

Environment variables take precedence over configuration file settings.

#### Verbose Mode

Enable verbose output to see what `ca-uvx` is doing:

```bash
# Using command line flag (must be first argument)
ca-uvx --verbose package-name

# Using environment variable
export AWS_CODEARTIFACT_VERBOSE=true
ca-uvx package-name

# Using configuration file
echo "AWS_CODEARTIFACT_VERBOSE=true" >> ~/.ca-uvxrc
ca-uvx package-name
```

## How It Works

`ca-uvx` automatically:

1. Retrieves a CodeArtifact authentication token
2. Configures the package index URL with credentials
3. Executes your `uvx` (or `uv`) command with the proper index configuration
4. Cleans up temporary credentials

This eliminates the manual step of authenticating with CodeArtifact before using `uv`/`uvx`.

## License

MIT
