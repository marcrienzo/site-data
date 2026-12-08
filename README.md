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

## seedance-prices.json

Used by the "Seedance 2.5 Price Check" tool. One entry per site that sells Seedance 2.5.

- `platforms[]`: `name`, `kind` (`app` or `api`), `url` (the site's own price page), `checked` (date this row was checked), optional `note`
- Up to three prices, each with `plan` (short text) and `usd` (USD per second of video, keyed by `480p`, `720p`, `1080p`, `4K`, `draft`):
  - `start`: the cheapest plan or pack that includes Seedance 2.5, billed monthly
  - `best`: the lowest price per second (usually the biggest plan, billed yearly)
  - `payg`: pay as you go / API, no plan
- Optional `min` in a price: minimum charge in USD per generation.
- `draft` is the price a second of a 480p Draft preview (Seedance 2.5 Draft mode). Add it only when the seller says what a draft costs (for example "billed at the 480p rate"). The final render from a draft is a second task at the 1080p or 4K price.
- For token-billed sellers, convert to USD per second for a 16:9 frame at 24 fps (480p = 854 x 480, 720p = 1280 x 720, 1080p = 1920 x 1080, 4K = 3840 x 2160), without video input.
- To get USD per second from credits: plan price / plan credits x credits per second.
- For this file, the source can be any page on the seller's own website (price page, help page or blog), and API sellers that resell Seedance 2.5 count as sellers. Leave a price out when the site gives no USD price and no credit price.

## Rules for updates

1. Use only the seller's own price page. Do not use blogs or resellers.
2. Convert credits to USD only when the seller states the USD price of a credit.
3. Remove a model when the seller removes it. Add a new model when the seller lists it with a USD price.
4. Keep the JSON valid. Set `checked` to the date of the check, even when no price changed.
