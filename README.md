# Kamolon Osh — Backend (iiko POS & QR Bill Service)

Node.js and Express backend service for **Kamolon Osh** that integrates with the **iiko POS** API to retrieve live table bills and generate printable table QR code cards.

## Features

- **Live Table Bill Lookup (`GET /get-bill/:tableNum`):** Authenticates with the iiko API (`api-ru.iiko.services`), fetches active orders by table, and returns an itemized receipt view.
- **Branded QR Code Generator (`GET /generate-qr?tableNum=<id>`):** Generates a `400x600` PNG card featuring a scannable QR code linked to the table's bill URL.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express
- **Libraries:** `axios`, `cors`, `qrcode`, `canvas`

## Repository Structure

- `server.js` — Express server, iiko API client, bill endpoint, and PNG QR code generator
- `package.json` — Project metadata and dependencies
- `.gitignore` — Git ignore rules
- `LICENSE` — MIT License

## Companion Frontend

- [`wakhr1yor/kamolon-osh-menu`](https://github.com/wakhr1yor/kamolon-osh-menu) — Static QR table bill viewer hosted on GitHub Pages.

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- An iiko API login key (`IIKO_API_LOGIN`)

### Installation & Running Locally

```bash
git clone https://github.com/wakhr1yor/kamolon-backend.git
cd kamolon-backend
npm install
```

Set the required environment variable and start the server:

```bash
export IIKO_API_LOGIN=your_iiko_api_login
export PORT=10000
npm start
```

On Windows PowerShell:

```powershell
$env:IIKO_API_LOGIN = "your_iiko_api_login"
$env:PORT = "10000"
npm start
```

## API Endpoints

| Method | Path | Query / Params | Description |
| --- | --- | --- | --- |
| `GET` | `/get-bill/:tableNum` | `tableNum` (path) | Fetches the active iiko order for the specified table |
| `GET` | `/generate-qr` | `tableNum` (query) | Returns a PNG QR code card for the specified table |

## License

This project is licensed under the [MIT License](LICENSE).