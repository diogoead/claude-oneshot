# oneshot

Crie um repositório que seja um plugin do Claude Code com a skill `oneshot`,
para ser habilitado apenas nos projetos que devam utilizá-lo (não na home do
usuário). O plugin não inclui hook: cada projeto decide se configura um
`PreToolUse` no próprio repositório. O repositório no GitHub é
`diogoead/claude-oneshot`.

A skill `oneshot` mantém atualizado o arquivo `ONESHOT.md` na raiz do
repositório. Esse arquivo reúne, de forma extremamente concisa, o prompt
necessário para reconstruir o projeto:

- Registra apenas a intenção do usuário: pedidos explícitos e escolhas feitas
  em resposta a perguntas. Nunca detalhes de implementação, decisões internas
  do agente ou detalhes circunstanciais. Reaproveitado do zero, o prompt pode
  gerar uma implementação diferente, e tudo bem.
- Não deixa de fora requisitos nem detalhes técnicos mencionados
  explicitamente, mas só inclui o que não se deriva do que já está no arquivo.
- Não faz referência a itens de arquivos gerados no projeto (ex.: "passo 1" do
  plano), que seriam diferentes em uma reconstrução. Se o usuário pede um passo
  de um plano ou especificação, entra apenas a ideia geral dele, sem detalhes de
  implementação, e somente se necessário.
- Reescreve os pedidos com boa redação, simples e objetiva, sem redundância.
- As respostas do usuário a perguntas das sessões vão ao final, numa seção
  `Definições`, como lista simples de sentenças normais, na afirmativa ou
  negativa, e não no formato de pergunta e resposta.
- Se novas sessões contradizem decisões anteriores, reescreve o arquivo para
  que a última versão do prompt gere a última versão do repositório.
- Usa o idioma em que o projeto é construído; se for pedido um idioma
  específico para arquivos do projeto (ex.: README), segue esse idioma.

A skill roda antes de cada commit, para que o `ONESHOT.md` atualizado entre no
próprio commit.

Este repositório segue a própria skill e tem um README mínimo, sem repetir o
que já está nos outros arquivos. O README tem duas seções
independentes: "Instalação por prompt", com um bloco de código contendo o prompt
para instalar o plugin em um projeto a partir do repositório oficial, só com o
que o agente não inferiria sozinho e um lembrete do reload; e "Instalação
manual", com os comandos a executar.
