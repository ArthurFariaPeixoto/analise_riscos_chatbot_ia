# Projeto Ágora — Etapa 2: Análise Qualitativa dos Riscos

## 1. Introdução

A análise qualitativa dos riscos do projeto Ágora tem como finalidade avaliar a probabilidade de ocorrência dos eventos identificados na Etapa 1 e seus possíveis impactos sobre os objetivos do projeto, permitindo estabelecer uma ordem de prioridade para as etapas posteriores do gerenciamento de riscos.

A avaliação utiliza como referência as boas práticas de gerenciamento de riscos do _Project Management Body of Knowledge_ (PMBOK), considerando as particularidades de projetos de desenvolvimento de software baseados em Inteligência Artificial Generativa.

O horizonte temporal da análise compreende o desenvolvimento, a entrega e a aceitação inicial da primeira versão funcional do assistente virtual, cujo prazo estimado de desenvolvimento é de 12 semanas.

## 2. Metodologia de análise

A metodologia adotada fundamenta-se na utilização de uma matriz de probabilidade e impacto 5×5, permitindo a classificação dos riscos conforme sua relevância para os objetivos do projeto.

As escalas, os intervalos de pontuação e os critérios de classificação utilizados foram definidos especificamente para este exercício acadêmico. Sua adoção é compatível com as práticas de análise qualitativa de riscos do PMBOK, sem representar uma padronização obrigatória estabelecida pelo guia.

### 2.1. Escala de probabilidade

A probabilidade representa a possibilidade de materialização de determinado risco durante o horizonte temporal considerado.

| Valor | Classificação | Critério de avaliação                                                       |
| :---: | ------------- | --------------------------------------------------------------------------- |
|   1   | Muito baixa   | Ocorrência excepcional, sem indícios relevantes no cenário.                 |
|   2   | Baixa         | Ocorrência possível, porém pouco provável diante das condições atuais.      |
|   3   | Moderada      | Ocorrência plausível, com fatores condicionantes presentes.                 |
|   4   | Alta          | Ocorrência provável, com evidências ou condições favoráveis significativas. |
|   5   | Muito alta    | Ocorrência altamente provável diante das condições atuais.                  |

### 2.2. Escala de impacto

O impacto representa a magnitude das consequências decorrentes da materialização de determinado risco sobre os objetivos do projeto.

| Valor | Classificação | Critério de avaliação                                                                        |
| :---: | ------------- | -------------------------------------------------------------------------------------------- |
|   1   | Muito baixo   | Consequências mínimas, absorvidas pelas atividades rotineiras.                               |
|   2   | Baixo         | Consequências limitadas, com pequenos ajustes ou retrabalhos.                                |
|   3   | Moderado      | Consequências relevantes, exigindo replanejamento parcial ou esforço adicional.              |
|   4   | Alto          | Comprometimento significativo de um ou mais objetivos do projeto.                            |
|   5   | Muito alto    | Comprometimento crítico da entrega, da viabilidade, da segurança ou da aceitação da solução. |

A avaliação considera as seguintes dimensões de impacto:

- Cronograma.
- Custos.
- Escopo.
- Qualidade.
- Segurança e privacidade.
- Desempenho.
- Confiabilidade.
- Reputação institucional.
- Aceitação pelos usuários.

Quando um risco apresenta consequências sobre múltiplas dimensões, adota-se o maior impacto plausível e justificável diante das informações disponíveis, evitando que consequências críticas sejam diluídas por uma média entre dimensões.

### 2.3. Cálculo da pontuação e classificação de prioridade

A pontuação individual dos riscos é obtida por meio da multiplicação entre os valores atribuídos à probabilidade e ao impacto.

$$
\text{Pontuação} = \text{Probabilidade} \times \text{Impacto}
$$

$$
S = P \times I
$$

A classificação de prioridade segue os intervalos estabelecidos para o exercício.

| Pontuação | Prioridade | Representação visual |
| :-------: | ---------- | :------------------: |
|   1 a 4   | Baixa      |          🟢          |
|   5 a 9   | Moderada   |          🟡          |
|  10 a 16  | Alta       |          🟠          |
|  17 a 25  | Crítica    |          🔴          |

Para a ordenação dos riscos, foram utilizados os seguintes critérios, em sequência:

1. Maior pontuação.
2. Maior impacto, em caso de empate na pontuação.
3. Ordem crescente do identificador, em caso de permanência do empate.

### 2.4. Premissas e limitações da análise

A avaliação apresenta caráter qualitativo e está fundamentada nas informações disponibilizadas sobre o projeto Ágora.

Foram consideradas as seguintes premissas e limitações:

- Não foram disponibilizados dados históricos de projetos semelhantes.
- Não foram apresentados resultados quantitativos de testes de desempenho, precisão ou confiabilidade dos modelos.
- Não existem informações detalhadas sobre a capacidade computacional da infraestrutura disponível.
- Não foram fornecidos valores específicos do orçamento ou estimativas detalhadas de custos.
- Não foram disponibilizadas métricas de produtividade, disponibilidade individual ou capacidade de trabalho da equipe.
- Não foram apresentados resultados de testes de segurança ou avaliações de aceitação pelos usuários.
- Os problemas atualmente existentes foram considerados fatores condicionantes dos riscos futuros.
- A ausência de informações sobre determinado controle ou mecanismo não foi interpretada automaticamente como evidência de sua inexistência.

As notas atribuídas representam julgamentos técnicos fundamentados no cenário apresentado. A multiplicação de escalas ordinais constitui um instrumento de priorização qualitativa e não representa uma estimativa estatística precisa, uma probabilidade percentual ou uma mensuração monetária da exposição.

Consequentemente, um risco com pontuação 20 não deve ser interpretado como possuindo necessariamente o dobro da exposição de um risco com pontuação 10.

---

## 3. Análise consolidada dos riscos

A tabela a seguir apresenta os 15 riscos identificados na Etapa 1, ordenados conforme os critérios de priorização definidos.

| ID  | Risco identificado                                                       | Probabilidade (1–5) | Impacto (1–5) | Pontuação (P × I) | Prioridade  |
| --- | ------------------------------------------------------------------------ | :-----------------: | :-----------: | :---------------: | ----------- |
| R02 | Geração de respostas incorretas ou sem fundamentação documental          |          4          |       5       |      **20**       | 🔴 Crítica  |
| R04 | Utilização de informações institucionais desatualizadas ou incompletas   |          4          |       5       |      **20**       | 🔴 Crítica  |
| R01 | Desempenho insuficiente dos modelos de linguagem em infraestrutura local |          4          |       4       |      **16**       | 🟠 Alta     |
| R03 | Recuperação inadequada de evidências documentais                         |          4          |       4       |      **16**       | 🟠 Alta     |
| R08 | Atraso na entrega da primeira versão funcional                           |          4          |       4       |      **16**       | 🟠 Alta     |
| R09 | Expansão não controlada do escopo do projeto                             |          4          |       4       |      **16**       | 🟠 Alta     |
| R05 | Falha na identificação de evidências insuficientes                       |          3          |       5       |      **15**       | 🟠 Alta     |
| R07 | Perda de rastreabilidade das respostas geradas                           |          3          |       4       |      **12**       | 🟠 Alta     |
| R11 | Insuficiência orçamentária para atender às necessidades computacionais   |          3          |       4       |      **12**       | 🟠 Alta     |
| R15 | Baixa adesão dos coordenadores de projetos ao assistente virtual         |          3          |       4       |      **12**       | 🟠 Alta     |
| R10 | Redução da produtividade em decorrência da sobrecarga de trabalho        |          4          |       3       |      **12**       | 🟠 Alta     |
| R12 | Exposição indevida de informações institucionais                         |          2          |       5       |      **10**       | 🟠 Alta     |
| R06 | Incompatibilidade na integração com o portal institucional               |          3          |       3       |       **9**       | 🟡 Moderada |
| R14 | Atraso na validação institucional dos conteúdos e das respostas          |          3          |       3       |       **9**       | 🟡 Moderada |
| R13 | Manipulação do comportamento do assistente por instruções maliciosas     |          2          |       4       |       **8**       | 🟡 Moderada |

