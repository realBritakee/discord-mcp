# Contributing

Thanks for helping. This is a small fork of [SaseQ/discord-mcp](https://github.com/SaseQ/discord-mcp), so changes that are not specific to this fork are best sent upstream as well.

## Report a problem or suggest something

Use the issue forms. Search the existing issues first. One problem per issue. Never post your bot token.

## Build and try it

1. Install JDK 21 or newer and Maven.
2. `mvn -DskipTests package`
3. Run `java -jar target/discord-mcp-1.0.0.jar` with `DISCORD_TOKEN` (and optionally `DISCORD_GUILD_ID`) set in the environment. Use a test server and a test bot.

## Pull requests

- Keep a pull request to one change.
- Follow the style of the existing services (`@Tool` methods, clear error messages, reason for the audit log where Discord supports it).
- List new or changed tools in the README.
- Never commit tokens, `.env` files or private IDs.
- By contributing you agree that your change is released under the MIT licence of this project.
