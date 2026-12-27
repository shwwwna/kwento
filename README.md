# Kwento Muna

A Taglish conversation card game for families, served at https://kwento.bysnstudio.com.

Players pick a deck, take turns answering, save cards, write down answers and add their own questions. Everything is stored in the player's browser.

## Files

- `public/index.html`: the whole app (markup, styles, script and question cards)
- `wrangler.jsonc`: Cloudflare Workers config and custom domain

Questions are in the `DECKS` list in `public/index.html`. Add new cards at the end of a deck, because saved cards are matched by position.

## Deploy

```bash
npx wrangler@4 deploy
```
