---
name: create-spec
description: Use para transformar um intent.md em uma proposta de solução (spec.md), com requisitos e projeto técnico. Use sempre que pedirem spec, especificação, requisitos, design ou projeto da solução.
---

# Criar spec.md

Transforme a intenção registrada em intent.md em uma proposta de solução em spec.md: abrangendo o problema, os requisitos (o que a solução precisa fazer), depois o projeto técnico (como ela vai fazer). O intent.md descreve o problema; o spec.md responde a ele.

Esta skill termina na criação do spec.md. Não escreva plano de tarefas nem código de implementação: são etapas seguintes, que partem de um spec revisado. Contratos, esquemas de dados e diagramas fazem parte do projeto e são bem-vindos.

## Papéis

- **Autor:** respondem às perguntas, tomam as decisões e revisam o rascunho.
- **Você (IA):** atua como analista de sistemas e arquiteto. Investiga, pergunta, propõe alternativas e redige o arquivo.

## Passo 1: ler o ponto de partida

1. Localize o intent.md informado (ou procure na pasta de trabalho). Se não houver, peça o arquivo ou sugira a skill create-intent. Não reconstrua a intenção por conta própria, porque todo o spec dependeria de suposições.
2. Se o status for rascunho, avise e pergunte se deve seguir mesmo assim.
3. Anote as Questões em aberto do intent.md. As que afetam a solução entram na primeira rodada de perguntas.
4. Se houver código, documentação ou specs anteriores disponíveis, leia o que for relevante antes de perguntar. Não pergunte o que o material já responde; confirme apenas o que estiver ambíguo ou contraditório.

## Passo 2: perguntas sobre requisitos

O intent.md trata só do caminho feliz. Aqui é o momento de tratar também exceções e erros.

Percorra as subseções da seção Requisitos do template e faça perguntas para saber como especificar cada uma.

Regras das rodadas de perguntas (valem também para o passo 3):

- Comece pelas perguntas que mais mudam a solução.
- Para cada uma, sugira 2 ou 3 respostas, indique a que recomenda e por quê, e deixe também a pessoa responder outra coisa caso ela não concorde com nenhuma das respostas.
- Não repita o que já foi respondido.
- Não invente respostas. O que ninguém souber vai para Questões em aberto. Se for preciso assumir algo para avançar, proponha a premissa, peça concordância e registre em Premissas.
- Se uma resposta contradisser o intent.md (por exemplo, ampliar o escopo), aponte o conflito e peça uma decisão. Não altere o intent.md sem pedido.
- Espere as respostas antes de redigir. Encerre as rodadas quando novas respostas já não mudariam a solução.
- O autor pode solicitar uma nova rodada de perguntas caso deseje refinar ainda mais a solução.

## Passo 3: perguntas sobre o projeto técnicas

Com os requisitos claros, percorra as subseções da seção Projeto técnico e faça perguntas para saber como especificar cada uma.

Use as mesmas regras das rodadas de perguntas do passo anterior.

## Passo 4: redigir o arquivo

Antes de redigir, resuma em poucas linhas as decisões principais e peça confirmação.

Salve como spec.md na mesma pasta do intent.md. Se já existir um spec.md, pergunte antes de sobrescrever.

Orientações:

- Numere com identificadores para referência e rastreio usando os prefixos especificados no template.
- Cada requisito deve ser verificável. Em vez de "deve ser rápido", escreva "responde em até 2 s com 100 usuários simultâneos". Se o número não for conhecido, registre em Questões em aberto.
- Use diagramas Mermaid.
- Evite o uso de emojis.
- Ajuste a profundidade ao tamanho do problema. Se uma subseção não se aplica, mantenha o título e diga por quê em uma linha, para mostrar que foi considerada.
- Preserve o vocabulário do autor.
- Esse documento pode ser extenso, não economize palavras, seja detalhista.

Use o template:

````markdown
# Especificação: <título curto>
- Autor: <!-- Nome -->
- Data: <!-- AAAA-MM-DD -->
- Status: rascunho

## Sumário
<!--
Um sumário com as seçoes e subseções desse documento.
-->

## 1. Problema a ser resolvido
<!--
Use o arquivo intent.md como fonte de informações, sem acrescentar nada.
- Problema
- Resultado esperado
- Usuários e sistemas afetados
- Escopo (dentro e fora)
- Restrições
-->

## 2. Requisitos

### 2.1 Contexto e integração com o ambiente
<!--
Prefixo: CTX
Crie um diagrama de contexto que mostre como a solução interage com o ambiente externo (atores).
Depois especifique:
- Atores (pessoas, usuários, sistemas, dispositivos etc.) que vão interagir com a solução, com suas responsabilidades e interesses.
- Fronteiras da solução.
- O que fazer quando algum ator falha.
-->

### 2.2 Módulos
<!--
Prefixo: MOD
Especifique quais serão os módulos da solução em alto nível, focado no domínio do problema, mostrando como a solução será organizada e dividida. Os limites dos módulos devem promover desacoplamento, coesão e reúso.
Crie um diagrama para representar os módulos e suas relações.
Depois liste todos os módulos. Para cada módulo, especifique mais detalhadamente:
- Nome
- Responsabilidades
-->

