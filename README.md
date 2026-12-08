# DATEV Statement Converter

BETA. Free host may sleep (about 1 min cold start). Converts MT940, camt.053 and CSV bank statements (German, English, French, Arabic headers) to JSON and to a DATEV EXTF Buchungsstapel CSV (format 700, version 13). Account numbers come only from your inputs: you set the bank account (or SKR03/SKR04 default) and the contra accounts. Not a DATEV product, not DATEV-certified, not tested with DATEV software. Check the import with your tax advisor.

## Endpoints
- GET /health: Health check
- GET /v1/formats: Supported formats
- POST /v1/parse: Parse a statement to JSON
- POST /v1/datev/export: Export a statement as DATEV EXTF CSV

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production.

MIT license.
