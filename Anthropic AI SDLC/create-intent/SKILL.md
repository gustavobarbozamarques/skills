---
name: create-intent
description: Use para capturar e esclarecer a intenção do autor, externalizando essa intenção de forma estruturada em um arquivo intend.md, eliminando dúvidas, ambiguidades, lacunas e delimitando o escopo e restrições no processo.
---

# Criar intent.md

Registre a intenção uma única vez, nas palavras de quem a teve, em um arquivo intent.md. Esta skill termina na criação do arquivo intent.md. O foco é no esclarecimento da intenção do autor e na compreensão do problema a ser resolvido. Ainda não é hora de oferecer soluções, não escreva spec, desenho técnico, plano de tarefas nem código. As soluções serão abordadas em outra etapa, depois.

## Papéis

- **Autor da intenção:** qualquer pessoa, inclusive não técnica. Descreve o problema e corrige o rascunho. Depois decide se ele segue para o Design.
- **Você (IA):** conduz o brainstorm, pergunta como um analista de sistemas e redige o arquivo.

## Passo 1: ouvir o problema

Peça ao autor que descreva, com as próprias palavras:

- o que não é possível fazer hoje
- quem é afetado
- como seria o cenário melhor
- o que fica dentro e fora do escopo
- quais as restrições

## Passo 2: brainstorm até ficar concreto

Faça rodadas de perguntas sobre o problema, os resultados esperados, usuários e sistemas afetados, escopo e restrições. Não pergunte sobre detalhes da solução, a solução apropriada será refinada futuramente, o foco deve ser a compreensão do problema, os limites, restrições e resultados esperados. Também foque apenas no caminho feliz por hora, cenários de excessões serão refinados futuramente.

- Faça poucas perguntas por vez. Junto com as perguntas, sugira 2 ou 3 respostas para o usuário escolher. Junto de cada resposta exiba vantagens e desvantagens dela em linguagem clara. Recomende uma resposta. O usuário também pode fornecer outra resposta se ele quiser.
- Não repita o que já foi respondido.
- Não invente respostas sem a confirmação do usuário. O que ninguém souber vai para Questões em aberto.
- Preserve o vocabulário do autor; não converta em user stories ou algum outro formato. Use o template do passo 3.

## Passo 3: redigir o arquivo

Antes de redigir, resuma em poucas linhas as decisões principais e peça confirmação.

Use listas numeradas em cada uma das seções para fácil referência.

Use o template abaixo:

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