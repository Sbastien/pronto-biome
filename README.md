# pronto-biome

[![Gem Version](https://img.shields.io/gem/v/pronto-biome)](https://rubygems.org/gems/pronto-biome)
[![Downloads](https://img.shields.io/gem/dt/pronto-biome)](https://rubygems.org/gems/pronto-biome)
[![CI](https://img.shields.io/github/actions/workflow/status/Sbastien/pronto-biome/ci.yml?branch=main)](https://github.com/Sbastien/pronto-biome/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/Sbastien/pronto-biome)](LICENSE)

[Pronto](https://github.com/prontolabs/pronto) runner for [Biome](https://biomejs.dev/). Reports lint and formatting errors only on the lines you changed — perfect for gradual adoption in legacy codebases.

## Installation

Add to your Gemfile:

```ruby
gem 'pronto-biome'
```

Then install dependencies:

```bash
bundle install
npm install -D @biomejs/biome  # or: pnpm add -D @biomejs/biome
```

## Usage

```bash
pronto run -c origin/main --runner biome
```

## Configuration

### Option 1: `.pronto.yml` (recommended)

```yaml
biome:
  biome_executable: npx biome
  cmd_line_opts: '--config-path=custom-biome.json'
```

### Option 2: `.pronto_biome.yml` (takes priority)

```yaml
biome_executable: ./node_modules/.bin/biome
```

### Options

| Option             | Description                    | Default  |
|--------------------|--------------------------------|----------|
| `biome_executable` | Command to run Biome           | `biome`  |
| `cmd_line_opts`    | Additional Biome CLI options   | *(none)* |

Do not put `--reporter` in `cmd_line_opts`: the runner needs Biome's JSON reporter, and Biome < 2.4 rejects a repeated option.

> **Note:** File filtering is handled by Biome's own configuration (`biome.json`). Use Biome's own file selection settings (`files.includes` in Biome 2.x) to control which files are checked.

### Environment Variables

| Variable           | Description                                      |
|--------------------|--------------------------------------------------|
| `BIOME_EXECUTABLE` | Override the Biome executable (useful for CI/CD) |

## Behavior notes

- **Formatting with Biome 2.4+:** Biome no longer reports where a file is misformatted, so the message is attached to the first changed line of the file. To report lint only, set `cmd_line_opts: '--formatter-enabled=false'`.
- **Biome errors:** if Biome fails (unknown option, missing executable), the runner prints a warning on stderr and reports no messages.
- **Large files with Biome < 2.4:** each diagnostic embeds the whole source file, so a file with thousands of errors produces a very large output. Exclude generated or minified files in `biome.json`, or use Biome 2.4+.

## Security

`biome_executable` and `cmd_line_opts` are read from the repository being analyzed, so whoever can change `.pronto.yml` or `.pronto_biome.yml` chooses the command that runs. Do not run Pronto with secrets on untrusted pull requests (e.g. `pull_request_target`). Setting `BIOME_EXECUTABLE` in CI overrides the executable from the repository, but not `cmd_line_opts`.

## Requirements

| Dependency | Version     |
|------------|-------------|
| Ruby       | >= 3.1      |
| Pronto     | ~> 0.11.0   |
| Biome      | 1.9 or 2.x  |

## Contributing

Bug reports and pull requests are welcome on [GitHub](https://github.com/Sbastien/pronto-biome).

## License

[MIT License](LICENSE)
