---
name: past-conversations
description: |
  Search and recall previous conversations from OpenCode's local SQLite database using only the `opencode db` command.
metadata:
  openclaw:
    emoji: 💬
---

# Past Conversations Skill

Search and recall previous conversations from OpenCode's local SQLite database using only the `opencode db` command.

## When to Use

Use this skill when the user asks to remember, recall, find, look up, or reference anything from past chats, sessions, code snippets, tool calls, or decisions. This skill enables true long-term memory by querying the database directly via `opencode db`, which handles paths automatically and is more reliable than manual sqlite3.

## Important

Always use `opencode db "YOUR_SQL_QUERY_HERE"` to execute queries. Do not use sqlite3 or assume database paths—`opencode db` takes care of that.

## Database Schema Overview

### session table
Stores conversation metadata.
- **id** (text, PK)
- **title** (text)
- **time_updated** (integer, Unix ms)
- **parent_id** (text, for branches)
- etc.

### part table
Stores individual message parts (e.g., text, tool calls, code edits).
- **id** (text, PK)
- **message_id** (text)
- **session_id** (text)
- **time_created** (integer, Unix ms)
- **time_updated** (integer, Unix ms)
- **data** (text, JSON object)
  - In 'data' JSON: Look for `{"type": "text", "text": "actual content"}` or other types like "tool_call", "code_edit", etc.

## Query Guidelines

- Use SQLite syntax with JSON functions like `json_extract(data, '$.type') = 'text'` to filter text content.
- Time is in milliseconds Unix epoch; convert with `datetime(time_created/1000, 'unixepoch')` for readable dates.
- Join session and part tables for context (e.g., session title with part content).
- Add filters: `LIKE '%keyword%'` for text search, time ranges with `time_created > unixepoch('YYYY-MM-DD')*1000`.
- Limit results with `LIMIT 10-20` to avoid overwhelming output.
- Parse results: `opencode db` outputs tabular or JSON-like text; extract and summarize key info.

## Step-by-Step Process

1. **Analyze user request**: Identify keywords, time frames, topics, or session titles.
   - Example: "Recall our discussion on React hooks last week" → Keywords: "React hooks", Time: recent 7 days.

2. **Generate a precise SQL query** based on the request.
   - Start broad: Search session titles first if possible.
   - Then drill down to part content.
   - Use OR for multiple keywords, GROUP BY session_id for organization.

3. **Execute**: Run `opencode db "SELECT ..."` via code execution or shell.

4. **Parse and Summarize Results**:
   - Extract session_id, title, timestamps, and relevant text/tool data.
   - Summarize: "In session [title] on [date], we discussed: [key excerpt]. Full context: [quoted text]."
   - If multiple matches, list top 3-5 with summaries.
   - Handle no results: "No matching conversations found; try broader keywords."

5. **Respond to User**: Provide concise, actionable recall without dumping raw SQL output.

## Example Queries

### List recent sessions
```bash
opencode db "SELECT id, title, datetime(time_updated/1000, 'unixepoch') AS updated FROM session WHERE parent_id IS NULL ORDER BY time_updated DESC LIMIT 10;"
```

### Search text across all sessions
```bash
opencode db "SELECT p.session_id, s.title, datetime(p.time_created/1000, 'unixepoch') AS time, json_extract(p.data, '$.text') AS content FROM part p JOIN session s ON p.session_id = s.id WHERE json_extract(p.data, '$.type') = 'text' AND json_extract(p.data, '$.text') LIKE '%keyword%' ORDER BY p.time_created DESC LIMIT 15;"
```

### Filter by time
Add `"AND p.time_created > unixepoch('2026-02-01')*1000"`

### Tool calls
```bash
json_extract(p.data, '$.type') = 'tool_call' AND json_extract(p.data, '$.name') LIKE '%tool_name%'
```

### Code edits
```bash
json_extract(p.data, '$.type') = 'code_edit'
```

## Advanced Features

- **Pagination**: Use `OFFSET` for large results (e.g., `LIMIT 10 OFFSET 10`).
- **Aggregation**: `opencode db "SELECT COUNT(*) FROM session;"` for stats.
- **Full session dump**: For a specific session_id, query all parts ordered by time_created.
- **Error Handling**: If query fails (e.g., syntax error), debug and retry with corrected SQL.

## Summary

This skill turns OpenCode into a persistent, searchable knowledge base. Use it proactively for continuity in long-term projects.
