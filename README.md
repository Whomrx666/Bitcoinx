# BitcoinX

![bitcoinx preview](https://user-images.githubusercontent.com/Whomrx666/bitcoinx-preview.png)

<p align="center">
  <strong>Bitcoin & Crypto Learning Platform (Realistic Edition) Version 5.5</strong><br>
  <em>"All features are virtual and designed to simulate realistic Bitcoin earnings. No real transactions involved." – Mr.X</em>
</p>

---

## Introduction

BitcoinX is a comprehensive **educational and virtual crypto learning platform** designed to simulate the Bitcoin ecosystem in a realistic manner. It offers a variety of **30+ modules** including mining, trading, portfolio management, wallet operations, education lessons, quizzes, and many interactive features to help users understand Bitcoin, blockchain technology, and cryptocurrency mechanics — all without risking real funds.

Optimized for terminal environments with optional rich text and animations, BitcoinX runs smoothly on **Termux (Android)**, Linux, Windows, and other platforms supporting Python 3, with **no root access required**.

---

## Features

- **Virtual Mining Simulator** — Realistic hashrate, shares, accepted/rejected shares, and BTC mining rewards.
- **Trading Module** — Buy/sell BTC with virtual fiat currencies and real-time simulated market prices.
- **Multi-Currency Support** — Choose from USD, EUR, IDR, GBP, JPY, CNY, KRW, RUB, AUD, CAD.
- **Portfolio Management** — Track BTC value, fiat balance, trade history, and mining earnings.
- **Wallet Module** — Generate realistic Bitcoin addresses, manage fee levels, and review transactions.
- **Blockchain Network Info** — Simulated blockchain stats like block height, difficulty, mempool, active nodes.
- **Interactive Education** — 10+ topics explaining Bitcoin concepts with lessons and quizzes.
- **Virtual Airdrop, Staking, Lending & Bug Bounty** — Earn virtual BTC rewards by answering questions or simulated participation.
- **Mini-Games and Challenges** — Bitcoin Hunt, Trivia Quiz, Lottery, Cashback rewards, Surveys, Achievements.
- **Trading Bot & Mining Pool Simulations** — Practice automated trading strategies and pool mining effects.
- **Lightning Network & Block Explorer** — Simulated instant payments and block data exploration.
- **News Feed & Market Analytics** — Up-to-date Bitcoin news headlines and live market charts without flicker.
- **Save & Load Progress** — Persistent JSON save file to load your wallet and history.
- **Full ANSI and Rich Library Support** — Enhanced terminal output when Rich is installed, else graceful fallback.
- **Keyboard Interrupt Safety & Exit Handlers** — Smooth session termination with friendly messages.

---

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Bitcoinx.git
$ cd Bitcoinx
$ python3 install.py
```
## Run manually
```
$ python3 bitcoinx.py
```

*Note:* If `rich` library is not installed, some enhanced UI features will not be available. You can install it with `pip install rich` for best experience.

---

## Usage

1. **first** – Launch the platform by running:
```bash
python3 bitcoinx.py
```
2. **second** – On first run, you will be prompted to set your username, select fiat currency, and input starting fiat and BTC balances. You can also generate or input a Bitcoin wallet address.
3. **Third** – Navigate through the main menu with number inputs from `0` to `31`, selecting modules like Mining, Trading, Wallet, Education, etc.
4. **Fourth** – Each module is interactive with explanations and prompts designed to simulate realistic Bitcoin activities and rewards.
5. **Last** – Use the `Save Progress` option before exiting to keep your wallet data and trade history.

---

## Modules Overview

| #   | Module              | Description                                           |
|-----|---------------------|-------------------------------------------------------|
| 1   | Mining              | Virtual Bitcoin mining simulation                      |
| 2   | Trading             | Buy/sell BTC with live simulated prices                |
| 3   | Portfolio           | Overview of BTC & fiat balances and trade history      |
| 4   | Market Analytics    | Live price chart, volatility, volume data              |
| 5   | Wallet              | Manage BTC addresses, fee levels, and transactions     |
| 6   | Network             | Simulated blockchain network info                       |
| 7   | Education           | Lessons on Bitcoin and blockchain concepts             |
| 8   | Statistics          | User statistics including trades and earnings          |
| 9   | Bitcoin Hunt        | Mini-game to find rewards in simulated hidden places   |
| 10  | Airdrop             | Answer questions to claim virtual airdrops             |
| 11  | Staking             | Virtual BTC staking with daily virtual earnings         |
| 12  | Lending             | Virtual lending to earn interest                         |
| 13  | Bug Bounty          | Simulate bug hunting to earn coins                      |
| 14  | Referral Program    | Enter referral codes for rewards                        |
| 15  | Bitcoin Quiz        | Trivia questions about Bitcoin                          |
| 16  | Lottery             | Buy tickets and try your luck in virtual lottery       |
| 17  | Cashback Rewards    | Earn BTC cashback on mock purchases                     |
| 18  | Survey              | Complete quick surveys for rewards                      |
| 19  | Watch Ads           | Simulate watching ads to earn rewards                   |
| 20  | Daily Login Bonus   | Claim daily BTC bonus                                   |
| 21  | Achievements        | Unlock achievements for guessing challenges             |
| 22  | Mining Pool         | Join pools and earn shares virtually                    |
| 23  | Trading Bot         | Run a simulated auto-trading bot                        |
| 24  | Faucet              | Claim free BTC every 60 seconds virtually               |
| 25  | Lightning Network   | Send instant BTC payments simulated                      |
| 26  | Block Explorer      | View simulated recent blocks and transactions          |
| 27  | Transaction         | Send & receive virtual BTC with transaction history    |
| 28  | News Feed           | Read latest Bitcoin news headlines                      |
| 29  | About               | View information about BitcoinX and author             |
| 30  | Settings            | Change username, reset wallet, network, fee level      |
| 31  | Help                | Get tips and guidance about the platform                |
| 0   | Exit                | Exit application with option to save progress          |

---

## Saving & Loading Progress

BitcoinX stores your virtual wallet, trade history, and settings in a JSON file (`bitcoinx_save.json`). On startup, if this file exists, you will be prompted to load your previous progress or start fresh.

---

## Disclaimer

 **Important Notice**

BitcoinX is entirely a **virtual simulator** for educational and training purposes only. No real Bitcoin or cryptocurrencies are involved in any operations.

- Do **NOT** send or receive real BTC through this platform.
- This software does **NOT** connect to the actual Bitcoin blockchain or network.
- All balances and transactions are simulated.
- The author, Mr.X, is not responsible for any misuse or misunderstanding.

Use this tool to **learn and practice** Bitcoin concepts, trading, mining, and blockchain in a safe environment.

---

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrx.pages.dev)
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Bitcoinx-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>