---

## 4. Análise detalhada dos riscos

As subseções seguintes apresentam a fundamentação individual das avaliações. Os fatores condicionantes distinguem as condições explicitamente informadas no cenário das hipóteses técnicas e gerenciais consideradas durante a análise.

### 4.1. R01 — Desempenho insuficiente dos modelos de linguagem em infraestrutura local

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Obrigatoriedade de execução dos modelos em infraestrutura local.
- Dificuldades de desempenho já relatadas.
- Orçamento limitado.
- Impossibilidade de utilização de APIs externas de Inteligência Artificial.

**Hipóteses e fatores de variação da probabilidade**

- Modelos com elevada demanda computacional poderão aumentar a probabilidade de desempenho insuficiente.
- Solicitações simultâneas e contextos documentais extensos poderão ampliar o consumo de recursos.
- Uma eventual compatibilidade entre as exigências dos modelos e a capacidade computacional disponível poderá reduzir essa probabilidade.

#### Justificativa da probabilidade — 4 (Alta)

As dificuldades de desempenho já observadas constituem evidências diretamente relacionadas ao risco. A obrigatoriedade de processamento local e as restrições financeiras limitam a flexibilidade tecnológica do projeto.

A probabilidade não foi classificada como muito alta porque não existem medições que demonstrem a persistência dessas dificuldades até a entrega da primeira versão funcional.

#### Possíveis impactos

A materialização do risco poderá provocar tempos de resposta excessivos, dificuldades no processamento de solicitações simultâneas e indisponibilidade temporária de funcionalidades. Também poderá demandar esforço adicional de desenvolvimento e recursos computacionais superiores aos inicialmente previstos.

**Dimensões afetadas:** desempenho, custos, cronograma, qualidade e aceitação pelos usuários.

#### Justificativa do impacto — 4 (Alto)

O desempenho inadequado poderá comprometer significativamente a utilização do assistente virtual e sua aceitação inicial. Entretanto, as informações disponíveis não permitem concluir que as limitações computacionais necessariamente inviabilizariam toda a solução.

**Pontuação:** 4 × 4 = **16 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.2. R02 — Geração de respostas incorretas ou sem fundamentação documental

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Utilização de modelos de linguagem generativos.
- Documentação institucional parcialmente desatualizada ou incompleta.
- Funcionalidades de IA ainda em desenvolvimento ou planejamento.
- Confiabilidade das respostas estabelecida como requisito crítico.

**Hipóteses e fatores de variação da probabilidade**

- Perguntas ambíguas ou com múltiplas interpretações poderão favorecer respostas incorretas.
- Evidências recuperadas com baixa relevância poderão aumentar a geração de afirmações sem sustentação documental.
- A efetividade da arquitetura RAG e a capacidade do modelo de se restringir às evidências disponíveis poderão reduzir essa probabilidade.

#### Justificativa da probabilidade — 4 (Alta)

A combinação entre a natureza generativa dos modelos, as limitações documentais existentes e o estágio de desenvolvimento das funcionalidades de IA estabelece condições significativas para a ocorrência de respostas incorretas.

A arquitetura RAG planejada constitui um fator potencialmente favorável à fundamentação das respostas. Entretanto, sua eficácia ainda não foi demonstrada por resultados de avaliação disponibilizados no cenário.

#### Possíveis impactos

O assistente poderá fornecer orientações administrativas incorretas, induzir coordenadores a interpretações equivocadas das regras institucionais e comprometer a confiança dos usuários nas informações apresentadas.

Essas consequências poderão prejudicar a credibilidade da Fundação Alfa e resultar na rejeição da solução durante sua aceitação inicial.

**Dimensões afetadas:** qualidade, confiabilidade, reputação institucional, aceitação pelos usuários e cronograma.

#### Justificativa do impacto — 5 (Muito alto)

A geração de respostas confiáveis e documentalmente fundamentadas constitui um objetivo central do projeto. A ocorrência de erros relevantes poderá comprometer diretamente a finalidade do assistente e impedir sua aceitação, mesmo que os demais requisitos técnicos sejam atendidos.

**Pontuação:** 4 × 5 = **20 pontos**  
**Prioridade:** 🔴 Crítica

---

### 4.3. R03 — Recuperação inadequada de evidências documentais

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Dependência de uma arquitetura RAG.
- Utilização de mecanismos de recuperação semântica.
- Documentação parcialmente incompleta ou desatualizada.
- Componentes de IA ainda em desenvolvimento ou planejamento.

**Hipóteses e fatores de variação da probabilidade**

- Documentos com terminologia semelhante e regras distintas poderão dificultar a seleção de evidências relevantes.
- A segmentação dos documentos poderá separar informações necessárias à interpretação de determinadas regras.
- A correspondência entre a linguagem utilizada pelos coordenadores e a terminologia institucional poderá favorecer a recuperação adequada.

#### Justificativa da probabilidade — 4 (Alta)

A recuperação documental constitui uma dependência central da arquitetura proposta. O estágio de desenvolvimento dos componentes de IA e as limitações já conhecidas da documentação favorecem dificuldades na seleção das evidências necessárias.

A avaliação é uma inferência técnica baseada nessas condições. Não foram apresentados resultados que comprovem falhas efetivas do mecanismo de recuperação.

#### Possíveis impactos

O assistente poderá utilizar documentos inadequados, omitir informações relevantes ou apresentar respostas parcialmente contextualizadas. O problema também poderá aumentar a frequência de dúvidas encaminhadas para atendimento adicional.

**Dimensões afetadas:** qualidade, confiabilidade, desempenho, cronograma e aceitação pelos usuários.

#### Justificativa do impacto — 4 (Alto)

A recuperação inadequada compromete significativamente a capacidade de fundamentação documental da solução. Entretanto, uma recuperação malsucedida poderá resultar apenas na ausência de resposta, dependendo do funcionamento dos mecanismos de identificação de evidências insuficientes.

**Pontuação:** 4 × 4 = **16 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.4. R04 — Utilização de informações institucionais desatualizadas ou incompletas

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Existência de documentação institucional desatualizada ou incompleta.
- Dependência dos documentos para fundamentação das respostas.
- Necessidade de uma base de conhecimento versionada e auditável.

**Hipóteses e fatores de variação da probabilidade**

