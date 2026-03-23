# How to AI — Starter Data

A sample of the 10 most recent posts from the [How to AI](https://ruben.substack.com) newsletter by **Ruben Hassid** — the #1 AI newsletter with 395,000+ subscribers.

## What's inside

- 10 newsletter posts in Markdown format
- Each post includes frontmatter with title, date, subtitle, and original URL
- MCP configuration for AI tool integration

## Usage

### Read directly
Each `.md` file in `posts/` is a self-contained newsletter post.

### Use with AI tools
Drop the posts into Claude, ChatGPT, or your favorite LLM:
- Analyze writing patterns
- Search for specific topics
- Generate summaries
- Build on the workflows

### MCP Integration
Use the included `mcp-config.json` to give your AI assistant direct access:

```json
{
  "mcpServers": {
    "howtoai-data": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-filesystem", "./posts"]
    }
  }
}
```

## Want the full archive?

Get all 72 posts + automatic updates at **[data.howtoai.com](https://howtoai-data.vercel.app)** (free for subscribers).

## About

[How to AI](https://ruben.substack.com) teaches practical AI workflows — no jargon, just step-by-step guides with screenshots. 2 emails a week.

By [Ruben Hassid](https://ruben.substack.com) · 395K+ subscribers · 760K LinkedIn followers
