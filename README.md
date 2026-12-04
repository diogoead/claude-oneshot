# oneshot

Plugin do Claude Code com a skill `oneshot`, que mantém um `ONESHOT.md` na raiz
do projeto com o prompt mínimo para reconstruir tudo a partir da intenção do
usuário. Regras em [skills/oneshot/SKILL.md](skills/oneshot/SKILL.md).

## Uso

No `.claude/settings.json` do projeto:

```json
{
  "extraKnownMarketplaces": {
    "oneshot": { "source": { "source": "github", "repo": "diogoead/claude-oneshot" } }
  },
  "enabledPlugins": { "oneshot@oneshot": true }
}
```
