![release workflow](https://github.com/easytocloud/ca-uvx/actions/workflows/release.yml/badge.svg)

# ca-uvx

Use AWS CodeArtifact with uv/uvx without worrying about token expiration.

## Why ca-uvx?

AWS CodeArtifact authentication tokens expire after 12 hours, creating a challenge when using `uv` or `uvx`. The [official uv documentation](https://docs.astral.sh/uv/guides/integration/alternative-indexes/#authenticate-with-an-aws-access-token) recommends manually inserting a token into the `~/.config/uv/uv.toml` configuration file, mixing static configuration with dynamic credentials. This approach requires either manually refreshing the token every 12 hours or implementing a separate process to update the configuration file automatically.

`ca-uvx` solves this by acting as a transparent wrapper that fetches a fresh CodeArtifact token on every invocation and passes it directly to `uv`/`uvx`, eliminating token expiration issues entirely. No configuration file updates, no expired tokens, no additional automation needed - just a simple command-line tool that handles authentication automatically.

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

`ca-uvx` supports three configuration methods with the following precedence order:

1. **Environment variables** (highest priority)
2. **`~/.ca-uvxrc`** (shell variable format)
3. **`~/.config/uv/uv.toml`** (standard uv config file)

#### Option 1: Using uv's Standard Configuration (Recommended)

If you already have or plan to use uv's standard configuration file, `ca-uvx` can read the static parts directly from `~/.config/uv/uv.toml`:

```toml
[[tool.uv.index]]
name = "ca"
url = "https://<DOMAIN>-<ACCOUNT_ID>.d.codeartifact.<REGION>.amazonaws.com/pypi/<REPOSITORY>/simple/"
```

**Key advantages**:
- Keep the static configuration (domain, account, region, repository) in uv's standard config file without embedding credentials
- `ca-uvx` automatically extracts these details and adds a fresh authentication token on every invocation, solving the token expiration problem
- The `name` field allows matching specific indexes when using multiple CodeArtifact repositories (see Advanced section below)

#### Option 2: Using ca-uvx Configuration File

Create a `~/.ca-uvxrc` file with explicit variable assignments:

```bash
# CodeArtifact Configuration
AWS_CODEARTIFACT_DOMAIN=your-domain
AWS_CODEARTIFACT_REPOSITORY=your-repo
AWS_CODEARTIFACT_REGION=us-east-1
# AWS_CODEARTIFACT_ACCOUNT_ID=123456789012  # optional, auto-detected if not set

# You can also use export syntax
export AWS_CODEARTIFACT_VERBOSE=true
```

#### Option 3: Using Environment Variables

```bash
export AWS_CODEARTIFACT_DOMAIN=your-domain
export AWS_CODEARTIFACT_REPOSITORY=your-repo
export AWS_CODEARTIFACT_REGION=us-east-1  # optional, defaults to us-east-1
export AWS_CODEARTIFACT_ACCOUNT_ID=123456789012  # optional, auto-detected if not set
export AWS_CODEARTIFACT_VERBOSE=true  # optional, enables verbose output
```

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

### Advanced: Multiple CodeArtifact Repositories

For teams working with multiple CodeArtifact repositories, `ca-uvx` supports a powerful pattern-matching feature based on command naming.

#### How It Works

The tool extracts the index name from its own command name by removing the `-uvx` suffix:
- `ca-uvx` → looks for index named `"ca"`
- `easy-uvx` → looks for index named `"easy"`
- `prod-uvx` → looks for index named `"prod"`

This allows you to manage multiple CodeArtifact configurations using symbolic links.

#### Setup

1. **Configure multiple indexes in `~/.config/uv/uv.toml`:**

```toml
[[tool.uv.index]]
name = "ca"
url = "https://dev-domain-111111111111.d.codeartifact.us-east-1.amazonaws.com/pypi/dev-repo/simple/"

[[tool.uv.index]]
name = "prod"
url = "https://prod-domain-222222222222.d.codeartifact.us-west-2.amazonaws.com/pypi/prod-repo/simple/"

[[tool.uv.index]]
name = "staging"
url = "https://staging-domain-333333333333.d.codeartifact.eu-west-1.amazonaws.com/pypi/staging-repo/simple/"
```

2. **Create symbolic links for each environment:**

```bash
ln -s $(which ca-uvx) /usr/local/bin/prod-uvx
ln -s $(which ca-uvx) /usr/local/bin/staging-uvx
```

3. **Use each command to access different repositories:**

```bash
# Uses the "ca" index (development)
ca-uvx black --version

# Uses the "prod" index (production)
prod-uvx black --version

# Uses the "staging" index (staging)
staging-uvx black --version
```

#### Benefits

- **No environment switching**: Each command automatically uses its corresponding CodeArtifact repository
- **Simple workflow**: Just use different command names for different environments
- **Single installation**: One tool installation supports unlimited CodeArtifact repositories
- **Clear intent**: Command names make it obvious which repository you're using

## How It Works

`ca-uvx` automatically:

1. Retrieves a CodeArtifact authentication token
2. Configures the package index URL with credentials
3. Executes your `uvx` (or `uv`) command with the proper index configuration
4. Cleans up temporary credentials

This eliminates the manual step of authenticating with CodeArtifact before using `uv`/`uvx`.

## License

MIT
