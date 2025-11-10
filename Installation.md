---

## ⚙️ Install:
### 1️. [Install TIDAL-DL-NG](https://github.com/exislow/tidal-dl-ng) login with your credentials, and configure as needed (ffmpeg). Must have an active subscription to [Tidal](https://tidal.com/).
**Note the path of tidal-dl-ng, you'll need it for the .env. Command on Ubuntu:*
```bash
which tidal-dl-ng
```

### 2️. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/discord-tidal-bot.git
cd discord-tidal-bot
```
### 3. Install dependencies

```bash
npm install
```

### 4. Create .env

Create a file named .env (sudo nano .env) in the project root directory and fill in your credentials:

```bash

DISCORD_TOKEN=your_discord_bot_token_here
CLIENT_ID=your_discord_bot_client_id
GUILD_ID=your_test_server_id
GOOGLE_CSE_ID=your_google_cse_id
GOOGLE_API_KEY=your_google_api_key
TIDAL_DL_NG_PROCESS_PATH=path_to_process
```

### 5. Deploy commands and start program:

```bash
node deploy-commands.js

node index.js
```
## GOOGLE CSE AND API

<img width="715" height="543" alt="googlecse" src="https://github.com/user-attachments/assets/59f93be9-0f2b-4004-9e0d-3c3f8377c491" />
<img width="717" height="598" alt="googlecsefilter" src="https://github.com/user-attachments/assets/1856556c-627f-4097-bea5-2f6b7d6038aa" />
<img width="745" height="595" alt="api-page-redirect-on-cse-page" src="https://github.com/user-attachments/assets/1b6dc73f-14da-4029-9f25-4e73c9f50792" />
<img width="1030" height="539" alt="apilocation" src="https://github.com/user-attachments/assets/e3a5c44d-027a-461c-bb6d-680405b8476a" />


