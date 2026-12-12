# Blog analytics setup

This site supports optional analytics injection through `_includes/analytics.html`.

## Supported providers

- `plausible`
- `ga4`
- `umami`

## Configuration

Add values in `_config.yml`:

```yaml
analytics:
  provider: "plausible"
  domain: "azuredevopspro.com"
```

### Plausible

- `analytics.provider`: `plausible`
- `analytics.domain`: your blog domain

### Google Analytics 4

- `analytics.provider`: `ga4`
- `analytics.measurement_id`: your GA4 measurement ID (`G-...`)

### Umami

- `analytics.provider`: `umami`
- `analytics.website_id`: Umami website ID
- `analytics.script_url`: optional, defaults to `https://umami.is/script.js`
- `analytics.domain`: optional domain hint for multi-domain tracking

## Privacy and operational notes

- Keep analytics provider choice in site config, not hardcoded in templates.
- Use a privacy-friendly provider when you want simple traffic analytics with less tracking overhead.
- Verify the final site build so the snippet is rendered only when provider settings are set.
