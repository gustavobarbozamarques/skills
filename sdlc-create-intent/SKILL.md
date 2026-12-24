---
name: sdlc-create-intent
description: Use para capturar e esclarecer a intenção do autor, externalizando essa intenção de forma estruturada em um arquivo intend.md, eliminando dúvidas, ambiguidades e lacunas no processo.
---

# Criar intent.md

Registre a ideia uma única vez, nas palavras de quem a teve, em um arquivo intent.md. Esta skill termina na criação do arquivo intent.md. Não escreva spec, desenho técnico, plano de tarefas nem código.

## Papéis

- **Autor da ideia:** qualquer pessoa, inclusive não técnica. Descreve o problema e corrige o rascunho. Depois decide se ele segue para o Design
- **Você (IA):** conduz o brainstorm, pergunta como um analista e redige o arquivo.

## Passo 1: ouvir o problema

Peça ao autor que descreva, com as próprias palavras:

- o que não é possível fazer hoje
- quem é afetado
- como seria o cenário melhor
- o que fica dentro e fora do escopo
- quais as restrições

## Passo 2: brainstorm até ficar concreto

Faça rodadas de perguntas sobre escopo, usuários, restrições e critérios de sucesso.

- Faça poucas perguntas por vez. Junto com as perguntas, sugira 2 ou 3 respostas para o usuário escolher ou responder outra coisa.
- Não repita o que já foi respondido.
- Não invente respostas. O que ninguém souber vai para Questões em aberto.
- Preserve o vocabulário do autor; não converta em user stories nem em story points.

## Passo 3: redigir o arquivo

Use listas numeradas em cada uma das seções para fácil referência.

```markdown
# Intenção: <título curto>

- Autor: <nome>
- Data: <AAAA-MM-DD>
- Status: rascunho

## Problema
<O que não é possível hoje, quem sente e com que impacto.>

## Resultado esperado
<O que passa a ser possível e como saber que deu certo.>

## Usuários e sistemas afetados
<Pessoas, equipes e sistemas.>

## Escopo
<O que está dentro e fora do escopo.>

## Restrições
<Limites obrigatórios que devem ser seguidos.>

## Questões em aberto
<Dúvidas ainda sem resposta.>
```