- Documentos obsoletos incorporados à base de conhecimento poderão ser recuperados como referências válidas.
- A coexistência de versões divergentes poderá dificultar a identificação da regra aplicável.
- A disponibilidade de versões vigentes e claramente identificadas poderá reduzir a utilização de informações inadequadas.

#### Justificativa da probabilidade — 4 (Alta)

A deficiência documental constitui uma condição existente e diretamente relacionada ao evento de risco. A dependência da arquitetura RAG em relação às fontes institucionais aumenta a possibilidade de que essa deficiência alcance as respostas fornecidas.

A utilização efetiva de documentos inadequados permanece incerta, pois não foi informado quais documentos integrarão a primeira versão da base de conhecimento.

#### Possíveis impactos

O assistente poderá apresentar procedimentos administrativos obsoletos, omitir condições relevantes ou fornecer orientações incompatíveis com as regras vigentes.

Uma característica particularmente relevante desse risco é a possibilidade de uma resposta reproduzir fielmente sua fonte documental e, ainda assim, apresentar informações institucionalmente incorretas.

**Dimensões afetadas:** qualidade, confiabilidade, reputação institucional, aceitação pelos usuários e cronograma.

#### Justificativa do impacto — 5 (Muito alto)

A utilização de fontes inadequadas poderá comprometer a validade das respostas e a credibilidade da solução. A deficiência poderá persistir mesmo diante do funcionamento tecnicamente correto dos componentes de recuperação e geração.

Por atingir diretamente a finalidade institucional do assistente, o risco apresenta potencial de comprometimento crítico da aceitação.

**Pontuação:** 4 × 5 = **20 pontos**  
**Prioridade:** 🔴 Crítica

---

### 4.5. R05 — Falha na identificação de evidências insuficientes

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Existência de lacunas na documentação institucional.
- Previsão de encaminhamento de dúvidas sem evidências suficientes.
- Funcionalidades de IA ainda em desenvolvimento ou planejamento.
- Necessidade de respostas confiáveis e fundamentadas.

**Hipóteses e fatores de variação da probabilidade**

- Evidências parcialmente relacionadas à pergunta poderão ser interpretadas como suficientes.
- Perguntas que dependam da combinação de múltiplos documentos poderão dificultar a avaliação da suficiência das informações.
- Uma eventual capacidade consistente de distinguir evidências completas de referências parciais poderá reduzir a probabilidade de ocorrência.

#### Justificativa da probabilidade — 3 (Moderada)

As limitações documentais tornam plausível a ocorrência de perguntas sem fundamentação suficiente. Entretanto, a existência dessas lacunas não implica necessariamente que o mecanismo de encaminhamento falhará.

Como sua efetividade ainda não foi demonstrada, a ocorrência é considerada plausível, sem evidências suficientes para classificá-la como provável.

#### Possíveis impactos

O assistente poderá responder a perguntas para as quais não disponha de informações adequadas, apresentando orientações aparentemente conclusivas e impedindo que determinadas dúvidas sejam encaminhadas para esclarecimento adicional.

**Dimensões afetadas:** confiabilidade, qualidade, reputação institucional e aceitação pelos usuários.

#### Justificativa do impacto — 5 (Muito alto)

A identificação de situações em que não é possível responder com segurança constitui um requisito essencial da solução. Sua falha poderá permitir a apresentação de orientações administrativas sem sustentação suficiente e comprometer criticamente a confiança dos usuários.

**Pontuação:** 3 × 5 = **15 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.6. R06 — Incompatibilidade na integração com o portal institucional

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Necessidade de integração com o portal institucional.
- Infraestrutura inicial da API já implementada.
- Alterações recentes nos requisitos funcionais.
- Prazo estimado de desenvolvimento de 12 semanas.

**Hipóteses e fatores de variação da probabilidade**

- Divergências entre os formatos de dados ou interfaces dos sistemas poderão dificultar a integração.
- Alterações funcionais que afetem a comunicação entre os componentes poderão aumentar a necessidade de adaptações.
- A compatibilidade entre as interfaces disponíveis e a API desenvolvida poderá reduzir a probabilidade de incompatibilidades.

#### Justificativa da probabilidade — 3 (Moderada)

A integração entre sistemas estabelece dependências técnicas que tornam plausível a ocorrência de incompatibilidades. As mudanças recentes nos requisitos acrescentam incerteza sobre as funcionalidades integradas.

A existência de uma infraestrutura inicial da API representa uma condição favorável, embora não comprove a compatibilidade completa com o portal.

#### Possíveis impactos

Poderão ocorrer retrabalhos na API, indisponibilidade parcial de funcionalidades integradas, esforço adicional de testes e alterações no planejamento das entregas.

**Dimensões afetadas:** cronograma, custos, escopo e qualidade.

#### Justificativa do impacto — 3 (Moderado)

O cenário permite justificar a possibilidade de esforço adicional e replanejamento parcial. Entretanto, não existem evidências de incompatibilidades estruturais que sustentem a previsão de comprometimento crítico da arquitetura ou da entrega.

**Pontuação:** 3 × 3 = **9 pontos**  
**Prioridade:** 🟡 Moderada

---

### 4.7. R07 — Perda de rastreabilidade das respostas geradas

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Necessidade de uma base de conhecimento versionada e auditável.
- Exigência de rastreabilidade das respostas.
- Utilização de recuperação semântica e geração de linguagem natural.
- Componentes de IA ainda em desenvolvimento ou planejamento.

**Hipóteses e fatores de variação da probabilidade**

- Respostas elaboradas a partir de múltiplos documentos poderão dificultar a associação entre afirmações e evidências.
- Alterações nas versões documentais poderão comprometer a reprodução posterior das referências utilizadas.
- A consistência entre os registros de recuperação, geração e versionamento poderá reduzir a ocorrência de inconsistências.

#### Justificativa da probabilidade — 3 (Moderada)

A rastreabilidade depende da integração adequada entre diferentes componentes da arquitetura. Essa dependência torna plausível a ocorrência de falhas durante o desenvolvimento e a aceitação inicial.

O requisito está explicitamente contemplado no planejamento, e não existem evidências de falhas já materializadas que justifiquem uma classificação superior.

#### Possíveis impactos

A organização poderá enfrentar dificuldades para verificar as fontes utilizadas, investigar respostas incorretas, reproduzir resultados anteriores e demonstrar a fundamentação documental das orientações fornecidas.

**Dimensões afetadas:** qualidade, confiabilidade, reputação institucional e aceitação pelos usuários.

#### Justificativa do impacto — 4 (Alto)

A perda de rastreabilidade comprometeria significativamente um requisito explícito da solução e dificultaria sua auditoria. Embora o assistente pudesse continuar fornecendo respostas corretas em determinados casos, a capacidade de comprovar sua origem seria prejudicada.

**Pontuação:** 3 × 4 = **12 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.8. R08 — Atraso na entrega da primeira versão funcional

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Prazo estimado de 12 semanas.
- Funcionalidades de IA ainda em desenvolvimento ou planejamento.
- Alterações recentes nos requisitos funcionais.
- Aumento da carga de trabalho da equipe.
- Dificuldades já relatadas no cumprimento dos prazos inicialmente estabelecidos.
- Problemas de desempenho dos modelos locais.

