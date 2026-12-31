# DuckDB Dash Docset

Generate a [Dash](https://kapeli.com/dash)-compatible docset for DuckDB 2.0.1 from the official [DuckDB 2.0 documentation](https://duckdb.org/docs/2.0/).

## Prerequisites

- Node.js 24 LTS
- Git

## Setup

```bash
npm install
npm run clone
```

## Usage

```bash
npm run generate
```

This produces `DuckDB.docset/` which you can open directly in Dash:

```bash
open DuckDB.docset
```

Or install it to the default Dash docsets directory:

```bash
npm run install-docset
```

## What's included

- DuckDB 2.0 documentation, including SQL, clients, extensions, and how-to guides
- An offline installation summary with a link to DuckDB's interactive platform and client picker
- Syntax-highlighted code blocks
- Railroad diagrams on statement pages
- Callout boxes (Note, Warning, Tip, Best Practice, Deprecated)
- Full-text search enabled

### Search index

The search index includes:

| Source | Dash type | Example |
|---|---|---|
| SQL statements | Statement | `SELECT`, `CREATE TABLE` |
| Function pages | Function | `json_exists`, `list_transform` |
| Function aliases | Function | `json_extract_path`, `array_agg` |
| Data types | Type | `BIGINT`, `VARCHAR` |
| Query syntax | Section | `GROUP BY`, `WINDOW` |
| Expressions | Expression | `CASE`, `IN Operator` |
| Configuration | Setting | `Pragmas`, `Secrets Manager` |
| Everything else | Guide | Client APIs, extensions, guides |
| Section headings | (per page) | Deep links to `##`–`#####` headings |
