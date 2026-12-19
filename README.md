# oneshot

Plugin do Claude Code com a skill `oneshot`, que mantém um `ONESHOT.md` na raiz
do projeto com o prompt mínimo para reconstruir tudo a partir da intenção do
usuário. Regras em [skills/oneshot/SKILL.md](skills/oneshot/SKILL.md).

## Instalação por prompt

```text
Instale neste projeto o plugin oneshot do Claude Code, do repositório oficial
https://github.com/diogoead/claude-oneshot. Ao final, me lembre de rodar
/reload-plugins.
```

## Instalação manual

Na raiz do projeto:

```bash
claude plugin marketplace add diogoead/claude-oneshot --scope project
claude plugin install oneshot@oneshot --scope project
```

Os comandos declaram o marketplace e habilitam o plugin no
`.claude/settings.json`. Para carregá-lo, rode `/reload-plugins` ou abra uma nova
sessão.

Mesmo com esse arquivo commitado, cada pessoa precisa executar os comandos uma
vez por clone.
