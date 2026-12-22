# DeployVera agent skill

A skill that tells an AI coding agent what [DeployVera](https://deployvera.com) is, what it is not, and how to deploy and debug projects on it.

## Install for Claude Code

```bash
git clone https://github.com/deployvera/skills.git deployvera-skills
mkdir -p ~/.claude/skills && cp -r deployvera-skills/skills/deployvera ~/.claude/skills/
```

Other agents that read `SKILL.md` files can use the same folder. To let the agent deploy, also add the [DeployVera MCP server](https://github.com/deployvera/deployvera-mcp).

The skill states no prices; the live catalog is https://api.deployvera.com/api/plans.

## Türkçe

Bu skill, yapay zekâ kodlama aracınıza DeployVera'nın ne olduğunu, ne olmadığını ve projelerin nasıl yayınlanıp hatalarının nasıl giderileceğini anlatır. Kurulum için yukarıdaki iki komutu çalıştırın.
