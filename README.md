# Vault backup

Your Magic collection, written by the Vault app on your PC. Every sync is a commit, so the history
is a list of earlier states you can go back to (Vault's Settings page has a "Restore" button for each).

| File | What's in it |
|---|---|
| `collection.jsonl` | Every collection entry: card, quantity, foil, price paid, when, and the order it came from |
| `orders.jsonl` | Your Cardmarket orders and their lines (no names or addresses, those are never stored); `status` marks refunded / never received orders, whose cards don't count as owned |
| `imports.jsonl` | Which order files were imported, by checksum, so re-importing them is still detected |
| `card-links.jsonl` | Cards you tied to a specific Scryfall printing yourself (only once you have) |
| `decks.jsonl` | Your decks: one per line, each card by Scryfall printing id, finish, board (commander / main / maybe) and quantity |

One JSON object per line. Prices and card data aren't here: Vault downloads those itself.

Right now: 2335 cards in 1942 collection entries, 529 orders from 32 order files.
