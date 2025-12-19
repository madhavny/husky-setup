# Git Hooks with Husky

Production-ready Git hooks setup that prevents bad code from reaching your repository.

## What This Does

| Hook | Trigger | Action |
|------|---------|--------|
| `pre-commit` | Before each commit | Runs linting and formatting on staged files only |
| `pre-push` | Before pushing to remote | Runs full test suite |

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Initialize Husky (runs automatically via prepare script)
npm run prepare
```

Done. Your hooks are now active.

## Setup From Scratch

If you're adding this to an existing project:

```bash
# Install required packages
npm install -D husky lint-staged eslint prettier

# Initialize Husky
npx husky init

# Create pre-commit hook
echo 'npx lint-staged' > .husky/pre-commit

# Create pre-push hook
echo 'npm run test:ci' > .husky/pre-push
```

## Configuration

### lint-staged (in package.json)

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,yml,yaml}": [
      "prettier --write"
    ]
  }
}
```

### Why lint-staged?

Runs linters only on staged files, not the entire codebase. A 10-second check instead of a 2-minute wait.

## Project Structure

```
.
├── .husky/
│   ├── pre-commit      # Lint + format staged files
│   └── pre-push        # Run tests before push
├── package.json        # Scripts and lint-staged config
└── README.md
```

## Available Scripts

```bash
npm run lint          # Check for linting errors
npm run lint:fix      # Fix linting errors automatically
npm run format        # Format all files with Prettier
npm run format:check  # Check if files are formatted
npm run typecheck     # Run TypeScript type checking
npm run test          # Run tests
npm run test:ci       # Run tests in CI mode with coverage
npm run validate      # Run all checks (lint + typecheck + test)
```

## Bypassing Hooks (Emergency Only)

```bash
# Skip pre-commit hook
git commit --no-verify -m "message"

# Skip pre-push hook
git push --no-verify
```

Use sparingly. These hooks exist to protect your codebase.

## Troubleshooting

### Hooks not running?

```bash
# Ensure hooks are executable
chmod +x .husky/pre-commit
chmod +x .husky/pre-push

# Reinstall Husky
npm run prepare
```

### "command not found" errors?

```bash
# Make sure you're using the correct Node version
node -v  # Should be >= 18

# Reinstall dependencies
rm -rf node_modules
npm install
```

### Windows-specific issues?

Use Git Bash or WSL. Native Windows command prompt may have path issues with Husky.

## Extending This Setup

### Add commit message linting

```bash
npm install -D @commitlint/cli @commitlint/config-conventional

# Create commitlint config
echo "module.exports = { extends: ['@commitlint/config-conventional'] };" > commitlint.config.js

# Add commit-msg hook
echo 'npx --no -- commitlint --edit "$1"' > .husky/commit-msg
```

### Add type checking to pre-commit

Update `.husky/pre-commit`:

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx lint-staged
npm run typecheck
```

## How It Works

```
┌─────────────────────────────────────────────────────────┐
│                     git commit                          │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│              .husky/pre-commit                          │
│                                                         │
│  1. lint-staged runs ESLint on staged *.js/*.ts files   │
│  2. lint-staged runs Prettier on staged files           │
│  3. If any check fails → commit blocked                 │
│  4. If all pass → commit proceeds                       │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                      git push                           │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│               .husky/pre-push                           │
│                                                         │
│  1. Full test suite runs                                │
│  2. If tests fail → push blocked                        │
│  3. If tests pass → push proceeds                       │
└─────────────────────────────────────────────────────────┘
```

## Requirements

- Node.js >= 18
- npm >= 9 or yarn >= 1.22
- Git >= 2.9

## License

MIT

