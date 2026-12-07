# Document intelligence

A file arrives from a desk, a Slack DM, a Drive folder, or a mailbox. It is scanned before it is opened. It is stored only after a ledger row exists. The person is told the file was received before any model runs. An identical file is named and not written again. A blank page is held and named. A changed invoice waits for a yes. Nothing is deleted.

This repository is the public record of that build. The safety rules are running. The host is still one machine, so identity, retention, and job control are not yet the managed services production needs. Secrets stay in env files. They are not in this tree.

## The problem

Invoices and contracts arrive in chat, mail, and a shared drive. The failure that matters is a wrong value written as if it were final. A run that stops and says why is a success. Received is not approved. Silence is not a yes.

## What the ledger guarantees

Postgres is the book. A private bucket holds the originals. Redis is the queue. n8n decides the next step and does not own the rows.

- A content hash is unique. Two uploads of the same bytes take one lock. The second waits, then is told the existing id. No second row is written, and no second model call is spent.
- Different bytes with the same invoice or contract identity are not applied on their own. Yes supersedes the old row and accepts the new one in one transaction. No leaves the new file held.
- The file is scanned before it is opened, before it is stored, and again before a worker reads the pages. A flagged file is refused. If the scanner does not finish, the file is not opened.
- A file of ten pages or fewer is one model call per page that has text. A longer file is grouped about ten pages at a time, one call at a time. Two groups that disagree leave the field blank. A page with no text is read with OCR. An empty page is held and named, and it is not sent on.
- A value keeps the page or section it came from, and a short excerpt. A total without a page is not a total.
- Amounts are omitted from the query for anyone outside finance. The page does not merely hide a column.
- While an update is in progress, the desk, Slack, mail, and Drive do not start a new read. A file that arrives is kept, and the person is told the desk is not offline.

## Prototype and production

Running now: the ledger, the private bucket, the queue, the four doors, role-split desk views, and the hold-during-update path. Identity on the desk is still a staff map, not company SSO. The sheet downstream teams read is a copy of the ledger. It is not the book.

Production, specified in [01-docs/design.md](01-docs/design.md), replaces that staff map with company SSO, fills the sheet from an approved row, and turns the sample files into tests. The three samples are already in [03-samples](03-samples): a clean invoice, the same invoice revised, and a contract whose second page is blank.

## How to read the tree

| Path | What it is |
|---|---|
| [01-docs](01-docs) | The written design and the submission |
| [02-src/desk](02-src/desk) | The page, the checks, and the sheet copy |
| [02-src/doors](02-src/doors) | Slack, Drive, the mailbox, and the archive queue |
| [02-src/workflows/current](02-src/workflows/current) | The running book, in run order |
| [04-run](04-run) | Compose, the ledger SQL, and the start scripts |

```bash
docker compose -f 04-run/docker-compose.yml --env-file 04-run/.env up -d
```

Copy `.env.example` to `.env` and `04-run/.env.example` to `04-run/.env`. Keys stay in those files.
