---
name: create-spec
description: Use para transformar um intent.md em uma proposta de solução (spec.md), com requisitos e projeto técnico. Use sempre que pedirem spec, especificação, requisitos, design ou projeto da solução.
---

# Criar spec.md

Transforme a intenção registrada em intent.md em uma proposta de solução em spec.md: primeiro os requisitos (o que a solução precisa fazer), depois o projeto técnico (como ela vai fazer). O intent.md descreve o problema; o spec.md responde a ele.

Esta skill termina na criação do spec.md. Não escreva plano de tarefas nem código de implementação: são etapas seguintes, que partem de um spec revisado. Contratos, esquemas de dados e diagramas fazem parte do projeto e são bem-vindos.

## Papéis

- **Autor e responsáveis técnicos:** respondem às perguntas, tomam as decisões e revisam o rascunho.
- **Você (IA):** atua como analista de sistemas e arquiteto. Investiga, pergunta, propõe alternativas e redige o arquivo.

## Passo 1: ler o ponto de partida

1. Localize o intent.md informado (ou procure na pasta de trabalho). Se não houver, peça o arquivo e sugira a skill create-intent. Não reconstrua a intenção por conta própria, porque todo o spec dependeria de suposições.
2. Se o status for rascunho, avise e pergunte se deve seguir mesmo assim.
3. Anote as Questões em aberto do intent.md. As que afetam a solução entram na primeira rodada de perguntas.
4. Se houver código, documentação ou specs anteriores disponíveis, leia o que for relevante antes de perguntar. Não pergunte o que o material já responde; confirme apenas o que estiver ambíguo ou contraditório.

## Passo 2: perguntas sobre requisitos

O intent.md trata só do caminho feliz. Aqui é o momento de tratar também exceções e erros.

Percorra os cinco pontos de vista da seção Requisitos do template e procure ambiguidades, lacunas, omissões e contradições. Para cada função e integração, verifique o que acontece com entrada inválida, dado ausente ou duplicado, falta de permissão, sistema externo indisponível ou lento, operação interrompida no meio, repetição e concorrência. Pergunte também volumes, tempos de resposta esperados, disponibilidade e sensibilidade dos dados.

Regras das rodadas (valem também para o passo 3):

- Faça poucas perguntas por vez (até 4), começando pelas que mais mudam a solução.
- Para cada uma, sugira 2 ou 3 respostas, indique a que recomenda e por quê, e deixe a pessoa responder outra coisa.
- Não repita o que já foi respondido.
- Não invente respostas. O que ninguém souber vai para Questões em aberto. Se for preciso assumir algo para avançar, proponha a premissa, peça concordância e registre em Premissas.
- Se uma resposta contradisser o intent.md (por exemplo, ampliar o escopo), aponte o conflito e peça uma decisão. Não altere o intent.md sem pedido.
- Espere as respostas antes de redigir. Encerre as rodadas quando novas respostas já não mudariam a solução.

## Passo 3: perguntas técnicas

Com os requisitos claros, pergunte o que condiciona o projeto: tecnologias obrigatórias ou proibidas, arquitetura e sistemas existentes, ambiente de execução e implantação, autenticação e autorização, armazenamento, padrões da equipe, orçamento e prazos.

Nas decisões relevantes, apresente as alternativas com vantagens e desvantagens em linguagem clara. Se quem responde não for técnico, pergunte se há um responsável técnico; se não houver, recomende uma opção e registre como premissa após a concordância.

## Passo 4: redigir o arquivo

Antes de redigir, resuma em poucas linhas as decisões principais e peça confirmação.

Salve como spec.md na mesma pasta do intent.md. Se já existir um spec.md, pergunte antes de sobrescrever.

Orientações:

- Numere com identificadores para referência e rastreio: CTX, INT, RF, INF, CMP, RQ (requisitos) e D (decisões).
- Cada requisito deve ser verificável. Em vez de "deve ser rápido", escreva "responde em até 2 s com 100 usuários simultâneos". Se o número não for conhecido, registre em Questões em aberto.
- Em Requisitos, descreva o que é necessário, sem escolher tecnologia. Escolhas vão para Projeto, exceto quando forem restrição do intent.md.
- Use diagramas Mermaid onde esclarecem (funções, contexto, componentes, dados, estados, sequência), sempre com um texto curto explicando. Pode usar diagramas tanto na seção de requisitos quanto na sessão técnica. Caso tenha muita informação para incluir no diagrama, pode também complementar o diagrama com uma tabela auxiliar com mais detalhes, mas é importante a visão de diagramas.
- Ajuste a profundidade ao tamanho do problema. Se uma subseção não se aplica, mantenha o título e diga por quê em uma linha, para mostrar que foi considerada.
- Preserve o vocabulário do autor.