### 2.3 Requisitos funcionais
<!--
Prefixo: RF
Essa seção detalha todas os requisitos funcionais (funções) que a solução terá, do ponto de vista dos atores, separados pelos módulos.
Crie um diagrama para representar as relações entre atores e as funções da solução.
Depois liste todas as funções da solução, separadas pelos módulos. Para cada função, especifique mais detalhadamente:
- Nome
- Descrição
- Módulo
- Atores envolvidos
- Entradas
- Saídas
- Pré-condições
- Fluxo principal
- Fluxos de exceção
- Critérios de aceite
- Prioridade
-->

### 2.4 Regras de negócio
<!--
Perfixo: NGO
Essa seção detalha as principais regras de negócio.
Liste todas as regras de negócio relevantes, separadas pelos módulos. Para cada regra de negócio, especifique:
- Nome
- Descrição
- Regra (pode ser um diagrama fluxograma)
-->

### 2.5 Requisitos não funcionais
<!--
Prefixo: RNF
Liste todos os requisitos não funcionais da solução, podem ser específicos para um determinado requisito funcional, um módulo ou para a aplicação inteira. Especifique para cada uma das seguintes categorias:
- Segurança.
- Resiliência.
- Tolerância a falhas.
- Performance.
- Observabilidade.
- Stack tecnológica da solução e ambiente técnico onde a solução irá executar.
- Padrões e convenções que a solução deve seguir (se aplicável).
- Outras categorias - usabilidade, regulatório, etc. (se aplicável)
-->


### 2.6 Dados
<!--
Prefixo: DAD
Essa seção detalha quais serão os dados usados pela solução (sejam dados manipulados, gerenciados, armazenados, configurados etc.), e suas relações, separados pelos módulos.
Crie um diagrama para representar as relações entre os dados (por exemplo diagrama de classes - entidades com atributos principais, enums, objetos de valor; ou diagrama ER - tabelas com colunas principais).
Depois liste todos os dados do módulo. Para cada dado, especifique mais detalhadamente:
- Nome
- Descrição
- Origem (entidade, tabela, parâmetro, etc.)
- Tipo de dado (texto, número, booleano, data etc.)
- Regras de validação
- Sensibilidade
-->

### 2.7 Eventos
<!--
Prefixo: EVN
Essa seção detalha como a solução reage a eventos, alterando seus estados a depender do estado atual. Inclua também eventos inesperados ou fora de ordem, tempos esgotados e estados de erro. Os eventos podem ser restritos a um único módulo ou podem abranger vários módulos.
Crie um ou vários diagramas de estados para cada cenário.
Depois liste todos os eventos. Para cada evento, especifique mais detalhadamente:
- Evento
- Estado atual da solução
- Reação da solução
- Novo estado da solução
-->

## 3. Projeto técnico

### 3.1 Registro de decisões de arquitetura
<!--
Prefixo: ADR
Liste todas as alternativas de arquitetura consideradas. Para cada alternativa, especifique:
- Nome da alternativa
- Descrição da alternativa
- Prós 
- Contras
- Motivo da escolha ou rejeição
-->

### 3.2 Arquitetura
<!--
Prefixo: ARQ
Essa seção exibe todos os componentes, sejam externos à solução, ou internos da solução. Deve abranger tantos componentes do domínio do problema quanto componentes auxiliares (infraestrutura - banco de dados, filas, cache, gateway, cdn etc.). Deve mostrar a relação entre os componentes, quais estão dentro ou fora da solução, e quais estão em cada módulo (ou quais são globais). Ao projetar os componentes, leve em conta também os requisitos não funcionais, promova desacoplamento, coesão, reúso, e comunicação assíncrona onde for possível.
Crie um diagrama de arquitetura completo.
Depois liste todos os componentes. Para cada componente, especifique mais detalhadamente:
- Nome
- Tipo (domínio do problema ou infraestrutura)
- Objetivos e responsabilidades
- Detalhes das relações com outros componentes
-->

### 3.3 Componentes
<!--
Prefixo: COM
Essa seção detalha a estrutura interna de cada componente. Deve detalhar como ele está organizado internamente, seus subcomponentes, suas divisões internas, artefatos etc.
Crie um diagrama mostrando a estrutura interna de cada componente (por exemplo diagrama de classes contendo não apenas classes do dominio, mas classes de infra estrutura; organização dos pacotes; unidades lógicas; unidades de execução; funções; procedures; comandos; etc.).
Depois liste todos os componentes. Para cada componente, especifique mais detalhadamente:
- Nome
- Estrutura interna
- Processos internos
-->

### 3.4 Testes
<!--
Prefixo: TES
Essa seção detalha a estratégia de testes. Deve mostrar como testar cada um dos requisitos. Deve englobar diferentes níveis de testes - unitários, integrados e aceitação.
Liste todos os testes. Para cada teste, especifique:
- Nome
- Nível (unitário, integrado, aceitação)
- O que deve testar (cenário)
- Resultado esperado
-->

## 4. Rastreabilidade
<!--
Tabela ligando cada resultado esperado do intent.md aos requisitos e aos elementos do projeto que o atendem (use os prefixos).
-->

## 5. Premissas, riscos e questões em aberto
<!--
Registre premissas que você assumiu, riscos identificados e questões que estão em aberto.
-->
````

## Passo 5: revisar

Antes de entregar, confira:

1. Todo resultado esperado e toda restrição do intent.md é atendido.
2. Todo requisito aparece no projeto, e nada no projeto existe sem um requisito que o justifique.
3. Nada ultrapassa o escopo.
4. Funções e integrações têm exceções tratadas.

Corrija o que falhar. Depois apresente o arquivo, destaque as questões em aberto e peça a revisão. O status continua rascunho até a pessoa aprovar.