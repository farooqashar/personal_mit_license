# Customized MIT License

A personal MIT License hosted by the [mit-license.org](https://mit-license.org/) service, so projects can link to a single, always-current license page instead of copying the text.

Live license: https://ashar-farooq.mit-license.org/

## How it works

mit-license.org serves a rendered MIT License for each user based on a small JSON config. This repo holds that config:

- `ashar-farooq.json` - license settings: copyright holder, website link, output `format` (`html`), `license` (`mit`), `theme` (`default`), and `gravatar` (off).
- `CNAME` - the `ashar-farooq.mit-license.org` subdomain the license is served from.

## Usage

Link to the license from a project's README or `LICENSE` file:

```markdown
[MIT License](https://ashar-farooq.mit-license.org/)
```