**Hipóteses e fatores de variação da probabilidade**

- Retrabalhos técnicos ou funcionais poderão ampliar a duração das atividades.
- Dependências entre desenvolvimento, integração, testes e validação poderão propagar atrasos.
- O avanço das funcionalidades dentro das estimativas remanescentes poderá reduzir a probabilidade de atraso na entrega final.

#### Justificativa da probabilidade — 4 (Alta)

Diversas condições presentes no projeto favorecem o descumprimento do prazo estimado. Os relatos da equipe constituem evidências diretas de dificuldades de execução, enquanto as funcionalidades de IA ainda apresentam incertezas técnicas.

A ausência de informações sobre o progresso percentual e o cronograma detalhado impede concluir que o atraso seja altamente provável ou inevitável.

#### Possíveis impactos

A entrega posterior ao prazo previsto poderá exigir replanejamento, prolongar a utilização dos recursos humanos, elevar os custos e adiar a disponibilização dos benefícios esperados pela Fundação Alfa.

Também poderá comprometer as expectativas dos stakeholders em relação ao projeto.

**Dimensões afetadas:** cronograma, custos, escopo, qualidade e reputação institucional.

#### Justificativa do impacto — 4 (Alto)

O atraso comprometeria significativamente um objetivo temporal explícito do projeto. Contudo, não foram informadas restrições contratuais, penalidades ou datas institucionais cuja perda necessariamente inviabilizaria a solução.

**Pontuação:** 4 × 4 = **16 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.9. R09 — Expansão não controlada do escopo do projeto

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Solicitações recentes de alterações nos requisitos funcionais.
- Prazo estimado de 12 semanas.
- Orçamento limitado.
- Equipe composta por cinco profissionais.
- Sobrecarga de trabalho já relatada.

**Hipóteses e fatores de variação da probabilidade**

- Novas solicitações durante o desenvolvimento poderão ampliar o volume de funcionalidades esperado.
- Mudanças que afetem componentes já implementados poderão aumentar o retrabalho.
- A estabilização das expectativas dos stakeholders ou a substituição de requisitos existentes, sem acréscimo de trabalho, poderá reduzir a probabilidade de expansão.

#### Justificativa da probabilidade — 4 (Alta)

As alterações recentes demonstram que os requisitos apresentam algum grau de instabilidade. A ocorrência de novas demandas ou de ampliações decorrentes das alterações existentes é considerada provável diante das condições atuais.

Essa avaliação não pressupõe que todas as mudanças solicitadas já tenham sido incorporadas descontroladamente ao projeto.

#### Possíveis impactos

O crescimento do escopo poderá aumentar o esforço necessário para desenvolvimento e testes, comprometer os prazos, ampliar os custos e reduzir a capacidade disponível para atender aos requisitos inicialmente definidos.

**Dimensões afetadas:** escopo, cronograma, custos e qualidade.

#### Justificativa do impacto — 4 (Alto)

As limitações de prazo, orçamento e capacidade da equipe tornam o projeto particularmente sensível à ampliação do trabalho previsto. A expansão poderá comprometer significativamente a entrega das funcionalidades essenciais da primeira versão.

**Pontuação:** 4 × 4 = **16 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.10. R10 — Redução da produtividade em decorrência da sobrecarga de trabalho

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Aumento da carga de trabalho relatado pela equipe.
- Dificuldades no cumprimento dos prazos.
- Equipe composta por quatro desenvolvedores e um analista de testes.
- Alterações recentes nos requisitos funcionais.

**Hipóteses e fatores de variação da probabilidade**

- A continuidade da sobrecarga poderá aumentar o desgaste e a frequência de erros.
- A concentração de atividades de validação em um único analista de testes poderá gerar períodos de elevada demanda.
- Uma eventual redução da pressão de trabalho durante as próximas atividades poderá diminuir a probabilidade de perda de produtividade.

#### Justificativa da probabilidade — 4 (Alta)

A sobrecarga já relatada constitui uma evidência concreta de condições favoráveis à redução futura da produtividade. As mudanças de requisitos e as incertezas técnicas poderão prolongar essas condições.

Não existem métricas que confirmem a magnitude de uma eventual perda de produtividade ou sua persistência durante todo o projeto.

#### Possíveis impactos

A equipe poderá apresentar maior frequência de erros, aumento do retrabalho, redução da capacidade de conclusão das atividades e dificuldades adicionais durante os testes da solução.

**Dimensões afetadas:** cronograma, qualidade, custos e escopo.

#### Justificativa do impacto — 3 (Moderado)

A redução de produtividade poderá exigir esforço adicional e replanejamento parcial das atividades. Não foram apresentadas evidências de indisponibilidade prolongada de profissionais ou de perda generalizada da capacidade operacional que sustentem uma classificação de impacto superior.

**Pontuação:** 4 × 3 = **12 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.11. R11 — Insuficiência orçamentária para atender às necessidades computacionais

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Orçamento limitado.
- Obrigatoriedade de processamento local.
- Dificuldades de desempenho dos modelos de linguagem.
- Preferência por tecnologias gratuitas e de código aberto.

**Hipóteses e fatores de variação da probabilidade**

- A necessidade de maior capacidade de processamento ou memória poderá gerar despesas adicionais.
- Os requisitos computacionais poderão superar os recursos atualmente disponíveis.
- A eventual suficiência da infraestrutura existente para executar os modelos selecionados poderá reduzir a probabilidade de ocorrência.
- A disponibilidade de tecnologias gratuitas poderá limitar determinadas despesas com licenciamento, embora permaneçam os custos de infraestrutura.

#### Justificativa da probabilidade — 3 (Moderada)

As dificuldades de desempenho e as limitações financeiras tornam plausível a necessidade de recursos superiores aos previstos. Entretanto, não foram disponibilizados valores orçamentários, especificações completas da infraestrutura ou estimativas de aquisição de equipamentos.

Essas lacunas impedem concluir que a insuficiência financeira seja provável.

#### Possíveis impactos

A indisponibilidade de recursos financeiros poderá restringir a capacidade de processamento da solução, prolongar o desenvolvimento ou comprometer requisitos de desempenho e funcionalidades dependentes da infraestrutura computacional.

**Dimensões afetadas:** custos, desempenho, cronograma, escopo e qualidade.

#### Justificativa do impacto — 4 (Alto)

A restrição financeira poderá comprometer significativamente os objetivos técnicos, especialmente porque a utilização de serviços externos de IA está excluída da arquitetura. A ausência de informações sobre a capacidade instalada impede afirmar que o projeto se tornaria integralmente inviável.

**Pontuação:** 3 × 4 = **12 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.12. R12 — Exposição indevida de informações institucionais

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Restrições institucionais de segurança e privacidade.
- Recuperação semântica de documentos institucionais.
- Integração com o portal da organização.
- Processamento exclusivamente local.

**Hipóteses e fatores de variação da probabilidade**

- A eventual presença de documentos com diferentes níveis de acesso poderá favorecer a recuperação de informações incompatíveis com as permissões do usuário.
- Divergências entre permissões do portal e critérios de recuperação documental poderão aumentar a exposição.
- O processamento local reduz a dependência de transferência de informações para provedores externos.
- A eventual correspondência entre as permissões institucionais e o acesso às evidências recuperadas poderá diminuir a probabilidade do evento.

