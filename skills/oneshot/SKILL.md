---
name: oneshot
description: Mantém atualizado o ONESHOT.md na raiz do repositório, com o prompt mínimo que reúne a intenção do usuário para reconstruir o projeto. Use sempre antes de cada commit, para que o ONESHOT.md atualizado entre no próprio commit.
---

# oneshot

Mantém o arquivo `ONESHOT.md` na raiz do repositório: um prompt extremamente
conciso que, usado do zero, permite reconstruir o projeto. Rode antes de cada
commit.

## O que entra

- Apenas a intenção do usuário: o que ele pediu explicitamente e as escolhas
  que fez ao responder perguntas.
- Todos os requisitos e detalhes técnicos mencionados explicitamente pelo
  usuário, sem deixar nenhum de fora.

## O que não entra

- Detalhes de implementação.
- Decisões tomadas por você (agente), mesmo que estejam no código.
- Detalhes circunstanciais da sessão (erros, tentativas, ferramentas, ambiente).
- Redundância.

Reaproveitado do zero, o prompt pode gerar uma implementação diferente. Isso é
esperado.

## Como escrever

- Reescreva os pedidos com boa redação, simples e objetiva. O usuário às vezes
  se enrola ao explicar um requisito; registre o que ele quis dizer.
- Use o idioma em que o projeto está sendo construído. Se o usuário pediu um
  idioma específico para os arquivos do projeto (ex.: README), use esse idioma.
- Perguntas feitas ao usuário e suas respostas vão ao final, numa seção
  `## Definições`, como lista simples: `- Pergunta: Resposta`. Sem perguntas e
  respostas, omita a seção.
- Se uma sessão contradiz decisões anteriores, reescreva o arquivo (prompt e
  definições) para que a última versão do prompt gere a última versão do
  repositório. Não acumule histórico.

## Passos

1. Leia o `ONESHOT.md` atual, se existir.
2. Reúna os pedidos e as respostas do usuário desde a última atualização.
3. Incorpore-os ao arquivo, reescrevendo o que mudou e removendo o que ficou
   obsoleto ou redundante.
4. Adicione o `ONESHOT.md` ao stage (`git add ONESHOT.md`) para que entre no
   commit.
