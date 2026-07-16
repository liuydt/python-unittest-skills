# Python Testing Tools
A plugin marketplace distributing Python testing plugins for Claude Code.

## Plugins

| Plugin | Contents |
|--------|----------|
| `python-unittest-skills` | Two skills: `write-python-unit-tests` (full test-generation workflow with verification) and `plan-python-test-cases` (analysis-only test case planning). Built on the standard library `unittest` + `unittest.mock`, encoding Google Testing-on-the-Toilet principles with Python-specific mocking/patching rules. |

## Installation

### From GitHub (after pushing this repo)

```bash
# Add the marketplace (replace with your GitHub owner/repo)
claude plugin marketplace add <your-username>/python-testing-marketplace

# Install the plugin (user scope — available in all your projects)
claude plugin install python-unittest-skills@python-testing-tools

# Or install for the whole team via the project's .claude/settings.json
claude plugin install python-unittest-skills@python-testing-tools --scope project
```

### From a local clone

```bash
claude plugin marketplace add /path/to/python-testing-marketplace
claude plugin install python-unittest-skills@python-testing-tools
```

### Local development (no install)

```bash
claude --plugin-dir ./plugins/python-unittest-skills
```

## Team auto-install

To have the marketplace install automatically for everyone who trusts a project repo, add to that project's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "python-testing-tools": {
      "source": {
        "source": "github",
        "repo": "<your-username>/python-testing-marketplace"
      }
    }
  },
  "enabledPlugins": {
    "python-unittest-skills@python-testing-tools": true
  }
}
```

## Releasing updates

The plugin pins `"version": "1.0.0"` in `plugins/python-unittest-skills/.claude-plugin/plugin.json`. **Users only receive updates when you bump this version** — pushing new commits alone does nothing, because Claude Code uses the version string as the update cache key. Bump it (semver) with every change you want distributed. If you'd rather have every commit treated as a new version during active development, delete the `version` field and Claude Code will key updates off the git commit SHA instead.

## Validation

```bash
claude plugin validate ./plugins/python-unittest-skills --strict
claude plugin marketplace add ./ --dry-run 2>/dev/null || true  # or just add locally and check /plugin
```

## Repository structure

```
python-testing-marketplace/
├── .claude-plugin/
│   └── marketplace.json          # marketplace registry
├── plugins/
│   └── python-unittest-skills/
│       ├── .claude-plugin/
│       │   └── plugin.json       # plugin manifest (version = update key)
│       ├── skills/
│       │   ├── write-python-unit-tests/
│       │   └── plan-python-test-cases/
│       └── README.md
└── README.md
```
