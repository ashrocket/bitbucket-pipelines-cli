# bbpipe

`bbpipe` is a no-dependency command line app for monitoring and exploring Bitbucket pipelines.

It supports:
- Listing recent pipelines with branch/state/result filters
- Inspecting a pipeline and its steps
- Watching a running pipeline until it finishes
- Exploring recent pipelines in an interactive terminal UI

## Credentials

`bbpipe` reads Bitbucket credentials from these files, in order:

1. `BB_CLI_TOKEN_FILE`
2. `~/.bb-cli-token-{repo}`
3. `~/.env/bb-cli-personal-token`
4. `~/.bb-cli-personal-token`
5. `~/.bb-cli-token`

Each file should contain a single `email:app_password` value.

## Repo Selection

`bbpipe` resolves the repo in this order:

1. `--repo owner/repo`
2. `BB_REPO`
3. the current directory's `git remote origin`

## Usage

```bash
cd ~/ashcode/bitbucket-pipelines-cli
./bbpipe --repo kureapp/kureapp-node list --limit 15
./bbpipe --repo kureapp/kureapp-node show 1234
./bbpipe --repo kureapp/kureapp-node watch 1234 --interval 10
./bbpipe --repo kureapp/kureapp-node --branch development explore
```

## Interactive Explorer Keys

- `j` / `k` or arrow keys: move selection
- `r`: refresh now
- `w`: toggle auto-refresh
- `b`: set branch filter
- `o`: open selected pipeline in the browser
- `q`: quit
