# site-data

Data files for the free tools on marcrienzo.squarespace.com.

## ai-video-prices.json

Used by the "AI Video Cost" tool. Prices are USD per second of generated video, read from each seller's own price page.

- `checked`: the date the prices were last checked (YYYY-MM-DD). The tool shows it as "Prices checked on".
- `sources`: one entry per seller, with the URL of its price page.
- `models[]`:
  - `name`, `maker`, `seller` (a key in `sources`)
  - `maxSec`: longest clip in one generation (optional)
  - `minUsd`: minimum charge per generation (optional)
  - `note`: short extra info (optional)
  - `rows[]`: `res` (`480p`, `720p`, `1080p`, `4K` or `any`), `audio` (`yes`, `no` or `any`), `usd` (price per second)

## Rules for updates

1. Use only the seller's own price page. Do not use blogs or resellers.
2. Convert credits to USD only when the seller states the USD price of a credit.
3. Remove a model when the seller removes it. Add a new model when the seller lists it with a USD price.
4. Keep the JSON valid. Set `checked` to the date of the check, even when no price changed.
