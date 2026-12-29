# Inteligência Artificial Generativa como Apoio ao Gerenciamento de Riscos do Projeto Ágora

## 1. Descrição do projeto

O Projeto Ágora consiste no desenvolvimento de um assistente virtual institucional baseado em Inteligência Artificial Generativa para uma fundação de apoio à pesquisa, denominada ficticiamente **Fundação Alfa**.

A solução tem como finalidade auxiliar coordenadores de projetos de pesquisa no esclarecimento de dúvidas relacionadas a procedimentos administrativos, regras institucionais e utilização de um portal de gestão de projetos.

Entre os benefícios esperados estão a redução do tempo dedicado ao esclarecimento de dúvidas recorrentes, a padronização das orientações administrativas e a ampliação da autonomia dos coordenadores no acesso às informações institucionais.

A arquitetura proposta contempla modelos de linguagem de grande porte (_Large Language Models_ — LLMs) executados localmente, associados à técnica de geração aumentada por recuperação (_Retrieval-Augmented Generation_ — RAG). A solução prevê uma base de conhecimento versionada e auditável, mecanismos de rastreabilidade das respostas e encaminhamento de dúvidas quando não houver evidências documentais suficientes.

No cenário considerado, a infraestrutura inicial da aplicação encontra-se implementada, enquanto as funcionalidades de Inteligência Artificial estão em desenvolvimento ou planejamento.

Os principais desafios envolvem o orçamento limitado, as restrições de segurança e privacidade, o desempenho da infraestrutura local, a qualidade da documentação institucional, as alterações de requisitos e a sobrecarga da equipe.

**Contextualização acadêmica:** o cenário foi baseado em um projeto profissional real, adaptado e anonimizado para preservar informações sensíveis. A composição da equipe, o prazo de 12 semanas, determinadas dificuldades e a evolução temporal do cenário foram estabelecidos ou adaptados para fins acadêmicos, sem representar necessariamente as condições efetivas do projeto original.

## 2. Objetivo do exercício

O objetivo geral desta atividade é explorar a utilização de modelos de linguagem de grande porte como ferramentas de apoio ao gerenciamento de riscos e à tomada de decisão em projetos de software, considerando as boas práticas de gerenciamento de projetos do PMBOK.

Enquanto o produto Ágora utiliza Inteligência Artificial para auxiliar usuários em procedimentos administrativos, o exercício acadêmico emprega essa tecnologia para apoiar atividades de gestão do projeto.

Os objetivos específicos são:

- Identificar riscos técnicos, operacionais, organizacionais e gerenciais associados ao projeto.
- Realizar uma análise qualitativa dos riscos, considerando probabilidade, impacto, prioridade e interdependências.
- Definir estratégias de resposta compatíveis com as restrições e os objetivos do projeto.
- Elaborar uma comunicação executiva direcionada aos stakeholders, apresentando riscos, recomendações e decisões necessárias.

## 3. Metodologia de utilização da Inteligência Artificial

O exercício foi desenvolvido de maneira incremental, mediante a elaboração de prompts específicos para cada uma das quatro etapas.

Cada prompt estabeleceu o papel profissional a ser desempenhado pelo modelo, o contexto do projeto, os objetivos da análise, os critérios de avaliação, as restrições e o formato esperado das respostas.

Os resultados produzidos em cada etapa foram reutilizados como contexto para as etapas subsequentes, favorecendo a continuidade do raciocínio e a consistência entre os artefatos gerados.

A metodologia contemplou a revisão crítica das respostas, considerando sua coerência, adequação ao cenário, consistência das classificações e viabilidade das recomendações apresentadas.

A utilização da Inteligência Artificial foi orientada pelo princípio da **supervisão humana**, preservando a responsabilidade pela interpretação dos resultados, pela avaliação das recomendações e pela tomada de decisão.

## 4. Organização do repositório

O repositório está organizado em três diretórios principais, separando o histórico de prompts utilizados dos artefatos produzidos em cada área temática (`riscos/` e `comunicacao/`).

Essa estrutura permite acompanhar a evolução incremental do exercício e compreender a relação entre as instruções fornecidas à Inteligência Artificial e os resultados obtidos em cada etapa.

### 4.1. Estrutura de diretórios

```text
.
├── README.md
├── _historico_prompts/
│   ├── 00-contexto_inicial.md
│   ├── 01-idenficacao_riscos.md
│   ├── 02-analise_qualitativa.md
│   ├── 03-respostas_prompt.md
│   └── 04-comunicacao_executiva.md
├── comunicacao/
│   └── status-stakeholders.md
└── riscos/
    ├── analise.md
    ├── identicacao.md
    └── respostas.md
```

### 4.2. Navegação entre as etapas

| Etapa                                  | Descrição                                                                                    | Prompt utilizado                                                | Entregável                                                    |
| -------------------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------- |
| **00 — Contexto inicial**              | Contextualização inicial do Projeto Ágora utilizada como base para as etapas seguintes.      | [Contexto inicial](./_historico_prompts/00-contexto_inicial.md) | —                                                             |
| **01 — Identificação de riscos**       | Identificação e contextualização dos 15 riscos associados ao projeto.                        | [Prompt](./_historico_prompts/01-idenficacao_riscos.md)         | [Registro de riscos](./riscos/identicacao.md)                 |
| **02 — Análise qualitativa**           | Avaliação de probabilidade, impacto, prioridade e interdependências dos riscos.              | [Prompt](./_historico_prompts/02-analise_qualitativa.md)        | [Análise qualitativa](./riscos/analise.md)                    |
| **03 — Estratégias de resposta**       | Definição das estratégias, ações preventivas, contingências e indicadores de acompanhamento. | [Prompt](./_historico_prompts/03-respostas_prompt.md)           | [Estratégias de resposta](./riscos/respostas.md)              |
| **04 — Comunicação para stakeholders** | Elaboração de um e-mail executivo com base na evolução simulada do projeto.                  | [Prompt](./_historico_prompts/04-comunicacao_executiva.md)      | [Comunicação executiva](./comunicacao/status-stakeholders.md) |

### 4.3. Acompanhamento da evolução da atividade

Recomenda-se a leitura dos arquivos na ordem numérica dos prompts em `_historico_prompts/`, iniciando pelo contexto inicial e, em cada etapa, consultando primeiro o prompt utilizado e, em seguida, o respectivo entregável em `riscos/` ou `comunicacao/`.

O histórico de commits tem como finalidade registrar a evolução incremental do exercício, proporcionando rastreabilidade das alterações e permitindo acompanhar o processo de construção da atividade acadêmica.
