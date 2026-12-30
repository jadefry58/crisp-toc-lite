# crisp-toc-lite

Lightweight command line retry for batch jobs.

## Why

I kept writing the same helper in every project, so I finally cleaned it up and published it.

## Features

- Colored output when the terminal supports it
- No network access required
- Readable error messages
- Small API with a single entry point
- Deterministic results

## Getting started

```bash
npm install bare-deck
```

## Usage

```javascript
from bare_deck import run

run('input.txt')
```

## Roadmap

- Add shell completions
- Support additional output formats
- Consider a config file option

## License

MIT