#### Justificativa da probabilidade — 2 (Baixa)

O processamento exclusivamente local limita determinados cenários de exposição externa. Não foram relatados incidentes, falhas de autorização ou inconsistências concretas nos mecanismos de acesso.

A classificação baixa representa uma estimativa de confiança limitada, considerando o horizonte restrito à primeira versão funcional. O processamento local, isoladamente, não elimina a possibilidade de exposição indevida entre usuários internos.

#### Possíveis impactos

A exposição de informações restritas poderá comprometer a confidencialidade dos documentos, prejudicar a confiança dos usuários, gerar questionamentos institucionais e impedir a aceitação da solução.

**Dimensões afetadas:** segurança e privacidade, reputação institucional, confiabilidade, aceitação pelos usuários e cronograma.

#### Justificativa do impacto — 5 (Muito alto)

A confidencialidade constitui uma restrição determinante da arquitetura do projeto. Um incidente relevante de exposição indevida poderá comprometer criticamente os requisitos institucionais de segurança e a autorização para utilização do assistente.

**Pontuação:** 2 × 5 = **10 pontos**  
**Prioridade:** 🟠 Alta

---

### 4.13. R13 — Manipulação do comportamento do assistente por instruções maliciosas

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Utilização de modelos de linguagem generativos.
- Processamento de entradas fornecidas pelos usuários.
- Incorporação de conteúdos documentais ao contexto utilizado pelo modelo.
- Exigências institucionais de segurança da informação.

**Hipóteses e fatores de variação da probabilidade**

- A presença de instruções conflitantes em entradas ou documentos poderá interferir no comportamento esperado do assistente.
- A exposição a conteúdos cuja origem não esteja adequadamente estabelecida poderá aumentar a possibilidade de manipulação.
- A eventual predominância de documentos institucionais confiáveis e de interações legítimas poderá reduzir essa probabilidade.

#### Justificativa da probabilidade — 2 (Baixa)

A arquitetura apresenta uma possibilidade tecnicamente plausível de interferência por instruções maliciosas. Entretanto, não foram apresentados indícios de tentativas de manipulação, comprometimento documental ou vulnerabilidades confirmadas.

Considerando o horizonte de desenvolvimento e aceitação inicial, sua ocorrência foi estimada como pouco provável, com incerteza decorrente da ausência de avaliações específicas de segurança.

#### Possíveis impactos

A manipulação poderá produzir respostas incompatíveis com as regras institucionais, comprometer a integridade das orientações fornecidas e prejudicar a confiança dos usuários.

Dependendo das informações acessíveis ao assistente, também poderá favorecer a materialização de outros riscos de segurança.

**Dimensões afetadas:** segurança e privacidade, qualidade, confiabilidade, reputação institucional e aceitação pelos usuários.

#### Justificativa do impacto — 4 (Alto)

A alteração indevida do comportamento do assistente poderá comprometer significativamente sua finalidade e sua credibilidade. O cenário não informa a existência de permissões para execução de operações críticas ou acesso irrestrito a informações confidenciais que fundamentem, por si só, a atribuição de impacto máximo.

**Pontuação:** 2 × 4 = **8 pontos**  
**Prioridade:** 🟡 Moderada

---

### 4.14. R14 — Atraso na validação institucional dos conteúdos e das respostas

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Existência de documentos institucionais desatualizados ou incompletos.
- Necessidade de respostas compatíveis com regras e procedimentos administrativos.
- Confiabilidade estabelecida como requisito crítico.
- Prazo estimado de 12 semanas.

**Hipóteses e fatores de variação da probabilidade**

- Dúvidas sobre a interpretação das regras poderão ampliar o tempo necessário para validação.
- A eventual indisponibilidade de pessoas com conhecimento institucional poderá prolongar o esclarecimento de inconsistências.
- A disponibilidade de referências vigentes e interpretações institucionais consolidadas poderá reduzir a duração das validações.

#### Justificativa da probabilidade — 3 (Moderada)

As deficiências documentais tornam plausível a necessidade de esclarecimentos institucionais adicionais. Entretanto, não existem informações sobre indisponibilidade efetiva de especialistas, atrasos anteriores de homologação ou dificuldades organizacionais já observadas.

A probabilidade decorre principalmente da dependência entre qualidade documental e validação institucional.

#### Possíveis impactos

A validação tardia poderá prolongar a preparação da base de conhecimento, atrasar a homologação das respostas e exigir revisões adicionais em conteúdos e funcionalidades já desenvolvidos.

**Dimensões afetadas:** cronograma, qualidade, confiabilidade e aceitação pelos usuários.

#### Justificativa do impacto — 3 (Moderado)

A ocorrência poderá exigir replanejamento parcial e esforço adicional. Não foram apresentadas informações que permitam afirmar que toda a entrega dependerá de uma única instância de validação ou que eventuais atrasos inviabilizarão a primeira versão.

**Pontuação:** 3 × 3 = **9 pontos**  
**Prioridade:** 🟡 Moderada

---

### 4.15. R15 — Baixa adesão dos coordenadores de projetos ao assistente virtual

#### Fatores condicionantes

**Condições evidenciadas no cenário**

- Público-alvo composto por coordenadores de projetos de pesquisa.
- Necessidade de orientações administrativas confiáveis e contextualizadas.
- Dificuldades de desempenho dos modelos de linguagem.
- Limitações relacionadas à documentação institucional.
- Confiabilidade definida como requisito crítico de aceitação.

**Hipóteses e fatores de variação da probabilidade**

- Respostas incorretas ou inconsistentes poderão reduzir a confiança dos coordenadores.
- Tempos de resposta elevados poderão prejudicar a percepção de utilidade.
- Encaminhamentos frequentes de dúvidas poderão diminuir o benefício percebido.
- Respostas relevantes, fundamentadas e adequadas ao contexto dos usuários poderão favorecer a adesão.

#### Justificativa da probabilidade — 3 (Moderada)

Os desafios técnicos e documentais presentes tornam plausível uma experiência inicial insatisfatória. Entretanto, não foram apresentadas pesquisas com usuários, resultados de testes de usabilidade ou evidências de resistência à utilização da solução.

A avaliação considera uma possibilidade decorrente das condições atuais, sem presumir rejeição previamente existente.

#### Possíveis impactos

A baixa utilização poderá reduzir os benefícios esperados do projeto, comprometer a percepção de valor da solução e prejudicar a aceitação institucional do assistente, mesmo diante da conclusão das funcionalidades previstas.

**Dimensões afetadas:** aceitação pelos usuários, reputação institucional, qualidade e confiabilidade percebida.

#### Justificativa do impacto — 4 (Alto)

A adesão dos coordenadores é fundamental para que o projeto produza os benefícios pretendidos. Uma utilização significativamente inferior à esperada comprometeria o alcance de seus objetivos, embora a baixa adesão inicial não implique necessariamente rejeição definitiva da solução.

**Pontuação:** 3 × 4 = **12 pontos**  
**Prioridade:** 🟠 Alta

---

## 5. Matriz de probabilidade e impacto

A matriz apresenta a distribuição dos riscos conforme os valores de probabilidade e impacto atribuídos durante a análise individual.

