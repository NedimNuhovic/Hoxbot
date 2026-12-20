# Hoxbot

Hoxbot is a Discord bot developed in Python that combines locally hosted artificial intelligence, database-driven responses, and Discord server automation.

The project integrates Ollama with Llama 3.1 to generate AI responses directly on the host machine without requiring a paid AI API subscription.

## Features

- AI-generated responses using locally hosted language models.
- Custom trigger words and automated responses.
- Persistent storage using Microsoft SQL Server.
- Discord role management.
- Message and event logging.
- Asynchronous command processing.
- Customizable AI personality through system prompts.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| discord.py | Discord API integration |
| Ollama | Local language model hosting |
| Llama 3.1 8B | AI response generation |
| Microsoft SQL Server | Persistent data storage |
| pyodbc | Database connectivity |
| python-dotenv | Environment variable management |
| asyncio | Asynchronous execution |

## Installation

The following instructions are intended for Windows users.

### 1. Prerequisites

Make sure you have the following installed:

- [Python 3.12](https://www.python.org/downloads/windows/)
- [Git](https://git-scm.com/download/win)
- [Ollama](https://ollama.com/download/windows)

For database functionality, you will also need:

- [Microsoft SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/install/install)
- [ODBC Driver 17 for SQL Server](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)

### 2. Clone the Repository

Open PowerShell and run:

```powershell
git clone https://github.com/NedimNuhovic/Hoxbot.git
Set-Location -Path .\Hoxbot
```

### 3. Create a Virtual Environment

```powershell
py -3.12 -m venv .venv
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```powershell
python -m pip install -r requirements.txt
```

If PowerShell prevents virtual environment activation, you can install the dependencies directly:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Setting Up Ollama

### 1. Install Ollama

Download and install Ollama from the official website.

https://ollama.com/download

After installation, open Ollama and verify that it is available through your terminal.

```powershell
ollama --version
```

### 2. Download the Language Model

Hoxbot currently uses Llama 3.1 8B.

Download the model using the following command:

```powershell
ollama pull llama3.1:8b
```

The model download is approximately 4.9 GB.

You can test the model independently by running:

```powershell
ollama run llama3.1:8b
```

Enter a message to verify that the model generates a response.

Type `/bye` to exit the interactive session.

### 3. Connect Ollama to Hoxbot

Ollama runs a local API server on the following address:

```text
http://127.0.0.1:11434
```

Hoxbot connects to this server using the Ollama Python library.

```python
import ollama

client = ollama.Client(
    host="http://127.0.0.1:11434"
)
```

This connection is already implemented in `hoxbot.py`.

The language model receives a system prompt defining its personality alongside the user's message and returns a generated response.

A simplified example of this integration is shown below.

```python
response = client.chat(
    model="llama3.1:8b",
    messages=[
        {
            "role": "system",
            "content": "You are a helpful Discord assistant."
        },
        {
            "role": "user",
            "content": "Hello, how are you?"
        }
    ]
)

print(response["message"]["content"])
```

Hoxbot uses `asyncio.to_thread()` to prevent AI generation from blocking Discord's asynchronous event loop.

No Ollama API key is required for local inference.

### 4. Using a Different AI Model

You can replace Llama 3.1 with another model supported by Ollama.

For example:

```powershell
ollama pull gemma3:4b
```

Then locate the following parameter inside `hoxbot.py`:

```python
model="llama3.1:8b"
```

Replace it with:

```python
model="gemma3:4b"
```

Make sure the selected model is installed locally.

## Discord Bot Configuration

### 1. Create a Discord Application

1. Visit the [Discord Developer Portal](https://discord.com/developers/applications).
2. Click **New Application**.
3. Enter a name for your application.
4. Navigate to the **Bot** section.
5. Generate and copy your bot token using **Reset Token**.

If you already have a bot token, you can use the existing one.

### 2. Enable Gateway Intents

Navigate to the **Bot** section and enable the following settings under **Privileged Gateway Intents**:

- Presence Intent
- Server Members Intent
- Message Content Intent

Save your changes.

These intents correspond to the events requested by the current implementation.

### 3. Configure Environment Variables

Create a file named `.env` in the project's root directory.

Add the following line:

```env
DISCORD_TOKEN=your_discord_bot_token_here
```

Replace the placeholder with your Discord bot token.

Hoxbot loads the token using `python-dotenv`.

```python
from dotenv import load_dotenv
import os

load_dotenv()

token = os.getenv("DISCORD_TOKEN")
```

The token is then passed to the Discord client when starting the bot.

```python
bot.run(token)
```

> **Security:** Never publish your Discord bot token or upload your `.env` file to GitHub. If your token is exposed, regenerate it immediately.

### 4. Invite the Bot to Your Server

1. Open your application in the Discord Developer Portal.
2. Navigate to **Installation**.
3. Enable **Guild Install**.
4. Select **Discord Provided Link**.
5. Under **Default Install Settings**, select the `bot` scope.
6. Grant the necessary permissions.
7. Save your changes.
8. Copy the installation link and open it in your browser.
9. Select your Discord server and authorize the bot.

Required permissions:

- View Channels
- Send Messages
- Read Message History

Additional permission for role management:

- Manage Roles

Administrator permissions are unnecessary.

### 5. Configure the Discord Channel

Hoxbot uses a designated channel for startup messages and event notifications.

To obtain your channel ID:

1. Open Discord.
2. Navigate to **User Settings → Advanced**.
3. Enable **Developer Mode**.
4. Right-click your desired text channel.
5. Select **Copy Channel ID**.

Open `hoxbot.py` and locate the `bot_channel_id` variable.

Replace its value with your channel ID.

```python
bot_channel_id = 123456789012345678
```

The channel ID must be an integer without quotation marks.

## Database Configuration

Hoxbot uses Microsoft SQL Server to store custom trigger words and their corresponding responses.

The database is optional for AI commands but required for automatic keyword responses.

### 1. Create the Database

Open SQL Server Management Studio and connect to your SQL Server instance using Windows Authentication.

The default instance used by Hoxbot is:

```text
.\SQLEXPRESS
```

Open a new query and execute the following SQL script:

```sql
USE master;
GO

IF DB_ID(N'hox_db') IS NULL
    EXEC(N'CREATE DATABASE hox_db');
GO

USE hox_db;
GO

IF OBJECT_ID(N'dbo.response_table', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.response_table (
        trigger_word NVARCHAR(200) NOT NULL PRIMARY KEY,
        response NVARCHAR(2000) NOT NULL
    );
END;
GO
```

### 2. Configure the Database Connection

The default connection string inside `hoxbot.py` is:

```python
connection = (
    "DRIVER={ODBC Driver 17 for SQL Server};"
    "SERVER=.\\SQLEXPRESS;"
    "DATABASE=hox_db;"
    "Trusted_Connection=yes;"
    "Encrypt=yes;"
    "TrustServerCertificate=yes;"
)
```

Modify the server name and driver version if your local configuration differs.

The Windows account running Hoxbot must have permission to read, insert, and delete records in the response table.

### 3. How Keyword Matching Works

When a user sends a regular message, Hoxbot searches the database for matching trigger words.

If multiple trigger words match, the longest matching trigger is prioritized.

Example:

| Trigger Word | Response |
|--------------|----------|
| hello | Hey there! |
| good morning | Good morning! How are you? |
| python | Python is a programming language. |

Custom responses remain stored in the database after the bot restarts.

## Running Hoxbot

Make sure Ollama is running before starting the bot.

If the Ollama server is stopped, start it in a separate terminal:

```powershell
ollama serve
```

If Ollama is already running in the background, skip this step.

Start Hoxbot from the project directory:

```powershell
.\.venv\Scripts\python.exe .\hoxbot.py
```

After successfully connecting, the bot should appear online and send a startup message to the configured Discord channel.

Test the AI integration by sending the following message in Discord:

```text
hoxer What is artificial intelligence?
```

The bot should generate a response using your locally hosted language model.

## Available Commands

The default command prefix is `hox`.

| Command | Description |
|---------|-------------|
| `hoxer <message>` | Generate an AI response using Ollama. |
| `hoxadd` | Add a custom trigger and response. |
| `hoxclear` | Remove an existing trigger. |
| `hoxme` | Assign yourself the hox role. |
| `hoxnt` | Remove your hox role. |
| `hoxhox` | Execute a role-restricted command. |
| `hoxhelp` | Display available commands. |

### AI Conversation

```text
hoxer Explain object-oriented programming.
```

### Adding a Custom Response

```text
hoxadd | hello | Hello there!
```

Sending a message containing `hello` will now trigger the stored response.

### Removing a Custom Response

```text
hoxclear | hello
```

Make sure to include spaces on both sides of the `|` separator.

### Role Management

Create a Discord role named `hox` for the role management commands to function.

The bot's role must be positioned above the `hox` role in the server's role hierarchy.

The self-assignable role should have no elevated permissions.

## Logging

Hoxbot maintains two local log files.

| File | Purpose |
|------|---------|
| `discord.log` | Discord API events and debugging information. |
| `message.log` | Unmatched user messages and author names. |

Both log files are excluded from version control.

Use a private test server during development and inform members about message logging before deploying the bot to a shared server.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Invalid Discord token | Verify the token inside `.env`. |
| Missing privileged intents | Enable all three requested gateway intents. |
| Ollama connection refused | Verify that Ollama is running on port 11434. |
| Model not found | Download the model using `ollama pull`. |
| Database connection error | Verify the SQL Server instance and ODBC driver. |
| Bot ignores messages | Check Message Content Intent and channel permissions. |
| Channel returns None | Verify the configured channel ID. |
| Role assignment fails | Check Manage Roles permissions and role hierarchy. |

## Current Limitations

- AI responses do not retain conversation history.
- Database operations are synchronous.
- Custom trigger management currently lacks permission restrictions.
- AI response speed depends on the host computer's hardware.

## Potential Improvements

- Persistent AI conversation history.
- Asynchronous database operations.
- Discord slash command support.
- Configurable AI personalities.
- Role-based command authorization.
- Improved exception handling.
- Support for multiple Discord servers with independent configurations.

## Project Purpose

Hoxbot is a personal software development project created to explore the integration of locally hosted language models with Discord, relational databases, and asynchronous Python programming.

The project provides practical experience with API integration, database management, event-driven programming, and local AI inference.

## Author

**Nedim Nuhovic**

[GitHub Profile](https://github.com/NedimNuhovic)
Ollama refuses the connection	Open the Ollama app. If the server is stopped, run ollama serve in a separate terminal. Only one server can use port 11434 at a time.
Model missing	Run ollama pull llama3.1:8b and verify the model name in step 2.
Setup references
Discord bot setup · Discord channel IDs · Ollama on Windows
