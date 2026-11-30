# EA SPORTS FC 25 — 2026/27 Squad Update (`Real27v2`)

This repository contains an updated squad file for **EA SPORTS FC 25 (PC)**.
The squad file updates club rosters for the **2026/27 season** (through November 2026).
It also updates player ratings and official 2026/27 shirt numbers.

> **CAUTION:** Use this squad file for **offline modes only** (Kick-Off, Tournament, and Career Mode). Do not use this file in online modes such as Ultimate Team or Online Seasons.

---

## Included Updates

- **2026/27 Real-Life Transfers:** More than 5,000 player transfers across all available leagues, including August–October 2026 deadline deals:
  - **FC Barcelona:** Rodri, Anthony Gordon, Karim Adeyemi, Gabriel Jesus, João Cancelo, Dominik Livaković
  - **Real Madrid:** Marc Cucurella, Trent Alexander-Arnold, Ibrahima Konaté, Bernardo Silva, Denzel Dumfries, Yan Diomande
  - **Arsenal:** Bruno Guimarães, Viktor Gyökeres, Ezri Konsa
  - **Liverpool:** Alexander Isak, Florian Wirtz, Bradley Barcola, Hugo Ekitiké, Ronald Araújo
  - **Manchester City:** Gianluigi Donnarumma, Enzo Fernández, Rayan Cherki, Marc Guéhi, Antoine Semenyo, Iliman Ndiaye
  - **Chelsea:** Emiliano Martínez, Morgan Rogers, João Pedro, Maxence Lacroix, Valentín Barco, Pep Chavarría
  - **Manchester United:** Youri Tielemans, Matheus Cunha, Bryan Mbeumo, Carlos Baleba, Andrey Santos
  - **Tottenham Hotspur:** Sandro Tonali, Omar Marmoush, Savinho, Mohammed Kudus, Xavi Simons, Andrew Robertson, Tosin Adarabioyo
  - **Other Major Clubs:** Ferran Torres & Maghnes Akliouche (PSG), Luka Modrić & Gonçalo Ramos (AC Milan), Curtis Jones, John Stones & Djed Spence (Inter Milan), Nick Woltemade, Kamil Grabara & Pape Matar Sarr (Juventus), Rafael Leão (Galatasaray), Mohamed Salah (Trabzonspor)
- **FC 27 Player Ratings and Stats:** Overall rating (OVR), potential, and 44 gameplay attributes match the FC 27 database for 13,282 players.
- **Official 2026/27 Shirt Numbers:** Club shirt numbers match the 2026/27 season with zero duplicate numbers per club.
- **In-Game Squad Name:** `Real27v2`

---

## Requirements

- **Platform:** Windows PC only. Consoles (PS4, PS5, Xbox, Nintendo Switch) do not support this file.
- **Game:** EA SPORTS FC 25 (offline mode).

---

## Installation Procedure

1. Download the squad file [`Squads20261129195707953`](./Squads20261129195707953):
   - Open the file in GitHub and select **Download raw file**, or clone this repository:
     ```bash
     git clone https://github.com/notwebe/FC25-Squad26-27.git
     ```
2. Open the Windows **Run** dialog: press **`Win + R`**.
3. Type the path below and press **Enter** to open the FC 25 `settings` folder:
   ```text
   %LOCALAPPDATA%\EA SPORTS FC 25\settings
   ```
   *(Full path: `C:\Users\<WindowsUsername>\AppData\Local\EA SPORTS FC 25\settings`)*
4. *(Recommended)* Copy your existing `Squads...` files to a separate backup folder.
5. Copy **`Squads20261129195707953`** into the `settings` folder.
   > **NOTE:** Keep the exact file name. Do not add a file extension such as `.txt` or `.bin`.
6. Start **EA SPORTS FC 25** in offline mode.
7. Go to **Settings (gear icon)** → **Profile** → **Load Squads**.
8. Select **`Real27v2`**.

---

## Game Mode Setup

- **Career Mode:** Select **Use Current Squads** when you start a new career. Do not select **Download Latest**, because that option overwrites your loaded squad file.
- **Kick-Off:** Set **Live Form** to **OFF** on the team selection screen (press `Y` or `△`).

---

## Troubleshooting and Notes

- **The `Real27v2` file does not show in Load Squads:**
  1. Go to **Manager Career** → **Create New** and stop at the squad selection screen.
  2. Return to the **Main Menu** without starting the career.
  3. Open **Settings** → **Profile** → **Load Squads** again. The `Real27v2` file will now show in the list.
- **Starting XI Lineups:** The transfer tool puts newly transferred players on the bench or in the reserves to protect existing formations. Adjust the Starting XI in **Edit Teams** → **Team Sheets**, or select **Auto-Pick**.
- **Missing New Players:** This update moves players who already exist in the base FC 25 database. New players who are not in the FC 25 database are not included.