O eixo vertical representa a probabilidade em ordem decrescente, enquanto o eixo horizontal representa o impacto em ordem crescente.

Cada célula contém a classificação visual correspondente à sua pontuação e, quando aplicável, os identificadores dos riscos nela posicionados.

### 5.1. Legenda

| Representação | Prioridade | Pontuação |
| :-----------: | ---------- | :-------: |
|      🟢       | Baixa      |   1 a 4   |
|      🟡       | Moderada   |   5 a 9   |
|      🟠       | Alta       |  10 a 16  |
|      🔴       | Crítica    |  17 a 25  |

### 5.2. Matriz 5×5

| Probabilidade ↓ / Impacto → | 1 — Muito baixo | 2 — Baixo |     3 — Moderado     |               4 — Alto                |    5 — Muito alto     |
| :-------------------------- | :-------------: | :-------: | :------------------: | :-----------------------------------: | :-------------------: |
| **5 — Muito alta**          |      🟡 5       |   🟠 10   |        🟠 15         |                 🔴 20                 |         🔴 25         |
| **4 — Alta**                |      🟢 4       |   🟡 8    |   🟠 12<br>**R10**   | 🟠 16<br>**R01, R03**<br>**R08, R09** | 🔴 20<br>**R02, R04** |
| **3 — Moderada**            |      🟢 3       |   🟡 6    | 🟡 9<br>**R06, R14** |      🟠 12<br>**R07, R11, R15**       |   🟠 15<br>**R05**    |
| **2 — Baixa**               |      🟢 2       |   🟢 4    |         🟡 6         |            🟡 8<br>**R13**            |   🟠 10<br>**R12**    |
| **1 — Muito baixa**         |      🟢 1       |   🟢 2    |         🟢 3         |                 🟢 4                  |         🟡 5          |

### 5.3. Interpretação da matriz

A distribuição dos riscos demonstra uma concentração nas regiões de impacto alto e muito alto, especialmente quando combinadas com probabilidades moderadas e altas.

Destacam-se as seguintes características:

- Dois riscos encontram-se na região crítica.
- Quatro riscos apresentam simultaneamente probabilidade alta e impacto alto.
- Quatro riscos possuem impacto muito alto, independentemente de sua probabilidade.
- Nenhum risco foi classificado com impacto baixo ou muito baixo.
- Nenhum risco recebeu probabilidade muito alta, em razão da insuficiência de evidências que sustentem esse grau de ocorrência.
- Nenhum risco foi classificado como de prioridade baixa.

Essa distribuição decorre das características e restrições do projeto, bem como do conjunto de riscos relevantes selecionados na Etapa 1.

---

## 6. Interdependência entre riscos

Os riscos do projeto Ágora apresentam relações de dependência que poderão produzir efeitos em cadeia. A materialização de determinado evento poderá aumentar a probabilidade ou ampliar as consequências de outros eventos registrados.

As relações apresentadas constituem inferências condicionais fundamentadas no contexto do projeto. Não representam causalidades comprovadas ou necessariamente inevitáveis.

### 6.1. Tabela de interdependências

| Risco de origem | Riscos relacionados     | Explicação da interdependência                                                                                                                                                                                                        |
| --------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R01             | R08, R11, R15           | O desempenho insuficiente poderá demandar esforço técnico adicional, ampliar as necessidades computacionais e prejudicar a experiência dos usuários, favorecendo atrasos, restrições financeiras e baixa adesão.                      |
| R02             | R08, R15                | A identificação de respostas incorretas durante os testes ou a aceitação poderá gerar retrabalho, comprometer o cronograma e reduzir a confiança dos coordenadores.                                                                   |
| R03             | R02, R05, R15           | A recuperação de evidências inadequadas poderá favorecer respostas incorretas ou dificultar a identificação de informações insuficientes, prejudicando a percepção de utilidade da solução.                                           |
| R04             | R02, R03, R05, R14, R15 | Documentos desatualizados ou incompletos poderão favorecer a seleção de referências inadequadas, produzir orientações incorretas, dificultar a avaliação das evidências, prolongar validações e comprometer a confiança dos usuários. |
| R05             | R02, R15                | A falha na identificação de evidências insuficientes poderá permitir a geração de respostas sem fundamentação adequada, reduzindo a confiança e a adesão dos usuários.                                                                |
| R06             | R08, R10                | Incompatibilidades com o portal poderão demandar retrabalho e testes adicionais, aumentando a carga de trabalho e a possibilidade de atraso.                                                                                          |
| R07             | R08, R14, R15           | A dificuldade de identificar as fontes utilizadas poderá prolongar a investigação de inconsistências, dificultar a validação institucional e prejudicar a credibilidade das respostas.                                                |
| R08             | R10, R11                | A postergação da entrega poderá prolongar a utilização de recursos financeiros e intensificar a pressão sobre a equipe, especialmente diante da manutenção das expectativas iniciais.                                                 |
| R09             | R06, R08, R10           | A ampliação do escopo poderá alterar requisitos de integração, aumentar a carga de trabalho e comprometer os prazos previstos.                                                                                                        |
| R10             | R02, R06, R07, R08      | A redução da produtividade poderá aumentar a ocorrência de erros de implementação e dificultar a conclusão das atividades de desenvolvimento, integração, rastreabilidade e testes.                                                   |
| R11             | R01, R08                | A insuficiência financeira poderá prolongar limitações computacionais e ampliar o tempo necessário para alcançar o desempenho esperado.                                                                                               |
| R12             | R08, R15                | Um incidente de exposição indevida poderá interromper a aceitação inicial, exigir revisões da solução e comprometer a confiança dos usuários.                                                                                         |
| R13             | R02, R12, R15           | A manipulação do comportamento do modelo poderá favorecer respostas incorretas e, caso existam informações restritas acessíveis ao componente afetado, contribuir para sua exposição indevida.                                        |
| R14             | R04, R08                | A validação tardia poderá prolongar a presença de conteúdos inadequados na base de conhecimento e atrasar a conclusão das atividades de homologação.                                                                                  |
| R15             | R08, R09                | A baixa adesão durante a aceitação inicial poderá gerar novas solicitações de funcionalidades e prolongar a conclusão da entrega, caso essas demandas sejam incorporadas ao escopo da primeira versão.                                |

### 6.2. Principais efeitos em cadeia

#### 6.2.1. Cadeia de qualidade documental e confiabilidade

```mermaid
flowchart TD
    R04["R04 — Informações desatualizadas ou incompletas"]
    R03["R03 — Recuperação inadequada"]
    R05["R05 — Falha na identificação de evidências insuficientes"]
    R02["R02 — Respostas incorretas"]
    R15["R15 — Baixa adesão"]

    R04 --> R03
    R04 --> R05
    R04 --> R02
    R03 --> R05
    R03 --> R02
    R05 --> R02
    R02 --> R15

    classDef critica fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef alta fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class R04,R02 critica
    class R03,R05,R15 alta
```

Essa cadeia evidencia a dependência entre a qualidade dos documentos institucionais e a confiabilidade das respostas.

O R04 apresenta potencial de propagação particularmente relevante, pois a utilização de informações inadequadas poderá comprometer diferentes componentes da arquitetura RAG. O R02, por sua vez, representa uma consequência capaz de atingir diretamente a percepção dos usuários.

