# SyncInfo

**Authenticated Flask API for Player Account Info**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000.svg)](https://flask.palletsprojects.com/)

SyncInfo is a Python Flask REST API using `httpx`, `cachetools`, Protocol Buffers, AES encryption, and environment-based API key validation (with optional expiry) to fetch and return decoded player account information.

> **Disclaimer:** Provided for educational and research purposes only.

---

## Features

- **API Key & Expiry Validation**: Verifies `key` against `API_KEY` and `API_KEY_EXPIRY` (`YYYY-MM-DD`) environment variables.
- **Protobuf Decoding**: Decodes binary responses using `app/proto/personalInfo_pb2.py` and `output_pb2.py`.
- **Async Upstream Fetching**: Uses `httpx` and `asyncio` inside `app/utils/res_data.py`.
- **CORS Enabled**: Ready for browser/frontend consumption via `Flask-Cors` and `vercel.json`.

---

## Requirements

- Python 3.10+
- Dependencies in `requirements.txt` (`Flask`, `Flask-Cors`, `httpx`, `protobuf`, `pycryptodome`, `cachetools`, `pymongo`, `python-dotenv`)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/SyncInfo.git
   cd SyncInfo
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set environment variables**
   Create a `.env` file in the root directory:
   ```env
   API_KEY=your_secret_api_key
   API_KEY_EXPIRY=2026-12-31
   ```

4. **Run the server**
   ```bash
   python main.py
   ```

---

## API Endpoints

### Fetch Account Info
`GET /info?uid=<player_uid>&key=<api_key>`

| Parameter | Required | Description |
| --- | --- | --- |
| `uid` | Yes | Target player UID |
| `key` | Yes | Valid API key matching `API_KEY` |

---

## Contributing & Security

- Review [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Report vulnerabilities privately via [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