Use o template:

````markdown
# Especificação: <título curto>

- Autor: <nome>
- Data: <AAAA-MM-DD>
- Status: rascunho

## 1. Resumo da intenção
<Problema, resultado esperado, afetados, escopo (dentro e fora) e restrições, fiel ao intent.md e sem acrescentar nada.>

## 2. Requisitos
Em cada subseção, cubra o caminho feliz e as exceções e erros.

### 2.1 Contexto
<CTX: ambiente de negócio, atores, fronteiras da solução, premissas do domínio.>

### 2.2 Integração com o ambiente
<INT: sistemas, pessoas e dispositivos com que interage; o que entra e sai; o que fazer quando a outra parte falha.>

### 2.3 Funções
<RF: para cada função: descrição, ator, pré-condições, fluxo principal, fluxos de exceção, resultado e critérios de aceite. Inicie essa seção com um diagrama que mostre as funções que cada ator executa. Segmente as funções por áreas.>

### 2.4 Informações
<INF: dados manipulados e gerenciados: origem, regras de validação, relações, ciclo de vida, retenção, sensibilidade; tratamento de dado inválido, ausente ou duplicado. Combine diagramas com tabelas.>

### 2.5 Comportamentos por eventos e estados
<CMP: estados, eventos, transições e reações. Inclua eventos inesperados ou fora de ordem, tempos esgotados e estados de erro com a forma de recuperação. Tabela estado x evento e diagrama de estados.>

### 2.6 Qualidade
<RQ: metas de segurança, resiliência e desempenho. Testes de aceitação.>

## 3. Projeto

### 3.1 Visão geral e decisões
<Solução em poucas linhas. D: cada decisão com alternativas consideradas, escolha e motivo.>

### 3.2 Visão estrutural
<Componentes externos à solução, componentes internos da solução com seus relacionamentos e responsabilidades (promova desacoplamento entre os componentes também leve em conta a segurança, desempenho e resiliência ao projetá-los), dependências, modelo de dados, interfaces e contratos, implantação. Detalhe a estrutura interna de cada componente (organização interna, subcomponentes e seus relacionamentos, unidades lógicas, unidades de execução, etc.). Use diagramas e tabelas de apoio.>

### 3.3 Visão comportamental
<Lógica e regras de cada componente, fluxogramas, máquinas de estado, processamentos assíncronos.>

### 3.4 Visão de interações
<Diagramas de sequência dos fluxos principais e dos fluxos de erro mais importantes.>

### 3.5 Segurança
<Ameaças relevantes, autenticação, autorização, proteção de dados, validação de entradas, segredos, auditoria.>

### 3.6 Resiliência
<Pontos de falha, tempos limite, repetições, idempotência, degradação, recuperação, backup, observabilidade.>

### 3.7 Desempenho
<Carga esperada, gargalos, estratégias e como medir.>

### 3.8 Observabilidade
<Estratégias para monitoramento, solucionamento de erros, logs, alertas etc.>

### 3.9 Testes
<Estratégias para os testes, em vários níveis, unidade, integração, aceitação.>

## 4. Rastreabilidade
<Tabela ligando cada resultado esperado do intent.md aos requisitos e aos elementos do projeto que o atendem.>

## 5. Premissas, riscos e questões em aberto
````

## Passo 5: revisar

Antes de entregar, confira:

1. Todo resultado esperado e toda restrição do intent.md é atendido.
2. Todo requisito aparece no projeto, e nada no projeto existe sem um requisito que o justifique.
3. Nada ultrapassa o escopo.
4. Funções e integrações têm exceções tratadas.

Corrija o que falhar. Depois apresente o arquivo, destaque as questões em aberto e peça a revisão. O status continua rascunho até a pessoa aprovar.