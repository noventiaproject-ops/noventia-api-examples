# Noventia API examples

Examples for the Noventia public check API: one question before a transaction is signed. What does the chain say about this token, this address, this transaction.

The answer for a token, a wallet or a recipient carries a verdict, allow, review or block, with its reasons and proofs, next to the facts as read at a moment and the warnings by level. The answer for a transaction carries facts and warnings, with no verdict. A verdict is advice about one address at that moment, and the absence of a warning is not a statement.

* Documentation: https://noventia.xyz/developers
* Terms: https://noventia.xyz/developers/terms
* Base address: `https://core.noventia.app/v1/public`
* Types: [`@noventia/core-api`](https://github.com/noventiaproject-ops/noventia-core-api)

## A key

Every call needs a key in the header `Authorization: Bearer <key>`. Get one in the developer cabinet at https://noventia.xyz/cabinet: sign in, create a project, and the key is shown once. Put the key in the environment and keep it out of your code:

```sh
export NOVENTIA_API_KEY="your key"
```

A key is for a server. Keep it out of web pages and app bundles: anyone who opens them can read it.

## The calls

| Call | What it answers | Example answer |
|---|---|---|
| `GET /v1/public/token/{mint}` | the mint, who can mint and freeze, Token-2022 extensions, the share of the top holders, the creator's record | [responses/public-token-mint.json](responses/public-token-mint.json) |
| `GET /v1/public/wallet/{address}` | what kind of account it is, its first transaction and age, the tokens it launched | [responses/public-wallet.json](responses/public-wallet.json) |
| `POST /v1/public/recipient` | the address a transfer goes to: what kind of account it is, its age, and with the sending wallet whether it was paid before or looks like an address that was | see "A recipient" below |
| `POST /v1/public/transaction` | a simulation: what would change for the signer, the programs called, the powers handed over. Beta | [responses/public-transaction.json](responses/public-transaction.json) |
| `GET /v1/public/meta` | the rule versions, every warning code with its level and text, the limits of your key and what it used today. Costs nothing | [responses/public-meta.json](responses/public-meta.json) |

Each file in `responses/` holds the request as sent and the answer. The answers are real answers of the production core, saved in November 2026, before the field `verdict` was added. Wallet addresses and signatures in them are shortened to their first and last four characters, and the transaction body is cut.

### A recipient

`POST /v1/public/recipient` takes a JSON body:

| Field | Meaning |
|---|---|
| `to` | the address to be paid, base58. Required |
| `from` | the sending wallet, base58. Optional: without it the check reads the recipient's account alone, and a wallet is answered `review` |
| `mint` | the mint of the token to be sent. Leave it out for SOL |
| `amount` | a string with a whole number in the smallest units: lamports, or the token's raw units. Optional |

The answer holds `meta`, `contract`, `subject` (`from`, `to`, `mint`, `amount`), `account`, `facts`, `ageDays`, `read`, `amountUsd` and `verdict`.

### A token

`GET /v1/public/token/{mint}` takes `depth`:

| `depth` | What is read | Use |
|---|---|---|
| `mint` (default) | the mint account, metadata, top holders, and the creator's record only if the core already holds it | before a signature |
| `full` | the same and the creator's history | a token page, a listing review |

## Run the examples

| Language | Folder | Needs |
|---|---|---|
| curl | [curl/](curl/README.md) | curl |
| TypeScript | [typescript/](typescript/README.md) | Node.js 22 or newer |
| Python | [python/](python/README.md) | Python 3.9 or newer, no packages |
| MCP, for AI agents | [mcp/](mcp/README.md) | any MCP client, or curl |

## Reading an answer

The checks of a token, a wallet and a transaction answer one envelope. The answer for a token or a wallet also has `verdict`:

```json
{
  "meta": { "apiVersion": 1, "asOf": "…", "rules": { }, "cache": "held", "credits": 0 },
  "subject": { "kind": "token", "address": "…" },
  "facts": [ { "kind": "solana.mintState", "factId": "…", "value": { }, "observedAt": "…", "proofs": [ ] } ],
  "warnings": [ { "code": "…", "warningLevel": 2, "factIds": [ ], "proofs": [ ], "messageCode": "…", "text": "…" } ],
  "notRead": [ { "what": "creator", "reason": "depth" } ],
  "highestWarning": 2,
  "verdict": { "decision": "review", "complete": true, "reasons": [ { "code": "…", "decision": "review", "messageCode": "…", "text": "…", "params": { }, "factIds": [ ], "proofs": [ ] } ] }
}
```

* **Codes are stable.** A fact kind and a warning code keep their meaning. New ones are added, so pass over a code you do not know.
* **Levels.** 1 is a note. 2 is a power or a cost the holder should know. 3 is a record of harm with its transactions. `highestWarning` is the highest level among the warnings and nothing more: there is no score.
* **Verdict.** The strictest of its reasons. When `complete` is false, a part was not read, and the decision is `review` or `block`.
* **Proofs.** Every fact and every warning carries the account at a slot or the transaction signatures it rests on.
* **What was not read** is named in `notRead` with the reason. A warning is made only from what was read.
* **Text** comes with its `messageCode` and `params`, so you can show your own words.

## Limits and errors

The free plan: 60 requests a minute, 300 credits of new reads a day, 200 transaction checks a day. An answer the core already holds costs no credits. `GET /v1/public/meta` shows the limits of your key and what it used today.

Errors have one shape:

```json
{ "error": { "code": "rate_limited", "message": "…", "messageCode": "…", "params": { } } }
```

| Status | `code` | What to do |
|---|---|---|
| 400 | `invalid_address` and others | fix the request. The message says what is wrong |
| 401 | `unauthorized` | send the key |
| 429 | `rate_limited` | wait the seconds in `Retry-After` |
| 503 | `busy_today` | the day's credits are spent. Wait the seconds in `Retry-After`. Held answers still serve |

The examples wait and repeat once on 429 and stop on 503.

## What the API keeps

A transaction sent for a check is simulated and dropped. It is not sent to the chain, not stored and not logged. The log of a call holds the route, the status, the time, the credits spent and a short hash of the IP address or of the calling account. The log holds a shortened address for a token or wallet check, and no address for a recipient check.

## License

[MIT](LICENSE).
