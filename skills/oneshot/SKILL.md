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
- Somente o que não se deriva do que já está no arquivo. Antes de incluir algo,
  pergunte: sem isto, outra sessão que partisse só do `ONESHOT.md` chegaria a um
  resultado equivalente? Se sim, não inclua.

## O que não entra

- Detalhes de implementação.
- Decisões tomadas por você (agente), mesmo que estejam no código.
- Detalhes circunstanciais da sessão (erros, tentativas, ferramentas, ambiente).
- Redundância.
- Referências a itens de arquivos gerados no projeto, como "passo 1 do plano" ou
  "seção 3 da spec". Esses arquivos sairiam diferentes em uma reconstrução, e a
  referência perderia o sentido.

Reaproveitado do zero, o prompt pode gerar uma implementação diferente. Isso é
esperado.

## Pedidos que apontam para um passo

Quando o usuário pede "o próximo passo", ou um passo específico de um plano ou
especificação, o pedido em si não entra. Leia o passo apontado e:

- Se ele é desdobramento do que o `ONESHOT.md` já diz, não inclua nada. É o caso
  mais comum.
- Se traz algo que não se deriva de lá, inclua só a ideia geral, como capacidade
  ou resultado esperado do projeto, sem número, nome do passo ou detalhes de
  implementação.
- Se ultrapassa um limite de etapa registrado no arquivo (ex.: "gere apenas a
  especificação"), atualize o limite, para que ele não exclua o que já foi
  construído.
- Requisitos que o usuário acrescentou ao pedir o passo seguem as regras normais.

Exemplo: para "implemente o passo 4", sendo ele o cadastro de cursos, nada entra
se o arquivo já prevê esse cadastro. Se não prevê, entra "A secretaria cadastra
cursos", e não "Implemente o passo 4 do plano".

## Como escrever

- Reescreva os pedidos com boa redação, simples e objetiva. O usuário às vezes
  se enrola ao explicar um requisito; registre o que ele quis dizer.
- Use o idioma em que o projeto está sendo construído. Se o usuário pediu um
  idioma específico para os arquivos do projeto (ex.: README), use esse idioma.
- O que o usuário definiu ao responder perguntas vai ao final, numa seção
  `## Definições`, como lista simples de sentenças normais, afirmativas ou
  negativas, que se entendam sem a pergunta. Ex.: "O sistema funciona por
  completo sem IA. IA é opcional.", e não "O sistema funciona por completo sem
  IA?: Sim, IA é opcional.". Sem definições, omita a seção.
- Se uma sessão contradiz decisões anteriores, reescreva o arquivo (prompt e
  definições) para que a última versão do prompt gere a última versão do
  repositório. Não acumule histórico.

## Passos

1. Leia o `ONESHOT.md` atual, se existir.
2. Reúna os pedidos e as respostas do usuário desde a última atualização.
3. Descarte o que já se deriva do arquivo. Se não sobrar nada, só corrija o que
   no texto atual contrariar estas regras; não havendo o que corrigir, deixe o
   arquivo como está.
4. Incorpore o restante, reescrevendo o que mudou e removendo o que ficou
   obsoleto ou redundante.
5. Se o arquivo mudou, adicione-o ao stage (`git add ONESHOT.md`) para que entre
   no commit.
