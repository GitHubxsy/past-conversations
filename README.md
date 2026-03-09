# Past Conversations Skill

A skill for OpenCode/OpenClaw that enables searching and recalling previous conversations from the local SQLite database.

## Description

Search and recall previous conversations from OpenCode's local SQLite database using only the `opencode db` command. Use this skill when the user asks to remember, recall, find, look up, or reference anything from past chats, sessions, code snippets, tool calls, or decisions.

This skill enables true long-term memory by querying the database directly via `opencode db`, which handles paths automatically and is more reliable than manual sqlite3.

## Usage

Always use `opencode db "YOUR_SQL_QUERY_HERE"` to execute queries. Do not use sqlite3 or assume database paths—`opencode db` takes care of that.

## Database Schema

### session table
Stores conversation metadata.
- **id** (text, PK)
- **title** (text)
- **time_updated** (integer, Unix ms)
- **parent_id** (text, for branches)

### part table
Stores individual message parts (e.g., text, tool calls, code edits).
- **id** (text, PK)
- **message_id** (text)
- **session_id** (text)
- **time_created** (integer, Unix ms)
- **time_updated** (integer, Unix ms)
- **data** (text, JSON object)

## Example Queries

### List recent sessions
```bash
opencode db "SELECT id, title, datetime(time_updated/1000, 'unixepoch') AS updated FROM session WHERE parent_id IS NULL ORDER BY time_updated DESC LIMIT 10;"
```

### Search text across all sessions
```bash
opencode db "SELECT p.session_id, s.title, datetime(p.time_created/1000, 'unixepoch') AS time, json_extract(p.data, '$.text') AS content FROM part p JOIN session s ON p.session_id = s.id WHERE json_extract(p.data, '$.type') = 'text' AND json_extract(p.data, '$.text') LIKE '%keyword%' ORDER BY p.time_created DESC LIMIT 15;"
```

## Installation

Copy this skill directory to your OpenCode/OpenClaw skills folder:

```bash
cp -r past-conversations ~/.openclaw/skills/
```

Or clone directly:

```bash
git clone https://github.com/yourusername/past-conversations.git ~/.openclaw/skills/past-conversations
```

## License

MIT
