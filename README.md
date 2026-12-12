# Nostr Voting (Streamlit)

A voting application built on the [Nostr](https://nostr.com) protocol, with a Python and [Streamlit](https://streamlit.io) interface. Users register with a Nostr key pair, vote on events, and publish their votes as Nostr events through a WebSocket relay connection. Administrators manage events and candidates from a dedicated dashboard.

## Features

- **Nostr client**: key pair generation, event signing (secp256k1 through `ecdsa`) and publishing over WebSocket.
- **Account flow**: registration and login, with user records stored locally.
- **Voting events**: administrators create events and candidates, and the database records whether a user has already voted.
- **Admin dashboard**: manage events, candidates and results from a separate view.
- **Charts and tables**: results displayed with pandas and Altair.
- **Image upload**: attach images to the voting interface.
- **Local persistence**: SQLite database, no external service required.

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Python |
| Interface | Streamlit, pandas, Altair, Pillow |
| Nostr and crypto | websocket-client, ecdsa |
| Storage | SQLite |

## Getting started

### Prerequisites

- Python 3.11 or later
- pip

### Installation

```bash
git clone https://github.com/ghostland-dev/vote-nostr-app-streamlit.git
cd vote-nostr-app-streamlit
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install ecdsa
streamlit run app.py
```

The app is available at `http://localhost:8501` by default.

> `ecdsa` is imported by the code but is not listed in `requirements.txt` yet, so it is installed explicitly above.

## Project structure

```text
app.py            Streamlit entry point: login, registration, events, navigation
admin.py          Admin dashboard
user.py           User-facing views
nostr_client.py   Key generation, event signing and relay communication
database.py       SQLite schema and data access
run.py            Additional Streamlit script with Nostr key and event helpers
requirements.txt  Python dependencies
```

## Known limitations

This project is a prototype and not a tamper-proof election system.

- Vote uniqueness is checked in the local database, not on the Nostr network.
- The SQLite database is local, so results are not shared across instances.
- Private keys are handled by the application, which is acceptable for a demo but not for production use.

## License

No license file is included yet. Please contact the author before reusing this code.

## Author

**Ismail Mouyahada**, Software Engineer and DevOps

- GitHub: [@ghostland-dev](https://github.com/ghostland-dev)
- Website: [ismail-mouyahada.com](https://www.ismail-mouyahada.com)
