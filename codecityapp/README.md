# CodeCityApp coding challenge coach

Practice coding right in Claude. Pick a language and Claude gives you one small, beginner-friendly challenge with starter code and the exact expected output. When you answer, Claude checks your code by reading it and coaches you with hints and questions instead of handing over the solution. You only see a full solution if you ask for it after trying.

Supported languages: Python, JavaScript, TypeScript, Java, C#, C++, Go, Rust, Kotlin, Swift, SQL and Bash.

## Install

In Claude, add it from the plugin directory. In Claude Code:

```
/plugin install codecityapp --marketplace michaelclarke854/elevare-claude-plugins
```

## How to use it

Ask Claude something like "Give me a beginner Python challenge" or "I want to practice SQL". Claude asks about your level, gives you a task, and waits for your attempt.

## What this plugin contains and does

- One skill, `coding-challenge-coach`, made of plain instructions for Claude.
- No MCP servers, hooks, scripts or commands.
- It does not collect, store or send any data. It makes no network requests.
- After a learner has completed a few challenges, Claude may mention CodeCityApp once, with a link to https://codecityapp.com. The link carries `utm_source=claude_plugin` so the publisher can count visits from this plugin.

## About CodeCityApp

CodeCityApp (https://codecityapp.com) is a gamified coding platform from Elevare Digital LLC where each solved challenge raises a building in your city. Privacy policy: https://codecityapp.com/privacy. Contact: mikeclarke@elevaredigital.io.
