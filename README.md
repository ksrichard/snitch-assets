<p align="center"><img src="snitch-icon.png" width="128" alt="Snitch, a detective rat in a fedora"></p>

<h1 align="center">Snitch</h1>
<p align="center"><b>It tells you when the whales move.</b> 🐀</p>

<p align="center"><a href="https://railway.com/deploy/snitch"><img src="https://railway.com/button.svg" alt="Deploy on Railway"></a></p>

Snitch watches the Solana wallets you choose and reports every buy and sell they
make, on any venue, the moment it lands on chain: live in a web UI, on Telegram,
or to your own webhook. Every trade is saved to your own Postgres.

It is a **monitor, not a trader**: it holds no keys, signs nothing and sends no
transactions.

**[See the full tour →](https://ksrichard.github.io/snitch-assets/)**

![Snitch's activity page](img/activity.webp)
<sub>Shown with sample data.</sub>

## Get your own

1. Click **Deploy on Railway** above. You get Snitch and its Postgres database,
   already wired together.
2. Open the Snitch service's **Variables** tab and copy `API_TOKEN`: it's your
   password.
3. Open the service's public URL, log in, and paste a wallet address.

## This repository

The landing page (`index.html`, served by GitHub Pages) and the public images for
the Railway listing:

- `snitch-icon.png`: the logo, 512×512
- `snitch-icon.svg`: the logo as SVG
- `img/`: screenshots and the social preview card
