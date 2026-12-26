# Copyright Protection

Protects photos and videos from being reposted by someone else.

An owner registers a photo or video once. The system hides an invisible watermark in it and records who owns it. A demo social network, **VibeSocial**, checks every upload against that registry and refuses copies posted by anyone else, including screenshots and crops.

## How it works

**Registering a photo or video**

1. The file is compared with everything already registered, so nobody can register a copy of someone else's work.
2. An invisible watermark with a unique ID is hidden in the brightness of the image, or in the frames of the video.
3. The owner, the watermark ID and a fingerprint of the content are saved, and also written to an Ethereum smart contract when a local blockchain is running.
4. The owner downloads the protected copy and shares that one.

**Uploading to VibeSocial**

Each upload goes through three checks:

| Check | What it catches | How |
|---|---|---|
| Watermark | Copies in which the hidden ID can still be read | DWT-DCT watermark, repeated across the whole image and read by majority vote |
| Fingerprint | Nearly identical copies, such as recompressed or slightly resized files | Perceptual hash, at most 8 of 256 bits different |
| Visual match | Screenshots, crops and photos of a screen | ORB feature matching, confirmed with a RANSAC homography |

If a copy is found, the upload is refused and the uploader sees who owns the original. The owner gets a notification with the name of the account that tried. If a check cannot be completed, the upload is refused as well, so an error never lets a copy through.

## Architecture

```
VibeSocial (React, port 4000)
      |                    \
      v                     v
Social API (port 8001) --> Registry API (port 8000) --> Ganache (port 7545, optional)
   FastAPI, SQLite            FastAPI, SQLite,            Ethereum smart contract
                              watermark engine
```

| Folder | Contents |
|---|---|
| `registry-backend` | Registration, watermarking, copy detection and blockchain access |
| `social-backend` | Accounts, posts, likes, comments, upload checks and violation log |
| `social-frontend` | VibeSocial, with the copyright registry built in |
| `registry-frontend` | Older separate website for the registry, no longer needed |

**Built with:** Python, FastAPI, SQLAlchemy, OpenCV, PyWavelets, SciPy, Web3.py, React, TypeScript, Vite and Tailwind CSS.

## Run it on Windows

You need Python 3 and Node.js 20.19 or later.

```bat
git clone https://github.com/Chethan101/copyright-protection.git
cd copyright-protection

python -m venv venv
venv\Scripts\pip install -r registry-backend\requirements.txt -r social-backend\requirements.txt

cd social-frontend
npm install
cd ..

START_ALL_SERVERS.bat
```

Then open http://localhost:4000.

To try it, create two accounts. Register a photo with the first one under **Registry**, then try to post a screenshot of it with the second one.

**Settings:** everything works without any configuration. Before putting it online, copy each `.env.example` to `.env` and replace the secret keys, because the default keys are public.

**Blockchain:** this part is optional. Without it, ownership is recorded only in the registry's database, and the app says so instead of showing a transaction number. To use it, [Ganache](https://archive.trufflesuite.com/ganache/) must run on port 7545 with the contract deployed, and its address must be in `registry-backend/app/contract_info.json`. The [contract](https://github.com/Chethan101/copyright-protection/blob/38d14f3fb9778c759cd21b4f538ed38260ef9364/backend/contracts/CopyrightRegistry.sol) and the [script that deploys it](https://github.com/Chethan101/copyright-protection/blob/38d14f3fb9778c759cd21b4f538ed38260ef9364/backend/deploy_contract.py) are in the first version of this project.

## Tests

```bat
cd registry-backend
..\venv\Scripts\python -m pytest

cd ..\social-backend
..\venv\Scripts\python -m pytest
..\venv\Scripts\python -m pytest -m e2e
```

All 181 tests passed in December 2026 (121 for the registry, 57 for the social network and 3 end-to-end). They do not need a blockchain.

## Limitations

- Every upload is compared with the whole registry, so checks get slower as the registry grows.
- The blockchain is a local test network, not a public one.
- Heavy editing, very small crops or blurry photos of a screen can hide a copy.
- Only VibeSocial is protected. Other social networks would have to use the registry's API.