#### 6.2.2. Cadeia de escopo, produtividade e cronograma

```mermaid
flowchart TD
    R09["R09 — Expansão do escopo"]
    R06["R06 — Incompatibilidade de integração"]
    R10["R10 — Redução da produtividade"]
    R08["R08 — Atraso na entrega"]

    R09 --> R06
    R09 --> R10
    R09 --> R08
    R06 --> R10
    R06 --> R08
    R10 --> R08
    R08 -.-> R10

    classDef alta fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef moderada fill:#fef9c3,stroke:#ca8a04,color:#713f12

    class R09,R10,R08 alta
    class R06 moderada
```

A expansão do escopo poderá ampliar a carga de trabalho e provocar retrabalhos nas funcionalidades integradas.

A relação entre R08 e R10 evidencia a possibilidade de um ciclo de agravamento. A redução da produtividade poderá contribuir para atrasos, enquanto a pressão decorrente desses atrasos poderá intensificar a sobrecarga e provocar novas perdas de produtividade.

#### 6.2.3. Cadeia de desempenho e restrição financeira

```mermaid
flowchart TD
    R01["R01 — Desempenho insuficiente"]
    R11["R11 — Insuficiência orçamentária"]
    R08["R08 — Atraso na entrega"]
    R15["R15 — Baixa adesão"]

    R01 --> R11
    R11 --> R01
    R01 --> R08
    R11 --> R08
    R01 --> R15

    classDef alta fill:#ffedd5,stroke:#ea580c,color:#7c2d12

    class R01,R11,R08,R15 alta
```

As dificuldades de desempenho poderão ampliar as necessidades financeiras do projeto. Reciprocamente, a insuficiência de recursos poderá prolongar as limitações computacionais existentes.

Essa interdependência é particularmente relevante diante da obrigatoriedade de execução local dos modelos de linguagem.

---

## 7. Priorização dos riscos

### 7.1. Distribuição por classificação de prioridade

Os percentuais foram calculados considerando o universo de 15 riscos identificados.

$$
\text{Percentual} = \frac{\text{Quantidade de riscos da categoria}}{15} \times 100
$$

| Prioridade  | Faixa de pontuação | Quantidade | Percentual  | Identificadores                                  |
| ----------- | :----------------: | :--------: | :---------: | ------------------------------------------------ |
| 🔴 Crítica  |      17 a 25       |     2      |   13,33%    | R02, R04                                         |
| 🟠 Alta     |      10 a 16       |     10     |   66,67%    | R01, R03, R05, R07, R08, R09, R10, R11, R12, R15 |
| 🟡 Moderada |       5 a 9        |     3      |   20,00%    | R06, R13, R14                                    |
| 🟢 Baixa    |       1 a 4        |     0      |    0,00%    | —                                                |
| **Total**   |         —          |   **15**   | **100,00%** | —                                                |

```mermaid
pie showData
    title Distribuição dos riscos por prioridade
    "Crítica" : 2
    "Alta" : 10
    "Moderada" : 3
    "Baixa" : 0
```

A análise demonstra que **80,00% dos riscos identificados possuem prioridade alta ou crítica**, correspondendo a 12 dos 15 eventos avaliados.

Esse resultado representa a concentração de riscos relevantes no registro analisado. Não equivale a uma probabilidade de 80% de insucesso do projeto.

### 7.2. Riscos classificados como críticos

| ID  | Risco identificado                                                     |  P  |  I  | Pontuação |
| --- | ---------------------------------------------------------------------- | :-: | :-: | :-------: |
| R02 | Geração de respostas incorretas ou sem fundamentação documental        |  4  |  5  |  **20**   |
| R04 | Utilização de informações institucionais desatualizadas ou incompletas |  4  |  5  |  **20**   |

Os dois riscos críticos estão diretamente relacionados à confiabilidade das informações fornecidas pelo assistente virtual.

O R02 está associado ao comportamento do componente generativo, enquanto o R04 está relacionado à qualidade e à validade das fontes institucionais utilizadas pela solução.

A ocorrência de qualquer um desses eventos poderá comprometer a finalidade central do projeto, independentemente do funcionamento adequado dos demais componentes técnicos.

### 7.3. Riscos classificados como altos

| ID  | Risco identificado                                                       |  P  |  I  | Pontuação |
| --- | ------------------------------------------------------------------------ | :-: | :-: | :-------: |
| R01 | Desempenho insuficiente dos modelos de linguagem em infraestrutura local |  4  |  4  |  **16**   |
| R03 | Recuperação inadequada de evidências documentais                         |  4  |  4  |  **16**   |
| R08 | Atraso na entrega da primeira versão funcional                           |  4  |  4  |  **16**   |
| R09 | Expansão não controlada do escopo do projeto                             |  4  |  4  |  **16**   |
| R05 | Falha na identificação de evidências insuficientes                       |  3  |  5  |  **15**   |
| R07 | Perda de rastreabilidade das respostas geradas                           |  3  |  4  |  **12**   |
| R11 | Insuficiência orçamentária para atender às necessidades computacionais   |  3  |  4  |  **12**   |
| R15 | Baixa adesão dos coordenadores de projetos ao assistente virtual         |  3  |  4  |  **12**   |
| R10 | Redução da produtividade em decorrência da sobrecarga de trabalho        |  4  |  3  |  **12**   |
| R12 | Exposição indevida de informações institucionais                         |  2  |  5  |  **10**   |

Os riscos de prioridade alta abrangem as principais dimensões técnicas, gerenciais, financeiras e institucionais do projeto. Sua distribuição evidencia que a exposição decorre tanto das características da solução de IA quanto das condições disponíveis para sua execução.

### 7.4. Cinco riscos que merecem maior atenção gerencial

A seleção dos cinco riscos de maior atenção gerencial considera a pontuação individual, a importância para os objetivos estratégicos, o potencial de propagação e as interdependências identificadas.

A seleção preserva as classificações estabelecidas pela matriz. Nos casos de empate, considera-se adicionalmente a relevância sistêmica de cada evento para justificar o destaque gerencial.

| Posição | ID  | Risco identificado                                                       | Pontuação | Prioridade | Justificativa da seleção                                                                                                                                                        |
| :-----: | --- | ------------------------------------------------------------------------ | :-------: | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1º    | R02 | Geração de respostas incorretas ou sem fundamentação documental          |    20     | 🔴 Crítica | Compromete diretamente o principal requisito de aceitação da solução e poderá produzir consequências administrativas e reputacionais relevantes.                                |
|   2º    | R04 | Utilização de informações institucionais desatualizadas ou incompletas   |    20     | 🔴 Crítica | Apresenta elevado potencial de propagação sobre os riscos de recuperação, geração, validação e aceitação. Possui uma fonte de risco já evidenciada no cenário.                  |
|   3º    | R01 | Desempenho insuficiente dos modelos de linguagem em infraestrutura local |    16     | 🟠 Alta    | Está diretamente relacionado à viabilidade técnica da arquitetura, às restrições financeiras e à obrigatoriedade de processamento local.                                        |
|   4º    | R03 | Recuperação inadequada de evidências documentais                         |    16     | 🟠 Alta    | Afeta um componente central da arquitetura RAG e poderá favorecer simultaneamente a geração de respostas incorretas e a identificação inadequada da suficiência das evidências. |
|   5º    | R08 | Atraso na entrega da primeira versão funcional                           |    16     | 🟠 Alta    | Concentra consequências de diferentes riscos técnicos e gerenciais, em um cenário com prazo de 12 semanas, sobrecarga e alterações recentes nos requisitos.                     |

