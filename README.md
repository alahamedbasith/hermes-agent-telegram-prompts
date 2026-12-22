# Hermes Agent + Telegram: the prompts and files from my video

These are the exact prompts I used in my Tamil video where **Hermes Agent**, a free and open source AI agent, runs on my laptop and I control it from **Telegram** on my phone. My skill, the sample files and the setup commands are here too.

I used **Hermes Desktop 1.0.8** on Windows with the free model (`nous/welcome`).

![The Demo Cafe page Hermes made from one Telegram message](images/demo_cafe.jpg)

> The free model has a daily limit. For big jobs, use a paid model or your own API key. Never send passwords or bank details to the agent.

---

## What is in this repo

| Folder / file | What it is |
|---|---|
| `skills/ai-news-brief/SKILL.md` | The skill Hermes wrote for me in the video |
| `demo-files/messy/` | The 7 sample files for the sorting and expenses tests (made-up data) |
| `demo-files/cafe.html` | The coffee shop page Hermes made |
| `demo-files/ai-news-today.txt` | The news file Hermes saved on my laptop |

---

## Setup

1. Install **Hermes Desktop** from [hermesagent.com/desktop](https://hermesagent.com/desktop).
2. In the first setup, choose your theme and click **Use free model**.
3. To change the model: **Agents > Hermes > AI model**.
4. To use OpenRouter: create a key on [openrouter.ai](https://openrouter.ai), then **Agents > Hermes > AI providers & keys > Add key** and paste it in the **OpenRouter** box.

## Connect Telegram

1. In Telegram, search **BotFather** and open only the one with the blue tick.
2. Send `/newbot`, give a name, then a username that ends with `bot`. BotFather gives you a **token**.
3. If you already have a bot, send `/mybots`, choose the bot and click **API Token**.
4. In Hermes: **Connections > Messaging > Telegram**. Paste the token in the **Bot token** box, add your own user ID in **Allowed Telegram user IDs** and click **Save changes**.

> The token is your bot's password. Never show it to anyone. If it leaks, send `/revoke` to BotFather.

---

## The prompts

### 1. AI news

```
Summarize today's top 3 AI news in simple English and send it here
```

### 2. Save it as a file

```
Save that news summary as a text file at C:\ahamed\demo\ai-news-today.txt
```

### 3. Sort a messy folder

```
Sort the files in C:\ahamed\demo\messy into folders by type: Images, Documents, Data. Only move files inside that folder, do not delete anything. Then tell me what you moved.
```

### 4. Read an expenses file

```
Read expenses.csv in the Data folder. Tell me the total and how much I spent in each category.
```

### 5. Create a website

```
Create a simple one-page website for a coffee shop called Demo Cafe, with a menu and opening hours. One HTML file, no internet images. Save it as C:\ahamed\demo\cafe.html
```

![Sorting files and reading expenses from Telegram](images/telegram_tasks.jpg)

### 6. A daily routine

```
Every morning at 9am, send me the top 3 AI news in simple English here on Telegram.
```

Your laptop must be on at that time.

### 7. Memory

```
Remember this about me: my name is Ahamed, I make Tamil AI videos on YouTube, and I like short answers in simple English.
```

Start a fresh chat with `/new`, then test it:

```
What do you know about me?
```

```
Give me 3 video ideas for my channel. Number them, one line each.
```

### 8. Create a skill

```
Create a new skill called ai-news-brief: when I ask for AI news, find the top 3 AI stories of today, write 2 simple English lines each, and add the source name. Save it as a skill, then tell me the skill name.
```

Run it any time with `/ai-news-brief`.

Change the names, folders and times to match your own computer.

---

## Run it 24/7 on a VPS

These steps come from the official Hermes docs. I did not run them on a VPS in the video.

```
curl -fsSL https://hermesagent.com/install.sh | bash
hermes gateway setup
hermes gateway install
```

- In `hermes gateway setup`, choose Telegram and paste the bot token.
- Use a **different bot** for the VPS. One token cannot run in two places at the same time.
- An agent on a VPS cannot see the files on your laptop.

Docs: [Messaging gateway](https://hermesagent.com/docs/user-guide/messaging) | [Telegram](https://hermesagent.com/docs/user-guide/messaging/telegram) | [Team Telegram guide (VPS)](https://hermesagent.com/docs/guides/team-telegram-assistant)

---

## Credits

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research, MIT licence.
- Hermes Agent, Telegram and OpenRouter are trademarks of their owners. This repo is not official.

Made by Ahamed Basith. If this helped, subscribe to my YouTube channel for more Tamil AI tool videos.