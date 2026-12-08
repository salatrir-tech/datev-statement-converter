# DATEV Statement Converter

BETA. Converts bank statements in MT940, camt.053 or CSV (German, English, French or Arabic headers) to JSON and to a DATEV EXTF Buchungsstapel CSV (format 700, version 13). **Not DATEV-certified and not tested with DATEV software.** Check the import with your tax advisor. Tested on synthetic statements only.

## How accounts are chosen
You pass the bank account (or an SKR03/SKR04 default) and contra accounts with simple rules. The service does not guess accounts.

## Endpoints
- `GET /health`
- `GET /v1/formats`
- `POST /v1/parse`: statement to JSON
- `POST /v1/datev/export`: statement to DATEV EXTF CSV

Hosted version on RapidAPI (free plan): https://rapidapi.com/salatrirtech/api/datev-statement-converter . The free host may sleep (about 1 min cold start).

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production. MIT license.
