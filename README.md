# Coze Xiaohongshu Content Extractor

> A Claude Code Skill that extracts content from Xiaohongshu (Little Red Book) links via the Coze API.

## Overview

This Skill enables Claude Code to parse Xiaohongshu links provided by users, calling a Coze AI agent to extract and return the content of Xiaohongshu notes.

## Prerequisites

- A valid Coze API Key (apply on [Coze Platform](https://www.coze.com))
- Claude Code environment

## Installation

### Option 1: Clone the Repository

```bash
git clone https://github.com/<your-username>/coze-xiaohongshu-sjl.git
cd coze-xiaohongshu-sjl
```

### Option 2: Manual Installation

Place the `coze-xiaohongshu-sjl-SKILL.md` file into your Claude Code Skill directory.

## Configuration

Set the following environment variables in your project's `CLAUDE.md`:

```bash
COZE_API_KEY=your_api_key_here
COZE_AGENT_ID=7621761310703173684
```

> **Note:** `COZE_AGENT_ID` has a default value and typically doesn't need to be changed. `COZE_API_KEY` must be obtained from the [Coze Platform](https://www.coze.com).

## Usage

When you provide a Xiaohongshu link in Claude Code, the Skill triggers automatically. You can also call it manually:

```
/coze-xiaohongshu-sjl <xiaohongshu-link>
```

## Limitations

1. Only supports **publicly visible** Xiaohongshu links — private or deleted content cannot be extracted
2. API call frequency is subject to your Coze account quota limits
3. Extracted content must be used in compliance with applicable laws and must not infringe Xiaohongshu users' copyrights or privacy

## License

[MIT](LICENSE)
