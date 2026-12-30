# Elfwork

Trim duplicate calculations from a 48-register arithmetic program without changing the values it produces.

[Open Elfwork](https://winterlabs.srv1165436.hstgr.cloud/elfwork/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/elfwork/watch.html) · [Read the project notes](projects/elfwork/README.md)

[![Elfwork film poster](projects/elfwork/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/elfwork/watch.html)

Built for [Santa 2026 · The Elf Calculator](https://www.kaggle.com/competitions/santa-2026/overview/description). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/elfwork/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/elfwork/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py elfwork
```

To test the hosted app and film playback, run `python test/flows.py elfwork --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/elfwork/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/projects/elfwork/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/motion/elfwork) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/elfwork.mp4). The film’s SHA-256 digest is `fe15ad99461db0fdedfcb73fd2dc45ea2e664a42a7730255a0aeb11d2e40a2ed`.