#### Justificativa complementar da seleção

O R09 também apresenta pontuação de 16 pontos e possui relevância gerencial significativa. Entretanto, o R08 recebeu destaque entre os cinco primeiros por representar um possível ponto de convergência das consequências de diversos riscos, incluindo o próprio R09.

A exclusão do R09 desse grupo restrito não altera sua classificação de prioridade alta nem reduz sua relevância para o projeto.

### 7.5. Riscos de impacto muito alto

A análise identificou quatro riscos com impacto máximo na escala utilizada.

| ID  | Risco identificado                                                     | Probabilidade | Impacto | Pontuação | Prioridade |
| --- | ---------------------------------------------------------------------- | :-----------: | :-----: | :-------: | ---------- |
| R02 | Geração de respostas incorretas ou sem fundamentação documental        |       4       |    5    |    20     | 🔴 Crítica |
| R04 | Utilização de informações institucionais desatualizadas ou incompletas |       4       |    5    |    20     | 🔴 Crítica |
| R05 | Falha na identificação de evidências insuficientes                     |       3       |    5    |    15     | 🟠 Alta    |
| R12 | Exposição indevida de informações institucionais                       |       2       |    5    |    10     | 🟠 Alta    |

Os riscos R05 e R12 merecem atenção especial em razão da severidade de suas consequências, mesmo apresentando probabilidades inferiores às atribuídas aos riscos críticos.

#### R05 — Falha na identificação de evidências insuficientes

A ocorrência desse evento poderá comprometer a capacidade do assistente de reconhecer os limites de sua fundamentação documental.

Sua relevância decorre também da relação com o R02, uma vez que a identificação inadequada de evidências poderá permitir a apresentação de respostas incorretas em situações que exigiriam encaminhamento adicional.

#### R12 — Exposição indevida de informações institucionais

Embora apresente probabilidade baixa, suas consequências poderão atingir diretamente uma restrição fundamental do projeto.

A confidencialidade das informações constitui uma das razões para a adoção da infraestrutura exclusivamente local. Uma exposição indevida poderá comprometer a aceitação institucional e a própria viabilidade de utilização da solução.

A menor pontuação relativa desse risco evidencia uma limitação da priorização baseada exclusivamente no produto entre probabilidade e impacto, uma vez que eventos menos prováveis podem apresentar consequências críticas.

---

## 8. Verificação de consistência

A análise foi submetida à conferência de integridade dos registros, coerência das avaliações e correspondência entre as diferentes representações dos riscos.

| Critério de verificação                                              | Resultado                                                      |  Situação   |
| -------------------------------------------------------------------- | -------------------------------------------------------------- | :---------: |
| Preservação dos identificadores originais                            | R01 a R15 preservados                                          | ✅ Conforme |
| Preservação dos nomes dos riscos                                     | 15 denominações originais mantidas                             | ✅ Conforme |
| Quantidade de riscos analisados individualmente                      | 15 de 15                                                       | ✅ Conforme |
| Multiplicações de probabilidade e impacto                            | 15 cálculos conferidos                                         | ✅ Conforme |
| Correspondência entre pontuações e prioridades                       | 15 classificações conferidas                                   | ✅ Conforme |
| Ordenação da tabela consolidada                                      | Pontuação decrescente, maior impacto e identificador crescente | ✅ Conforme |
| Dimensões da matriz                                                  | 5 linhas e 5 colunas de avaliação                              | ✅ Conforme |
| Classificação das células da matriz                                  | 25 de 25 células classificadas                                 | ✅ Conforme |
| Posicionamento dos riscos na matriz                                  | 15 identificadores em suas respectivas coordenadas             | ✅ Conforme |
| Duplicidade de riscos na matriz                                      | Nenhuma ocorrência                                             | ✅ Conforme |
| Correspondência entre análise detalhada, tabela consolidada e matriz | Valores coincidentes                                           | ✅ Conforme |
| Total de riscos por prioridade                                       | 2 + 10 + 3 + 0 = 15                                            | ✅ Conforme |
| Soma dos percentuais                                                 | 100,00%                                                        | ✅ Conforme |
| Coerência entre justificativas e notas                               | Avaliações revisadas conforme o cenário                        | ✅ Conforme |
| Diferenciação entre evidências e inferências                         | Condições existentes e hipóteses apresentadas separadamente    | ✅ Conforme |

---

## 9. Síntese executiva

A análise qualitativa dos 15 riscos do projeto Ágora indica um **nível geral de exposição elevado**, considerando a concentração de 80% dos eventos nas classificações de prioridade alta e crítica, as restrições existentes e as interdependências entre os riscos.

Esse diagnóstico representa uma interpretação gerencial qualitativa do conjunto avaliado, sem constituir uma medida estatística agregada da probabilidade de insucesso.

As principais vulnerabilidades estão concentradas em quatro áreas.

| Área de exposição                                                | Principais riscos associados | Diagnóstico                                                                                                                                                                                            |
| ---------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Confiabilidade da Inteligência Artificial e qualidade documental | R02, R03, R04, R05, R07      | A dependência de documentos institucionais parcialmente inadequados e de componentes de IA ainda em desenvolvimento poderá comprometer a precisão, a fundamentação e a verificabilidade das respostas. |
| Viabilidade técnica e financeira                                 | R01, R06, R11                | A execução exclusivamente local, associada às dificuldades de desempenho e ao orçamento limitado, poderá restringir a capacidade de atendimento dos requisitos técnicos.                               |
| Capacidade de execução e governança do projeto                   | R08, R09, R10, R14           | A combinação entre prazo reduzido, alterações de requisitos, sobrecarga da equipe e dependências de validação institucional poderá comprometer a previsibilidade da entrega.                           |
| Segurança, confiança e aceitação institucional                   | R12, R13, R15                | A proteção das informações, a integridade do comportamento do assistente e a confiança dos coordenadores poderão determinar a aceitação inicial da solução.                                            |

Os riscos **R02 e R04** constituem os principais pontos de exposição identificados, pois atingem diretamente o objetivo estratégico de disponibilizar um assistente virtual capaz de fornecer orientações administrativas confiáveis e fundamentadas em informações institucionais válidas.

Além disso, as relações entre desempenho computacional, limitações financeiras, expansão do escopo e sobrecarga da equipe demonstram a possibilidade de efeitos cumulativos capazes de ampliar as consequências inicialmente atribuídas aos eventos individuais.

Conclui-se que o sucesso do projeto Ágora dependerá da compatibilidade entre a confiabilidade da solução, a qualidade das fontes documentais, a capacidade tecnológica disponível e as condições gerenciais de execução.

A presente análise consolida os subsídios necessários para a **Etapa 3 — Planejamento das Respostas aos Riscos**, preservando a separação entre identificação, análise qualitativa e definição das estratégias de resposta.
