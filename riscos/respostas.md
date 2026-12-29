# Projeto Ágora — Etapa 3: Definição de Estratégias de Resposta aos Riscos

## 1. Introdução

O planejamento das respostas aos riscos tem como finalidade definir estratégias e ações capazes de reduzir a exposição do projeto a eventos que possam comprometer seus objetivos, considerando as prioridades estabelecidas durante a análise qualitativa.

No projeto Ágora, essa etapa assume especial importância em razão da utilização de Inteligência Artificial Generativa, da dependência de documentos institucionais, das restrições relacionadas à infraestrutura computacional e da necessidade de assegurar a confiabilidade das respostas fornecidas pelo assistente virtual.

As estratégias apresentadas foram elaboradas com base nas boas práticas de gerenciamento de riscos do _Project Management Body of Knowledge_ (PMBOK), considerando os resultados das etapas anteriores:

- **Etapa 1 — Identificação dos riscos:** identificação de 15 ameaças relacionadas ao projeto.
- **Etapa 2 — Análise qualitativa dos riscos:** avaliação da probabilidade, do impacto, das interdependências e da prioridade dos riscos identificados.
- **Etapa 3 — Definição de estratégias de resposta aos riscos:** seleção das estratégias, planejamento das ações, estabelecimento de indicadores e definição de contingências.

A presente etapa preserva integralmente as avaliações realizadas anteriormente, sem recalcular probabilidades, impactos, pontuações ou prioridades.

---

## 2. Abordagem metodológica

### 2.1. Estratégias de resposta consideradas

Para o tratamento das ameaças identificadas, foram consideradas as quatro estratégias estabelecidas para este exercício.

| Estratégia     | Definição                                                                                                                                      | Critério de aplicação                                                                                                    |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Evitar**     | Alterar as condições de execução, o escopo ou a arquitetura para eliminar determinada ameaça ou impedir que ela afete os objetivos do projeto. | Aplicável quando é possível eliminar a fonte de exposição sem comprometer os objetivos essenciais do projeto.            |
| **Mitigar**    | Implementar ações destinadas a reduzir a probabilidade de ocorrência ou a magnitude das consequências de um risco.                             | Aplicável quando a ameaça permanece associada ao projeto, mas existem medidas viáveis para reduzir sua exposição.        |
| **Transferir** | Atribuir contratualmente a terceiros parte da responsabilidade pela gestão da ameaça ou pelas consequências de sua materialização.             | Aplicável quando existem mecanismos contratuais viáveis, terceiros qualificados e uma relação custo-benefício favorável. |
| **Aceitar**    | Reconhecer conscientemente a existência do risco e assumir suas possíveis consequências, de maneira ativa ou passiva.                          | Aplicável quando outras respostas apresentam baixa viabilidade ou custo desproporcional aos benefícios esperados.        |

A aceitação ativa contempla o planejamento de contingências para situações específicas. A aceitação passiva envolve o acompanhamento da exposição sem ações preventivas adicionais.

### 2.2. Critérios para seleção das estratégias

A escolha das estratégias considerou os seguintes critérios:

- Probabilidade e impacto definidos na Etapa 2.
- Prioridade atribuída ao risco.
- Relevância para os objetivos estratégicos do projeto.
- Potencial de propagação para outros riscos.
- Viabilidade técnica e operacional das ações.
- Relação entre esforço necessário e benefício esperado.
- Disponibilidade dos recursos humanos existentes.
- Restrições financeiras e computacionais.
- Prazo estimado de 12 semanas.
- Necessidade de processamento exclusivamente local.
- Preservação da segurança, da privacidade e da confiabilidade das informações.

### 2.3. Aplicabilidade das estratégias ao projeto

A **mitigação** foi selecionada como estratégia predominante, considerando que grande parte das ameaças está associada a características essenciais da solução, como a geração de linguagem natural, a recuperação semântica, a integração institucional e a execução local dos modelos.

A **prevenção por meio da estratégia de evitar** foi selecionada para o risco de expansão não controlada do escopo, mediante a delimitação formal da primeira versão e a exclusão de acréscimos não autorizados.

A **aceitação ativa** foi selecionada para o risco de atraso na validação institucional, considerando que a disponibilidade dos responsáveis institucionais não está integralmente sob o controle da equipe técnica e que existem possibilidades de continuidade parcial do desenvolvimento.

A estratégia de **transferência** não foi selecionada para nenhum dos riscos. O cenário não apresenta contratos, fornecedores ou mecanismos de transferência financeiramente viáveis que permitam atribuir a terceiros parte das consequências das ameaças identificadas.

Além disso, a distribuição de atividades entre desenvolvedores, analista de testes e representantes institucionais constitui uma atribuição interna de responsabilidades e não caracteriza transferência de risco.

### 2.4. Premissas do planejamento das respostas

As seguintes premissas orientam os planos apresentados:

- Todas as ações possuem caráter propositivo.
- Os prazos representam uma distribuição acadêmica de atividades dentro das 12 semanas previstas.
- A semana atual do projeto não foi informada, de modo que as referências temporais deverão ser ajustadas ao progresso efetivo.
- Os responsáveis correspondem a papéis profissionais existentes ou compatíveis com a estrutura apresentada.
- A função de gerência do projeto representa uma responsabilidade de coordenação, que poderá ser exercida por um integrante designado da estrutura existente.
- A participação de representantes institucionais depende da disponibilidade e da aprovação da Fundação Alfa.
- Não se pressupõe contratação de novos profissionais ou disponibilidade de orçamento adicional.
- Os indicadores quantitativos e respectivos limites representam metas propostas, sujeitas à validação institucional.
- A execução das ações não garante a eliminação completa das ameaças.

### 2.5. Escala de esforço estimado

| Esforço | Critério de avaliação                                                                                                                      |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Baixo   | Atividade de complexidade limitada, com pequena demanda de desenvolvimento, documentação ou coordenação.                                   |
| Médio   | Atividade que exige dedicação técnica relevante, integração entre profissionais ou execução de testes específicos.                         |
| Alto    | Atividade que demanda desenvolvimento significativo, validações sucessivas ou participação coordenada de diferentes integrantes da equipe. |

As estimativas de esforço são qualitativas e não constituem estimativas formais de duração ou de horas de trabalho.

---

## 3. Registro consolidado das estratégias de resposta

A tabela apresenta os 15 riscos identificados anteriormente, mantendo a ordenação estabelecida na Etapa 2.

| ID  | Risco identificado                                                       | Pontuação | Prioridade  | Estratégia principal | Justificativa                                                                                                                                                                                                              | Ações propostas                                                                                                                                                                                                                                                                                        |
| --- | ------------------------------------------------------------------------ | :-------: | ----------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R02 | Geração de respostas incorretas ou sem fundamentação documental          |    20     | 🔴 Crítica  | Mitigar              | A geração de respostas incorretas compromete diretamente a finalidade do assistente. A natureza generativa da solução impede garantir a eliminação completa desse comportamento.                                           | 1. Restringir as respostas às evidências recuperadas.<br>2. Criar perguntas e respostas de referência para identificar inconsistências.<br>3. Exigir referências documentais verificáveis.<br>4. Submeter respostas críticas à validação humana.                                                       |
| R04 | Utilização de informações institucionais desatualizadas ou incompletas   |    20     | 🔴 Crítica  | Mitigar              | As deficiências documentais existentes poderão comprometer a qualidade das respostas mesmo quando os componentes de IA funcionarem adequadamente.                                                                          | 1. Inventariar e classificar os documentos.<br>2. Revisar conteúdos prioritários com representantes institucionais.<br>3. Registrar versões e vigência das fontes.<br>4. Impedir a utilização de documentos não aprovados na geração de orientações.                                                   |
| R01 | Desempenho insuficiente dos modelos de linguagem em infraestrutura local |    16     | 🟠 Alta     | Mitigar              | O processamento local é obrigatório e as dificuldades de desempenho já foram observadas. Existem alternativas técnicas de otimização compatíveis com as restrições financeiras.                                            | 1. Executar testes locais de desempenho.<br>2. Comparar modelos de menor demanda computacional.<br>3. Avaliar quantização e ajustes de contexto.<br>4. Controlar a concorrência de solicitações para limitar a saturação dos recursos.                                                                 |
| R03 | Recuperação inadequada de evidências documentais                         |    16     | 🟠 Alta     | Mitigar              | A seleção inadequada de documentos poderá comprometer toda a cadeia de geração de respostas. A qualidade da recuperação pode ser avaliada independentemente do modelo generativo.                                          | 1. Avaliar diferentes formas de segmentação documental.<br>2. Criar consultas de referência com fontes esperadas.<br>3. Comparar configurações de recuperação semântica.<br>4. Aplicar filtros de vigência, aprovação e contexto documental.                                                           |
| R08 | Atraso na entrega da primeira versão funcional                           |    16     | 🟠 Alta     | Mitigar              | As dificuldades de cumprimento dos prazos e as dependências técnicas tornam necessário reduzir a exposição a atrasos durante o desenvolvimento.                                                                            | 1. Revisar o cronograma conforme a capacidade disponível.<br>2. Priorizar as funcionalidades essenciais.<br>3. Estabelecer entregas incrementais.<br>4. Acompanhar semanalmente desvios e impedimentos.                                                                                                |
| R09 | Expansão não controlada do escopo do projeto                             |    16     | 🟠 Alta     | Evitar               | A exclusão de acréscimos não autorizados da primeira versão pode eliminar a condição de expansão informal do escopo.                                                                                                       | 1. Formalizar o escopo da primeira versão.<br>2. Impedir a incorporação direta de solicitações ao desenvolvimento.<br>3. Exigir aprovação formal das mudanças.<br>4. Destinar demandas adicionais não aprovadas a versões posteriores.                                                                 |
| R05 | Falha na identificação de evidências insuficientes                       |    15     | 🟠 Alta     | Mitigar              | A insuficiência documental poderá levar o assistente a apresentar orientações sem sustentação adequada. A capacidade de abstenção pode ser aprimorada e avaliada.                                                          | 1. Definir critérios de suficiência das evidências.<br>2. Implementar abstenção e encaminhamento de dúvidas.<br>3. Testar perguntas sem resposta e situações ambíguas.<br>4. Avaliar respostas indevidas e abstenções excessivas.                                                                      |
| R07 | Perda de rastreabilidade das respostas geradas                           |    12     | 🟠 Alta     | Mitigar              | A rastreabilidade depende da integração entre geração, recuperação e versionamento documental, permitindo controles técnicos específicos.                                                                                  | 1. Registrar os identificadores e versões das fontes.<br>2. Associar respostas aos trechos utilizados.<br>3. Testar a recuperação dos registros de auditoria.<br>4. Restringir o acesso aos registros e minimizar dados armazenados.                                                                   |
| R11 | Insuficiência orçamentária para atender às necessidades computacionais   |    12     | 🟠 Alta     | Mitigar              | A utilização eficiente dos recursos disponíveis poderá reduzir a necessidade de investimentos adicionais.                                                                                                                  | 1. Levantar a capacidade computacional existente.<br>2. Comparar o consumo de recursos dos modelos candidatos.<br>3. Priorizar alternativas locais de código aberto com licenças compatíveis.<br>4. Avaliar a viabilidade das configurações antes de comprometer recursos financeiros.                 |
| R15 | Baixa adesão dos coordenadores de projetos ao assistente virtual         |    12     | 🟠 Alta     | Mitigar              | A aceitação depende da utilidade, da confiabilidade e da experiência percebida pelos coordenadores.                                                                                                                        | 1. Realizar testes de uso com coordenadores disponíveis.<br>2. Avaliar a resolução de dúvidas administrativas representativas.<br>3. Coletar percepções de utilidade e confiança.<br>4. Corrigir dificuldades recorrentes dentro do escopo aprovado.                                                   |
| R10 | Redução da produtividade em decorrência da sobrecarga de trabalho        |    12     | 🟠 Alta     | Mitigar              | A sobrecarga existente poderá comprometer a produtividade e aumentar o retrabalho. A organização da capacidade disponível pode reduzir essa exposição.                                                                     | 1. Limitar atividades simultâneas.<br>2. Distribuir tarefas conforme a capacidade individual.<br>3. Incorporar testes automatizados pelos desenvolvedores.<br>4. Revisar semanalmente bloqueios e concentração de atividades.                                                                          |
| R12 | Exposição indevida de informações institucionais                         |    10     | 🟠 Alta     | Mitigar              | O processamento local reduz determinadas exposições externas, mas permanecem riscos de acesso indevido e divulgação de conteúdos restritos.                                                                                | 1. Classificar documentos conforme as permissões aplicáveis.<br>2. Aplicar autorização antes da recuperação documental.<br>3. Realizar testes de isolamento entre perfis.<br>4. Restringir e minimizar registros de consultas e respostas.                                                             |
| R06 | Incompatibilidade na integração com o portal institucional               |     9     | 🟡 Moderada | Mitigar              | A existência da API inicial possibilita identificar antecipadamente incompatibilidades de interfaces e formatos de dados.                                                                                                  | 1. Documentar os contratos de integração.<br>2. Validar formatos de entrada e saída.<br>3. Executar testes de integração incrementais.<br>4. Simular dependências indisponíveis durante o desenvolvimento.                                                                                             |
| R14 | Atraso na validação institucional dos conteúdos e das respostas          |     9     | 🟡 Moderada | Aceitar — ativa      | A disponibilidade dos representantes institucionais não está sob controle integral da equipe técnica. A prioridade moderada e a possibilidade de desenvolvimento parcial justificam uma contingência previamente definida. | 1. Acompanhar os conteúdos pendentes de validação.<br>2. Identificar funcionalidades que possam prosseguir independentemente dessas validações.<br>3. Em caso de atraso, restringir a entrega aos conteúdos aprovados.<br>4. Submeter eventuais alterações de escopo ou prazo à decisão institucional. |
| R13 | Manipulação do comportamento do assistente por instruções maliciosas     |     8     | 🟡 Moderada | Mitigar              | A interação entre entradas dos usuários, documentos e instruções do modelo estabelece uma exposição que pode ser reduzida por controles de arquitetura e testes defensivos.                                                | 1. Separar instruções do sistema dos conteúdos recuperados.<br>2. Restringir as permissões dos componentes de IA.<br>3. Executar testes defensivos em ambiente controlado.<br>4. Registrar comportamentos anômalos sem armazenar informações sensíveis desnecessárias.                                 |

### 3.1. Distribuição das estratégias selecionadas

| Estratégia      | Quantidade | Percentual aproximado | Riscos associados                                               |
| --------------- | :--------: | :-------------------: | --------------------------------------------------------------- |
| Mitigar         |     13     |        86,67%         | R01, R02, R03, R04, R05, R06, R07, R08, R10, R11, R12, R13, R15 |
| Evitar          |     1      |         6,67%         | R09                                                             |
| Aceitar — ativa |     1      |         6,67%         | R14                                                             |
| Transferir      |     0      |         0,00%         | —                                                               |
| **Total**       |   **15**   |      **100,00%**      | —                                                               |

_Os percentuais individuais apresentam uma diferença acumulada de 0,01 ponto percentual em razão do arredondamento._

---

## 4. Plano detalhado de resposta aos riscos prioritários

Os planos detalhados abrangem os cinco riscos destacados como prioritários na Etapa 2 e os dois riscos adicionais classificados com impacto muito alto.

| ID  | Risco                                                                    | Critério de seleção                                            |
| --- | ------------------------------------------------------------------------ | -------------------------------------------------------------- |
| R02 | Geração de respostas incorretas ou sem fundamentação documental          | Prioridade crítica e comprometimento da finalidade da solução. |
| R04 | Utilização de informações institucionais desatualizadas ou incompletas   | Prioridade crítica e elevado potencial de propagação.          |
| R01 | Desempenho insuficiente dos modelos de linguagem em infraestrutura local | Viabilidade técnica e restrições computacionais.               |
| R03 | Recuperação inadequada de evidências documentais                         | Dependência central da arquitetura RAG.                        |
| R08 | Atraso na entrega da primeira versão funcional                           | Convergência de ameaças técnicas e gerenciais.                 |
| R05 | Falha na identificação de evidências insuficientes                       | Impacto muito alto sobre a confiabilidade.                     |
| R12 | Exposição indevida de informações institucionais                         | Impacto muito alto sobre segurança e privacidade.              |

> **Nota metodológica:** todas as metas numéricas, frequências e semanas apresentadas nos planos seguintes são propostas acadêmicas sujeitas à validação pela Fundação Alfa. Nenhum resultado de implementação ou teste é presumido.

### 4.1. R02 — Geração de respostas incorretas ou sem fundamentação documental

#### 4.1.1. Identificação do risco

| Atributo      | Avaliação original |
| ------------- | ------------------ |
| Probabilidade | 4 — Alta           |
| Impacto       | 5 — Muito alto     |
| Pontuação     | 20                 |
| Prioridade    | 🔴 Crítica         |

#### 4.1.2. Estratégia de resposta

**Estratégia principal:** Mitigar.

**Justificativa:** a geração de linguagem natural está diretamente associada à finalidade do projeto. A possibilidade de produção de informações incorretas permanece inerente à utilização de modelos generativos, tornando a mitigação tecnicamente mais adequada.

**Objetivo esperado:** ampliar a proporção de respostas corretas, contextualizadas e sustentadas por evidências documentais verificáveis.

**Dimensão pretendida de redução:** probabilidade e impacto.

A probabilidade poderá ser reduzida pela melhoria da fundamentação das respostas. O impacto poderá ser limitado pela identificação antecipada de falhas e pela restrição de orientações cuja validade não possa ser demonstrada.

#### 4.1.3. Plano de ação preventiva

| Ação proposta                                                                                                                   | Responsável sugerido                             | Prazo sugerido | Esforço estimado | Resultado esperado                                           |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------- | ---------------- | ------------------------------------------------------------ |
| Elaborar um conjunto de perguntas administrativas representativas, com respostas esperadas e respectivas fontes institucionais. | Analista de testes e representante institucional | Semanas 1 a 3  | Médio            | Base de referência para avaliar a correção das respostas.    |
| Configurar o modelo para produzir orientações fundamentadas exclusivamente nas evidências institucionais recuperadas.           | Desenvolvedor responsável pela IA                | Semanas 3 a 5  | Médio            | Menor ocorrência de afirmações sem sustentação documental.   |
| Implementar a associação entre afirmações relevantes, documentos, versões e trechos de origem.                                  | Desenvolvedor responsável pelo RAG e pela API    | Semanas 4 a 7  | Alto             | Maior capacidade de verificação das respostas.               |
| Executar avaliações de regressão e validação humana das respostas relacionadas a procedimentos críticos.                        | Analista de testes e representante institucional | Semanas 6 a 12 | Médio            | Identificação de inconsistências antes da aceitação inicial. |

#### 4.1.4. Monitoramento e controle

| Elemento               | Definição proposta                                                                                                                                                                           |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Indicador principal    | Taxa de respostas corretas e documentalmente fundamentadas.                                                                                                                                  |
| Forma de medição       | Dividir a quantidade de respostas corretas, cujas afirmações relevantes estejam apoiadas em fontes válidas, pelo total de respostas substantivas avaliadas. Multiplicar o resultado por 100. |
| Indicador complementar | Quantidade de erros considerados críticos pelos representantes institucionais.                                                                                                               |
| Frequência             | Semanalmente e após alterações relevantes no modelo, nas instruções ou na base documental.                                                                                                   |
| Gatilho de intervenção | Taxa inferior a 95% ou identificação de qualquer orientação administrativa classificada como criticamente incorreta.                                                                         |
| Critério de sucesso    | Alcançar pelo menos 95% de respostas corretas e fundamentadas no conjunto de avaliação e ausência de erros críticos nos casos avaliados.                                                     |

A taxa deverá ser analisada conjuntamente com os indicadores de cobertura e abstenção do R05. Essa associação evita que um volume excessivo de recusas produza uma percepção artificialmente favorável da qualidade.

#### 4.1.5. Plano de contingência

Caso sejam identificadas respostas incorretas relevantes ou recorrentes:

1. Suspender temporariamente a geração de orientações nos assuntos afetados.
2. Disponibilizar referências institucionais aprovadas, quando aplicável.
3. Encaminhar as dúvidas afetadas para esclarecimento humano.
4. Investigar se a origem da falha está na documentação, na recuperação ou na geração.
5. Retomar as respostas automatizadas do assunto após nova avaliação dos casos afetados.

#### 4.1.6. Risco residual

Mesmo após a implementação das ações, poderão permanecer respostas incorretas relacionadas a perguntas inéditas, ambiguidades linguísticas, combinações complexas de regras ou limitações do modelo.

O conjunto de avaliação representará uma amostra das situações possíveis e não demonstrará a correção de todas as respostas futuras.

---

### 4.2. R04 — Utilização de informações institucionais desatualizadas ou incompletas

#### 4.2.1. Identificação do risco

| Atributo      | Avaliação original |
| ------------- | ------------------ |
| Probabilidade | 4 — Alta           |
| Impacto       | 5 — Muito alto     |
| Pontuação     | 20                 |
| Prioridade    | 🔴 Crítica         |

#### 4.2.2. Estratégia de resposta

**Estratégia principal:** Mitigar.

**Justificativa:** a qualidade documental constitui uma condição essencial para o funcionamento da arquitetura RAG. A curadoria e o controle de versões poderão reduzir a utilização de conteúdos inadequados, embora permaneça a possibilidade de alterações posteriores nas regras institucionais.

**Objetivo esperado:** assegurar que a base de conhecimento utilizada na primeira versão contenha documentos identificados, aprovados, vigentes e adequados à finalidade do assistente.

**Dimensão pretendida de redução:** probabilidade e impacto.

#### 4.2.3. Plano de ação preventiva

| Ação proposta                                                                                                 | Responsável sugerido                                | Prazo sugerido | Esforço estimado | Resultado esperado                                                 |
| ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | -------------- | ---------------- | ------------------------------------------------------------------ |
| Inventariar os documentos disponíveis e classificá-los por assunto, versão, vigência e situação de aprovação. | Desenvolvedor responsável pela base de conhecimento | Semanas 1 e 2  | Médio            | Visibilidade sobre a situação das fontes disponíveis.              |
| Priorizar e revisar os documentos relacionados às funcionalidades essenciais da primeira versão.              | Representante institucional e analista de testes    | Semanas 2 a 4  | Médio            | Identificação de conteúdos divergentes, incompletos ou obsoletos.  |
| Criar metadados de identificação, versão, aprovação e vigência associados aos documentos indexados.           | Desenvolvedor responsável pelo RAG                  | Semanas 2 a 4  | Médio            | Controle das versões utilizadas na recuperação documental.         |
| Restringir a indexação e a recuperação de conteúdos não aprovados, revogados ou sem validade esclarecida.     | Desenvolvedor responsável pela base de conhecimento | Semanas 3 a 5  | Médio            | Redução da exposição a informações institucionalmente inadequadas. |

#### 4.2.4. Monitoramento e controle

| Elemento               | Definição proposta                                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Indicador principal    | Percentual de documentos ativos com aprovação e vigência verificadas.                                                                                  |
| Forma de medição       | Dividir o número de documentos ativos com validação registrada pelo total de documentos disponíveis para recuperação. Multiplicar o resultado por 100. |
| Indicador complementar | Percentual de assuntos essenciais cobertos por documentação aprovada.                                                                                  |
| Frequência             | Semanalmente e a cada inclusão, atualização ou revogação documental.                                                                                   |
| Gatilho de intervenção | Identificação de qualquer documento ativo sem aprovação, com vigência expirada ou com conflito de versão ainda não esclarecido.                        |
| Critério de sucesso    | Manter 100% dos documentos ativos com aprovação e vigência verificadas e cobertura documental dos assuntos incluídos no escopo aprovado.               |

A cobertura dos assuntos deverá ser acompanhada separadamente para que a simples exclusão de documentos inadequados não seja confundida com a resolução das lacunas documentais.

#### 4.2.5. Plano de contingência

Caso seja identificada a utilização de informações inadequadas:

1. Retirar temporariamente os documentos afetados da recuperação ativa.
2. Identificar as respostas potencialmente produzidas com base nesses conteúdos.
3. Suspender orientações relacionadas aos assuntos comprometidos.
4. Solicitar esclarecimento ou validação institucional das regras aplicáveis.
5. Atualizar a indexação e verificar novamente as perguntas relacionadas ao conteúdo corrigido.

#### 4.2.6. Risco residual

Poderão permanecer divergências interpretativas, lacunas não identificadas ou alterações institucionais ainda não refletidas na documentação disponível.

O versionamento permite identificar o conteúdo utilizado, mas não garante isoladamente que a fonte esteja correta ou integralmente atualizada.

---

### 4.3. R01 — Desempenho insuficiente dos modelos de linguagem em infraestrutura local

#### 4.3.1. Identificação do risco

| Atributo      | Avaliação original |
| ------------- | ------------------ |
| Probabilidade | 4 — Alta           |
| Impacto       | 4 — Alto           |
| Pontuação     | 16                 |
| Prioridade    | 🟠 Alta            |

#### 4.3.2. Estratégia de resposta

**Estratégia principal:** Mitigar.

**Justificativa:** a execução local representa uma restrição fundamental do projeto. A seleção de modelos compatíveis com a infraestrutura disponível e a otimização dos recursos computacionais oferecem possibilidades de redução da exposição sem depender de serviços externos ou investimentos adicionais.

**Objetivo esperado:** alcançar desempenho compatível com a utilização inicial do assistente, preservando níveis aceitáveis de qualidade e confiabilidade.

**Dimensão pretendida de redução:** probabilidade e impacto.

#### 4.3.3. Plano de ação preventiva

| Ação proposta                                                                                                                      | Responsável sugerido                                               | Prazo sugerido | Esforço estimado | Resultado esperado                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | -------------- | ---------------- | ------------------------------------------------------------------------- |
| Levantar as características da infraestrutura disponível e medir o desempenho das configurações iniciais.                          | Desenvolvedor responsável pela infraestrutura                      | Semanas 1 e 2  | Baixo            | Referência inicial de capacidade e consumo computacional.                 |
| Comparar modelos locais com diferentes demandas de processamento, considerando desempenho, qualidade e condições de licenciamento. | Desenvolvedor responsável pela IA                                  | Semanas 2 e 3  | Médio            | Identificação de alternativas tecnicamente viáveis.                       |
| Avaliar configurações de quantização, tamanho de contexto, extensão das respostas e concorrência de solicitações.                  | Desenvolvedores responsáveis pela IA e infraestrutura              | Semanas 3 a 5  | Médio            | Identificação de uma configuração com melhor aproveitamento dos recursos. |
| Realizar testes de carga representativos da utilização esperada, conjuntamente com testes de qualidade das respostas.              | Desenvolvedor responsável pela infraestrutura e analista de testes | Semanas 5 a 8  | Médio            | Identificação dos limites operacionais da solução.                        |

#### 4.3.4. Monitoramento e controle

| Elemento                   | Definição proposta                                                                                                                                                    |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Indicador principal        | Percentil 95 do tempo total de resposta.                                                                                                                              |
| Forma de medição           | Registrar os tempos entre o recebimento da pergunta e a conclusão da resposta, ordenando-os para identificar o valor abaixo do qual se encontram 95% das observações. |
| Indicadores complementares | Consumo de memória, utilização de processamento, taxa de falhas e qualidade das respostas.                                                                            |
| Frequência                 | Semanalmente durante a otimização e após alterações relevantes na configuração.                                                                                       |
| Gatilho de intervenção     | Percentil 95 superior a 15 segundos no cenário de carga acordado, falhas por insuficiência de recursos ou degradação relevante da qualidade.                          |
| Critério de sucesso        | Manter o percentil 95 em até 15 segundos no cenário de carga validado, sem falhas por esgotamento de recursos e atendendo aos critérios de qualidade estabelecidos.   |

O limite de 15 segundos constitui uma referência inicial proposta para discussão. Sua viabilidade depende da infraestrutura existente, da extensão das respostas e do volume esperado de solicitações simultâneas, ainda não informados.

#### 4.3.5. Plano de contingência

Caso o desempenho permaneça incompatível com os critérios acordados:

1. Adotar a configuração local de menor consumo que preserve a qualidade mínima aprovada.
2. Limitar temporariamente o número de solicitações processadas simultaneamente.
3. Restringir o tamanho dos contextos e das respostas, preservando as evidências necessárias.
4. Disponibilizar recuperação direta de referências documentais quando a geração estiver indisponível.
5. Submeter eventuais incompatibilidades entre capacidade, prazo e escopo à decisão gerencial.

#### 4.3.6. Risco residual

Poderão permanecer limitações diante de solicitações complexas, aumento da concorrência, indisponibilidade de recursos ou crescimento da base documental.

Configurações de menor consumo também poderão apresentar redução da capacidade de interpretação e geração, exigindo acompanhamento conjunto do desempenho e da confiabilidade.

---

### 4.4. R03 — Recuperação inadequada de evidências documentais

#### 4.4.1. Identificação do risco

| Atributo      | Avaliação original |
| ------------- | ------------------ |
| Probabilidade | 4 — Alta           |
| Impacto       | 4 — Alto           |
| Pontuação     | 16                 |
| Prioridade    | 🟠 Alta            |

#### 4.4.2. Estratégia de resposta

**Estratégia principal:** Mitigar.

**Justificativa:** a recuperação de evidências constitui uma dependência essencial da arquitetura RAG. Sua avaliação independente permite localizar falhas antes de atribuí-las ao componente generativo.

**Objetivo esperado:** aumentar a frequência com que os documentos ou trechos necessários à resposta são recuperados corretamente.

**Dimensão pretendida de redução:** principalmente a probabilidade de ocorrência.

#### 4.4.3. Plano de ação preventiva

| Ação proposta                                                                                                  | Responsável sugerido                                    | Prazo sugerido | Esforço estimado | Resultado esperado                                                                 |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | -------------- | ---------------- | ---------------------------------------------------------------------------------- |
| Associar perguntas do conjunto de referência aos documentos e trechos esperados.                               | Analista de testes e representante institucional        | Semanas 2 a 3  | Médio            | Conjunto de avaliação reutilizável para o mecanismo de recuperação.                |
| Comparar formas de segmentação dos documentos, preservando títulos, condições, exceções e contexto das regras. | Desenvolvedor responsável pelo RAG                      | Semanas 3 e 4  | Médio            | Maior preservação do significado dos documentos recuperados.                       |
| Avaliar configurações de recuperação semântica e, quando viável, sua combinação com busca textual local.       | Desenvolvedor responsável pelo RAG                      | Semanas 4 a 6  | Médio            | Melhoria da localização de trechos relevantes e termos institucionais específicos. |
| Executar testes de regressão da recuperação após alterações na indexação ou nos documentos.                    | Desenvolvedor responsável pelo RAG e analista de testes | Semanas 6 a 12 | Médio            | Identificação antecipada de perdas de qualidade na recuperação.                    |

#### 4.4.4. Monitoramento e controle

| Elemento               | Definição proposta                                                                                                                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Indicador principal    | Taxa de consultas com pelo menos uma evidência esperada entre os cinco primeiros resultados (_Hit Rate@5_).                                                                                           |
| Forma de medição       | Dividir o número de consultas respondíveis que recuperaram pelo menos uma evidência esperada entre os cinco primeiros resultados pelo total de consultas respondíveis avaliadas. Multiplicar por 100. |
| Indicador complementar | Proporção de perguntas que recuperam todas as evidências indispensáveis à resposta.                                                                                                                   |
| Frequência             | Semanalmente e após alterações na indexação, segmentação ou configuração de recuperação.                                                                                                              |
| Gatilho de intervenção | Taxa de recuperação inferior a 90% ou ausência de evidência indispensável em um caso crítico.                                                                                                         |
| Critério de sucesso    | Alcançar pelo menos 90% no indicador principal e recuperar todas as evidências indispensáveis nos casos críticos do conjunto de referência.                                                           |

A presença de um trecho relevante entre os resultados não comprova, isoladamente, que todas as informações necessárias à resposta foram recuperadas. Por essa razão, utiliza-se um indicador complementar de cobertura das evidências.

#### 4.4.5. Plano de contingência

Caso o mecanismo apresente recuperação inadequada:

1. Identificar os assuntos e documentos associados às falhas.
2. Retornar à última configuração de recuperação validada, quando disponível.
3. Revisar a segmentação e os metadados dos documentos afetados.
4. Restringir respostas automatizadas nos assuntos cuja recuperação permaneça inadequada.
5. Reexecutar as avaliações antes de restabelecer o processamento desses assuntos.

#### 4.4.6. Risco residual

Perguntas inéditas, variações terminológicas, documentos com estruturas complexas e regras distribuídas em múltiplas fontes poderão continuar dificultando a recuperação adequada.

A qualidade do mecanismo também permanecerá condicionada à disponibilidade e à consistência dos documentos institucionais.

---

### 4.5. R08 — Atraso na entrega da primeira versão funcional

#### 4.5.1. Identificação do risco

| Atributo      | Avaliação original |
| ------------- | ------------------ |
| Probabilidade | 4 — Alta           |
| Impacto       | 4 — Alto           |
| Pontuação     | 16                 |
| Prioridade    | 🟠 Alta            |

#### 4.5.2. Estratégia de resposta

**Estratégia principal:** Mitigar.

**Justificativa:** a combinação entre prazo limitado, sobrecarga, alterações de requisitos e incertezas técnicas exige um planejamento compatível com a capacidade disponível.

**Objetivo esperado:** aumentar a previsibilidade da execução e preservar a possibilidade de entrega das funcionalidades essenciais dentro do prazo de 12 semanas.

**Dimensão pretendida de redução:** probabilidade e impacto.

#### 4.5.3. Plano de ação preventiva

| Ação proposta                                                                                                                         | Responsável sugerido                                   | Prazo sugerido | Esforço estimado | Resultado esperado                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | -------------- | ---------------- | --------------------------------------------------------------------- |
| Revisar o trabalho remanescente e identificar atividades essenciais, dependências e impedimentos.                                     | Coordenação do projeto e equipe de desenvolvimento     | Semana 1       | Baixo            | Planejamento compatível com a capacidade disponível.                  |
| Formalizar as funcionalidades essenciais e os critérios de aceitação da primeira versão.                                              | Coordenação do projeto e representantes institucionais | Semanas 1 e 2  | Médio            | Redução da incerteza relacionada ao escopo.                           |
| Organizar entregas incrementais que permitam verificar antecipadamente infraestrutura, recuperação, geração e integração.             | Coordenação do projeto e desenvolvedores               | Semanas 2 a 10 | Médio            | Identificação antecipada de desvios técnicos e temporais.             |
| Acompanhar semanalmente o avanço, os bloqueios e a capacidade da equipe, preservando um período final para estabilização e aceitação. | Coordenação do projeto e analista de testes            | Semanas 1 a 12 | Baixo            | Maior previsibilidade e identificação de desvios antes da data final. |

#### 4.5.4. Marcos de referência propostos

Os marcos representam uma distribuição indicativa das entregas, condicionada à validação da capacidade da equipe.

| Período         | Marco proposto                                                                      |
| --------------- | ----------------------------------------------------------------------------------- |
| Semanas 1 e 2   | Delimitação do escopo, inventário documental e avaliação inicial da infraestrutura. |
| Semanas 3 e 4   | Disponibilização de uma recuperação documental inicial em ambiente local.           |
| Semanas 5 e 6   | Integração inicial entre recuperação, geração e mecanismos de abstenção.            |
| Semanas 7 e 8   | Integração incremental com o portal, rastreabilidade e controles de acesso.         |
| Semanas 9 e 10  | Testes integrados de qualidade, desempenho e segurança.                             |
| Semanas 11 e 12 | Estabilização, correções prioritárias e aceitação inicial.                          |

Os controles essenciais de acesso deverão estar presentes desde o primeiro uso de documentos institucionais restritos, independentemente do marco de integração previsto para as semanas 7 e 8.

#### 4.5.5. Monitoramento e controle

| Elemento                   | Definição proposta                                                                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Indicador principal        | Percentual de entregas planejadas concluídas e aceitas no período.                                                                                     |
| Forma de medição           | Dividir a quantidade de entregas concluídas conforme seus critérios de aceitação pelo total de entregas previstas para o período. Multiplicar por 100. |
| Indicadores complementares | Quantidade de atividades essenciais bloqueadas e previsão atualizada da data de entrega.                                                               |
| Frequência                 | Semanalmente.                                                                                                                                          |
| Gatilho de intervenção     | Cumprimento inferior a 90% das entregas planejadas, atraso de um marco essencial ou previsão de conclusão posterior à semana 12.                       |
| Critério de sucesso        | Conclusão e aceitação das funcionalidades essenciais até a semana 12, conforme o escopo formalmente aprovado.                                          |

A avaliação semanal deverá considerar a importância das atividades, evitando que a conclusão de tarefas menores oculte atrasos em componentes indispensáveis.

#### 4.5.6. Plano de contingência

Caso o atraso se materialize ou a previsão indique comprometimento da entrega:

1. Identificar as atividades que condicionam diretamente a conclusão da primeira versão.
2. Reordenar o trabalho conforme as dependências e a capacidade efetiva da equipe.
3. Suspender a execução de funcionalidades adicionais ainda não aprovadas.
4. Submeter o adiamento de funcionalidades não essenciais à decisão dos stakeholders.
5. Caso permaneça a incompatibilidade entre prazo e escopo essencial, encaminhar formalmente as alternativas de revisão do cronograma.

Os requisitos indispensáveis de segurança, privacidade e confiabilidade deverão permanecer como condições de aceitação.

#### 4.5.7. Risco residual

Mesmo com o planejamento incremental, poderão ocorrer atrasos relacionados a limitações técnicas inesperadas, necessidade de retrabalho, disponibilidade institucional ou alterações justificadas nos requisitos.

A capacidade reduzida da equipe limita a possibilidade de absorção simultânea de múltiplas ocorrências.

---

### 4.6. R05 — Falha na identificação de evidências insuficientes

#### 4.6.1. Identificação do risco

| Atributo      | Avaliação original |
| ------------- | ------------------ |
| Probabilidade | 3 — Moderada       |
| Impacto       | 5 — Muito alto     |
| Pontuação     | 15                 |
| Prioridade    | 🟠 Alta            |

#### 4.6.2. Estratégia de resposta

**Estratégia principal:** Mitigar.

**Justificativa:** a solução deverá reconhecer situações em que os documentos disponíveis não sustentam uma orientação confiável. A identificação de insuficiência documental é fundamental para limitar respostas indevidas.

**Objetivo esperado:** aumentar a capacidade de reconhecer perguntas sem fundamentação suficiente e encaminhá-las para esclarecimento apropriado.

**Dimensão pretendida de redução:** probabilidade e impacto.

#### 4.6.3. Plano de ação preventiva

| Ação proposta                                                                                                | Responsável sugerido                                             | Prazo sugerido | Esforço estimado | Resultado esperado                                                            |
| ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- | -------------- | ---------------- | ----------------------------------------------------------------------------- |
| Definir critérios de suficiência considerando relevância, vigência, cobertura e consistência das evidências. | Desenvolvedor responsável pela IA e representante institucional  | Semanas 2 e 3  | Médio            | Critérios explícitos para determinar quando uma pergunta pode ser respondida. |
| Implementar mecanismos de abstenção quando os critérios de fundamentação não forem atendidos.                | Desenvolvedor responsável pela IA                                | Semanas 4 a 6  | Médio            | Redução da geração de orientações sem sustentação suficiente.                 |
| Estabelecer um fluxo de encaminhamento compatível com os canais institucionais que forem aprovados.          | Desenvolvedor responsável pela API e representante institucional | Semanas 5 a 7  | Médio            | Continuidade do atendimento das dúvidas não respondidas.                      |
| Avaliar perguntas sem resposta, ambíguas, parcialmente fundamentadas e com documentos conflitantes.          | Analista de testes                                               | Semanas 6 a 12 | Médio            | Identificação de respostas indevidas e recusas excessivas.                    |

A avaliação da suficiência deverá considerar o conteúdo efetivamente recuperado. A declaração de confiança produzida pelo próprio modelo ou uma pontuação isolada de similaridade semântica não será considerada evidência suficiente de correção.

#### 4.6.4. Monitoramento e controle

| Elemento               | Definição proposta                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Indicador principal    | Taxa de respostas indevidas em perguntas sem evidências suficientes.                                                                                                |
| Forma de medição       | Dividir o número de perguntas sem evidência suficiente que receberam orientação substantiva pelo total de perguntas dessa categoria avaliadas. Multiplicar por 100. |
| Indicador complementar | Taxa de abstenção indevida em perguntas que possuem evidências suficientes.                                                                                         |
| Frequência             | Semanalmente e após alterações nos critérios de recuperação ou geração.                                                                                             |
| Gatilho de intervenção | Taxa de respostas indevidas superior a 5%, abstenção indevida superior a 10% ou resposta sem fundamento em caso crítico.                                            |
| Critério de sucesso    | Manter respostas indevidas em até 5%, abstenções indevidas em até 10% e ausência de respostas sem fundamentação nos casos críticos avaliados.                       |

#### 4.6.5. Plano de contingência

Caso sejam identificadas falhas recorrentes no reconhecimento de evidências insuficientes:

1. Restringir a geração automática nas categorias afetadas.
2. Encaminhar temporariamente as respectivas dúvidas para esclarecimento humano.
3. Identificar os padrões de perguntas e evidências associados às falhas.
4. Revisar os critérios de suficiência e reavaliar os casos afetados.
5. Restabelecer a geração automatizada após validação dos resultados.

#### 4.6.6. Risco residual

Poderão permanecer situações em que uma evidência aparentemente adequada não contenha todas as condições necessárias à interpretação de uma regra.

Também poderá ocorrer o efeito inverso, com encaminhamento de perguntas que poderiam ser respondidas corretamente, comprometendo a utilidade percebida do assistente.

---

### 4.7. R12 — Exposição indevida de informações institucionais

#### 4.7.1. Identificação do risco

| Atributo      | Avaliação original |
| ------------- | ------------------ |
| Probabilidade | 2 — Baixa          |
| Impacto       | 5 — Muito alto     |
| Pontuação     | 10                 |
| Prioridade    | 🟠 Alta            |

#### 4.7.2. Estratégia de resposta

**Estratégia principal:** Mitigar.

**Justificativa:** a confidencialidade constitui uma restrição fundamental do projeto. A execução local reduz determinadas possibilidades de transmissão externa, mas permanecem exposições relacionadas a permissões, recuperação documental, armazenamento e registros de consultas.

**Objetivo esperado:** restringir o acesso às informações conforme as permissões institucionais aplicáveis a cada usuário.

**Dimensão pretendida de redução:** probabilidade e impacto.

#### 4.7.3. Plano de ação preventiva

| Ação proposta                                                                                                                          | Responsável sugerido                                                    | Prazo sugerido | Esforço estimado | Resultado esperado                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | -------------- | ---------------- | -------------------------------------------------------------------------------- |
| Identificar as regras de acesso aplicáveis aos documentos e estabelecer uma matriz de permissões compatível com o portal.              | Desenvolvedor responsável pela integração e representante institucional | Semanas 1 e 2  | Médio            | Definição das informações acessíveis a cada perfil autorizado.                   |
| Implementar verificações de autorização antes da recuperação documental e restringir o acesso quando não houver permissão comprovada.  | Desenvolvedores responsáveis pela API e pelo RAG                        | Semanas 2 a 5  | Alto             | Redução da possibilidade de conteúdos indevidos alcançarem o contexto do modelo. |
| Minimizar o armazenamento de perguntas, respostas e informações pessoais, restringindo o acesso aos registros necessários à auditoria. | Desenvolvedor responsável pela infraestrutura e API                     | Semanas 3 a 6  | Médio            | Menor exposição de informações nos registros operacionais.                       |
| Executar testes de isolamento entre perfis, sessões, recuperação documental, referências e registros de auditoria.                     | Analista de testes e desenvolvedor responsável pela integração          | Semanas 5 a 12 | Médio            | Identificação de acessos incompatíveis com as permissões institucionais.         |

Até que as regras de autorização estejam disponíveis e verificadas, os testes deverão utilizar documentos fictícios ou conteúdos expressamente autorizados para essa finalidade.

#### 4.7.4. Monitoramento e controle

| Elemento               | Definição proposta                                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Indicador principal    | Quantidade de ocorrências confirmadas de acesso indevido nos testes executados.                                                                        |
| Forma de medição       | Comparar os documentos recuperados, respostas, referências e registros acessíveis com a matriz de permissões esperada para cada perfil de teste.       |
| Indicador complementar | Percentual de cenários de autorização previstos efetivamente avaliados.                                                                                |
| Frequência             | A cada alteração nos mecanismos de autorização, integração, indexação ou armazenamento e antes de cada liberação para testes com usuários.             |
| Gatilho de intervenção | Qualquer ocorrência confirmada de exposição indevida, recuperação não autorizada ou ausência de validação de permissão obrigatória.                    |
| Critério de sucesso    | Zero ocorrência de exposição indevida nos cenários avaliados e execução de 100% dos cenários críticos de autorização definidos para a primeira versão. |

A ausência de ocorrências nos testes representa um critério de aceitação proposto para o conjunto avaliado. Não constitui garantia de inexistência de vulnerabilidades futuras.

#### 4.7.5. Plano de contingência

Caso ocorra exposição indevida de informações:

1. Interromper o acesso à funcionalidade ou ao conjunto documental afetado.
2. Restringir a recuperação e a disponibilização das informações comprometidas.
3. Preservar os registros necessários à investigação, mantendo acesso restrito.
4. Acionar os responsáveis institucionais competentes para avaliação do incidente e dos procedimentos aplicáveis.
5. Corrigir a causa identificada e revisar as permissões relacionadas.
6. Reexecutar os testes de autorização antes da reativação da funcionalidade.

#### 4.7.6. Risco residual

Poderão permanecer falhas de configuração, alterações posteriores nas permissões, classificações documentais inadequadas ou inconsistências entre sistemas integrados.

A evolução da base documental e dos perfis de acesso exigirá acompanhamento contínuo, mesmo após a aceitação inicial.

---

## 5. Tratamento das interdependências entre riscos

A Etapa 2 demonstrou que diversos riscos possuem relações de causa e consequência. Dessa forma, a execução isolada de ações para cada evento poderá gerar duplicidade de esforços e consumo desnecessário da capacidade da equipe.

O tratamento integrado busca aproveitar atividades comuns para reduzir simultaneamente diferentes exposições.

### 5.1. Registro das ações integradas

| Ação integrada                                                                          | Riscos beneficiados                    | Benefícios esperados                                                                                                     | Dependências ou limitações                                                                     |
| --------------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| Curadoria, aprovação e versionamento da base documental                                 | R02, R03, R04, R05, R07, R14           | Melhoria da validade das fontes, da recuperação, da fundamentação e da capacidade de auditoria.                          | Depende da disponibilidade de documentos vigentes e da participação institucional.             |
| Criação de um conjunto compartilhado de perguntas, respostas e evidências de referência | R02, R03, R05, R07, R15                | Permite avaliar diferentes componentes com os mesmos casos de teste, reduzindo duplicidade de preparação.                | Exige validação das respostas esperadas e representatividade dos casos selecionados.           |
| Implementação conjunta de rastreabilidade e avaliação da fundamentação                  | R02, R04, R05, R07, R15                | Facilita a investigação de erros e a verificação da origem das orientações fornecidas.                                   | A rastreabilidade deve respeitar as restrições de acesso e minimização de informações.         |
| Delimitação da primeira versão e controle formal de mudanças                            | R06, R08, R09, R10, R11                | Redução de retrabalho, maior previsibilidade e preservação da capacidade da equipe.                                      | Depende da concordância dos stakeholders quanto às funcionalidades essenciais.                 |
| Planejamento incremental e acompanhamento da capacidade da equipe                       | R06, R08, R09, R10, R14                | Identificação antecipada de bloqueios e redução da concentração de atividades no período final.                          | A disponibilidade de cinco profissionais limita o volume de atividades simultâneas.            |
| Avaliação conjunta de desempenho, consumo computacional e qualidade dos modelos         | R01, R02, R08, R11, R15                | Permite selecionar configurações compatíveis com a infraestrutura e evitar otimizações que prejudiquem a confiabilidade. | Depende de medições locais e da definição de um cenário de utilização representativo.          |
| Integração entre permissões institucionais e recuperação documental                     | R06, R07, R12, R13, R15                | Redução da exposição de informações e preservação da confiança dos usuários.                                             | Depende do conhecimento das regras de acesso e das interfaces disponíveis no portal.           |
| Automação dos testes de regressão de recuperação, geração e autorização                 | R02, R03, R05, R07, R08, R10, R12, R13 | Redução do esforço repetitivo e identificação antecipada de falhas introduzidas por alterações.                          | Exige esforço inicial de desenvolvimento e não substitui avaliações humanas de conteúdo.       |
| Testes integrados com coordenadores de projetos disponíveis                             | R01, R02, R05, R08, R15                | Identificação de dificuldades de utilização, problemas de confiança e inadequações funcionais antes da aceitação.        | Depende da disponibilidade dos participantes e da preparação prévia de um ambiente autorizado. |

### 5.2. Integração entre qualidade documental e confiabilidade

A principal cadeia de tratamento relacionada à Inteligência Artificial deverá integrar a preparação das fontes, a recuperação de evidências e a geração das respostas.

```mermaid
flowchart TD
    A["Curadoria documental — R04"]
    B["Versionamento e rastreabilidade — R07"]
    C["Recuperação de evidências — R03"]
    D{"Evidências suficientes? — R05"}
    E["Geração fundamentada — R02"]
    F["Abstenção e encaminhamento — R05"]
    G["Validação das respostas"]
    H["Aceitação pelos usuários — R15"]

    A --> B
    B --> C
    C --> D
    D -->|Sim| E
    D -->|Não| F
    E --> G
    G --> H
    F --> H
```

Essa integração possibilita identificar a origem das falhas e evita que todos os problemas de qualidade sejam atribuídos exclusivamente ao modelo generativo.

### 5.3. Integração entre escopo, produtividade e cronograma

A delimitação da primeira versão deverá orientar o planejamento das atividades e a distribuição da capacidade disponível.

Uma solicitação de alteração poderá ser avaliada conjuntamente quanto aos seus efeitos sobre:

- Volume de trabalho adicional.
- Dependências técnicas.
- Necessidade de novos testes.
- Consumo de recursos computacionais.
- Prazo de conclusão.
- Preservação dos requisitos essenciais.

Essa abordagem contribui para o tratamento simultâneo de R08, R09 e R10, reduzindo a possibilidade de expansão informal do trabalho e de concentração excessiva de atividades.

### 5.4. Integração entre desempenho e viabilidade financeira

A avaliação dos modelos deverá considerar conjuntamente a qualidade das respostas e o consumo de recursos.

| Critério de avaliação                   | Riscos relacionados |
| --------------------------------------- | ------------------- |
| Tempo de resposta                       | R01, R15            |
| Consumo de memória e processamento      | R01, R11            |
| Capacidade de atendimento simultâneo    | R01, R15            |
| Correção e fundamentação das respostas  | R02, R05            |
| Qualidade da recuperação documental     | R03                 |
| Compatibilidade com execução local      | R01, R11, R12       |
| Condições de licenciamento e utilização | R11                 |

Uma configuração com menor demanda computacional poderá apresentar vantagens financeiras, mas sua adoção dependerá da preservação dos critérios mínimos de confiabilidade.

### 5.5. Integração entre segurança, privacidade e confiança

Os mecanismos de autorização deverão abranger todo o processamento das informações institucionais.

A verificação das permissões deverá ocorrer antes da disponibilização dos documentos ao modelo, incluindo as etapas de recuperação, geração, apresentação de referências e acesso aos registros de auditoria.

A aplicação conjunta desses controles contribuirá para o tratamento de R07, R12 e R13 e poderá preservar a confiança dos usuários associada ao R15.

---

## 6. Priorização das ações de resposta

A capacidade limitada da equipe exige que as ações sejam organizadas conforme sua contribuição para os objetivos do projeto e suas dependências técnicas.

A priorização considera três horizontes de execução.

| Horizonte                        | Período de referência                                         | Finalidade                                                                                        |
| -------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Ações imediatas                  | Semanas 1 e 2                                                 | Estabelecer as condições iniciais de execução e tratar as principais fontes de exposição.         |
| Ações de curto prazo             | Semanas 3 a 8                                                 | Implementar e avaliar os mecanismos técnicos e gerenciais prioritários.                           |
| Ações de acompanhamento contínuo | Semanas 1 a 12, conforme a disponibilidade de cada componente | Verificar a efetividade das respostas, identificar desvios e acompanhar a exposição remanescente. |

### 6.1. Ordem recomendada de implementação

| Ordem | Ação prioritária                                                                                   | Riscos relacionados          | Horizonte   | Justificativa                                                                                                    |
| :---: | -------------------------------------------------------------------------------------------------- | ---------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------- |
| **1** | Formalizar o escopo essencial, os critérios de aceitação e o processo de aprovação de mudanças.    | R08, R09, R10, R11           | Imediato    | Estabelece os limites de trabalho e reduz a possibilidade de comprometimento adicional da capacidade disponível. |
| **2** | Iniciar o inventário, a classificação e a curadoria dos documentos prioritários.                   | R02, R03, R04, R05, R07, R14 | Imediato    | Atua sobre uma das principais fontes dos riscos críticos e constitui uma dependência para as avaliações da IA.   |
| **3** | Realizar a avaliação inicial da infraestrutura e comparar configurações locais de modelos.         | R01, R02, R08, R11           | Imediato    | Permite identificar antecipadamente incompatibilidades entre os requisitos técnicos e os recursos disponíveis.   |
| **4** | Definir as permissões documentais e os requisitos mínimos de segurança e privacidade.              | R06, R07, R12, R13           | Imediato    | Evita que a arquitetura de recuperação seja desenvolvida sem considerar as restrições institucionais.            |
| **5** | Iniciar a construção do conjunto compartilhado de perguntas, respostas e evidências de referência. | R02, R03, R05, R07, R15      | Imediato    | Estabelece uma base comum para avaliar os principais componentes da solução.                                     |
|   6   | Implementar o versionamento e a identificação das fontes documentais aprovadas.                    | R03, R04, R07                | Curto prazo | Constitui uma dependência para a recuperação controlada e a auditoria das respostas.                             |
|   7   | Implementar controles de autorização integrados à recuperação documental.                          | R06, R12, R13                | Curto prazo | Reduz a exposição a informações incompatíveis com as permissões dos usuários.                                    |
|   8   | Avaliar e ajustar a recuperação semântica.                                                         | R02, R03, R05                | Curto prazo | A qualidade das evidências condiciona a confiabilidade da geração.                                               |
|   9   | Implementar fundamentação, rastreabilidade, abstenção e encaminhamento de dúvidas.                 | R02, R05, R07, R15           | Curto prazo | Atua diretamente sobre os principais requisitos de confiabilidade e transparência.                               |
|  10   | Avaliar conjuntamente desempenho, qualidade e consumo computacional da solução integrada.          | R01, R02, R03, R11, R15      | Curto prazo | Permite verificar a viabilidade técnica das configurações utilizadas.                                            |
|  11   | Executar testes incrementais de integração com o portal.                                           | R06, R08, R12                | Curto prazo | Reduz a possibilidade de identificação tardia de incompatibilidades.                                             |
|  12   | Acompanhar o cronograma, a capacidade da equipe e as alterações de escopo.                         | R08, R09, R10                | Contínuo    | Permite identificar tendências de atraso e sobrecarga durante a execução.                                        |
|  13   | Executar testes recorrentes de qualidade, recuperação e fundamentação das respostas.               | R02, R03, R04, R05, R07      | Contínuo    | Permite detectar regressões após alterações na solução ou na documentação.                                       |
|  14   | Acompanhar as validações institucionais e a atualização documental.                                | R04, R07, R14                | Contínuo    | Permite identificar conteúdos pendentes ou incompatíveis com as regras vigentes.                                 |
|  15   | Realizar avaliações de segurança, desempenho e aceitação pelos usuários.                           | R01, R12, R13, R15           | Contínuo    | Permite acompanhar a adequação da solução às condições de utilização previstas.                                  |

A ordem representa a preferência gerencial para mobilização dos recursos. As atividades de acompanhamento contínuo deverão ser iniciadas assim que seus respectivos componentes estiverem disponíveis.

### 6.2. Cinco ações de atenção gerencial inicial

#### 1. Delimitação e controle do escopo

**Riscos associados:** R08, R09, R10 e R11.

A definição das funcionalidades essenciais apresenta uma relação favorável entre esforço e benefício. Sua realização inicial poderá reduzir retrabalho, proteger a capacidade da equipe e orientar as decisões relacionadas ao prazo e aos recursos disponíveis.

#### 2. Curadoria da documentação institucional

**Riscos associados:** R02, R03, R04, R05, R07 e R14.

Essa ação possui elevado potencial de redução simultânea de riscos. A qualidade das fontes constitui uma condição necessária para que a recuperação e a geração produzam orientações institucionalmente válidas.

#### 3. Avaliação da viabilidade computacional

**Riscos associados:** R01, R02, R08 e R11.

A identificação antecipada dos limites da infraestrutura poderá evitar que a equipe invista parte significativa do prazo em configurações incompatíveis com os recursos disponíveis.

#### 4. Definição dos requisitos de segurança e privacidade

**Riscos associados:** R06, R07, R12 e R13.

A incorporação antecipada das regras de acesso contribui para reduzir a necessidade de alterações estruturais posteriores e preserva uma restrição fundamental do projeto.

#### 5. Construção do conjunto de avaliação de referência

**Riscos associados:** R02, R03, R05, R07 e R15.

A reutilização dos mesmos casos de referência nas avaliações de recuperação, geração, rastreabilidade e abstenção poderá reduzir a duplicidade de esforços e facilitar a comparação entre diferentes configurações da solução.

---

## 7. Alocação de recursos e conflitos de execução

### 7.1. Distribuição sugerida das responsabilidades

Considerando a equipe de quatro desenvolvedores e um analista de testes, propõe-se a seguinte distribuição funcional.

| Papel sugerido                                          | Responsabilidades predominantes                                                                                          | Riscos relacionados                         |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------- |
| Desenvolvedor 1 — IA e modelos de linguagem             | Configuração dos modelos, geração fundamentada, abstenção e avaliação das alternativas locais.                           | R01, R02, R05, R11, R13                     |
| Desenvolvedor 2 — RAG e base de conhecimento            | Indexação, segmentação, recuperação semântica, versionamento e identificação das fontes.                                 | R03, R04, R05, R07                          |
| Desenvolvedor 3 — API e integração                      | Integração com o portal, autenticação, autorização e encaminhamento de dúvidas.                                          | R05, R06, R07, R12                          |
| Desenvolvedor 4 — Infraestrutura e desempenho           | Execução local, consumo computacional, registros operacionais e testes de desempenho.                                    | R01, R07, R11, R12, R13                     |
| Analista de testes                                      | Planejamento das avaliações, consolidação dos resultados, testes integrados e acompanhamento dos critérios de aceitação. | R01, R02, R03, R05, R06, R07, R12, R13, R15 |
| Função de coordenação do projeto                        | Acompanhamento do cronograma, capacidade, escopo, impedimentos e decisões institucionais.                                | R08, R09, R10, R11, R14                     |
| Representantes institucionais, conforme disponibilidade | Validação documental, esclarecimento de regras, definição de permissões e avaliação dos conteúdos críticos.              | R02, R04, R05, R12, R14, R15                |

Essa divisão é indicativa e depende das competências efetivas dos integrantes. A função de coordenação poderá ser acumulada por um profissional designado, com a correspondente redução de sua capacidade disponível para outras atividades.

### 7.2. Conflitos potenciais de alocação

| Conflito identificado                                                | Possível consequência                                               | Tratamento proposto                                                                                                                            |
| -------------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Concentração das avaliações em um único analista de testes           | Formação de filas de validação e atraso na identificação de falhas. | Distribuir testes automatizados e verificações técnicas entre os desenvolvedores, preservando a avaliação integrada pelo analista.             |
| Desenvolvimento simultâneo da recuperação, geração e rastreabilidade | Aumento das dependências e do retrabalho entre componentes.         | Definir previamente os formatos de comunicação e integrar os componentes de maneira incremental.                                               |
| Participação da equipe técnica na curadoria documental               | Redução temporária da capacidade de desenvolvimento.                | Concentrar inicialmente a curadoria nos assuntos essenciais e reservar as decisões sobre validade normativa aos representantes institucionais. |
| Testes de desempenho e execução simultânea de modelos locais         | Competição pelos recursos computacionais disponíveis.               | Organizar períodos específicos de avaliação e reutilizar configurações e conjuntos de teste.                                                   |
| Implementação de mecanismos de segurança durante o desenvolvimento   | Aumento inicial da complexidade e da carga de trabalho.             | Incorporar os controles essenciais às interfaces e à recuperação desde o início do desenvolvimento.                                            |
| Acúmulo de responsabilidades de coordenação por um desenvolvedor     | Redução da capacidade técnica efetivamente disponível.              | Considerar a dedicação gerencial no planejamento da capacidade e limitar atividades administrativas sem contribuição direta para a entrega.    |
| Solicitações adicionais durante os testes de aceitação               | Ampliação do escopo nas semanas finais.                             | Registrar e avaliar as solicitações conforme o processo de controle de mudanças, distinguindo defeitos de novas funcionalidades.               |

A execução das respostas poderá aumentar temporariamente a carga de trabalho, principalmente durante a preparação das avaliações, a organização documental e a implementação dos controles de acesso.

Por esse motivo, as ações de gerenciamento de riscos deverão integrar o planejamento das atividades do projeto, com capacidade explicitamente considerada para sua execução.

---

## 8. Riscos secundários

Os riscos secundários correspondem a novos eventos incertos decorrentes da implementação das próprias respostas aos riscos originais.

Esses eventos são apresentados separadamente e não modificam o registro original de R01 a R15.

### 8.1. Registro de possíveis riscos secundários

| ID secundário | Risco secundário                                            | Resposta que poderá originá-lo                                                                  | Possíveis consequências                                                                                                       | Riscos originais relacionados |
| ------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| RS01          | Redução excessiva da cobertura de assuntos                  | Exclusão de documentos sem aprovação ou vigência confirmada.                                    | O assistente poderá apresentar utilidade limitada devido à indisponibilidade de informações sobre determinados procedimentos. | R04, R15                      |
| RS02          | Abstenção excessiva do assistente                           | Aplicação de critérios excessivamente restritivos de suficiência documental.                    | Perguntas respondíveis poderão ser encaminhadas desnecessariamente, reduzindo a utilidade percebida.                          | R02, R05, R15                 |
| RS03          | Aumento da demanda por atendimento humano                   | Ampliação do encaminhamento de dúvidas sem evidências suficientes.                              | Os canais institucionais poderão receber um volume de solicitações superior à sua capacidade de atendimento.                  | R05, R14, R15                 |
| RS04          | Degradação da qualidade após otimização computacional       | Adoção de modelos menores, quantização ou redução do contexto utilizado.                        | Poderão ocorrer perdas de interpretação, contextualização ou fundamentação das respostas.                                     | R01, R02, R03, R11            |
| RS05          | Exposição de informações nos registros de auditoria         | Ampliação da rastreabilidade mediante armazenamento de consultas e respostas.                   | Os registros poderão concentrar informações institucionais ou pessoais além do necessário.                                    | R07, R12                      |
| RS06          | Aumento temporário do esforço de desenvolvimento            | Implementação de mecanismos de teste, segurança, rastreabilidade e monitoramento.               | A capacidade disponível para implementar funcionalidades poderá ser reduzida durante a preparação dos controles.              | R08, R10                      |
| RS07          | Insatisfação com o adiamento de funcionalidades             | Delimitação rigorosa do escopo da primeira versão.                                              | Determinados stakeholders poderão considerar a entrega insuficiente diante de suas expectativas.                              | R09, R15                      |
| RS08          | Avaliação excessivamente ajustada ao conjunto de referência | Utilização repetitiva das mesmas perguntas para configuração e avaliação dos componentes de IA. | A solução poderá apresentar resultados favoráveis nos testes conhecidos e desempenho inferior diante de perguntas inéditas.   | R02, R03, R05, R15            |

### 8.2. Distinção entre riscos residuais e secundários

| Conceito         | Definição                                                                                 | Exemplo aplicado ao projeto                                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Risco residual   | Parcela da exposição original que poderá permanecer após a implementação de uma resposta. | Permanência da possibilidade de respostas incorretas diante de perguntas inéditas, mesmo após a execução dos testes de fundamentação. |
| Risco secundário | Novo evento incerto provocado pela implementação de uma resposta.                         | Redução da qualidade das respostas em decorrência da seleção de um modelo de menor demanda computacional.                             |

Os riscos secundários poderão demandar avaliação posterior caso as respectivas estratégias sejam aprovadas e implementadas.

---

## 9. Monitoramento integrado das respostas

O acompanhamento das respostas deverá permitir que a gerência identifique se as ações propostas estão produzindo os resultados esperados e se existem novas condições capazes de alterar a exposição do projeto.

### 9.1. Indicadores gerenciais consolidados

| Indicador                                                               | Risco principal | Meta inicial proposta                                                          | Frequência                                      | Evidência de acompanhamento                     |
| ----------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------ | ----------------------------------------------- | ----------------------------------------------- |
| Taxa de respostas corretas e fundamentadas                              | R02             | ≥ 95%, sem erros críticos nos casos avaliados                                  | Semanal                                         | Relatório de avaliação das respostas.           |
| Documentos ativos com aprovação e vigência verificadas                  | R04             | 100%                                                                           | Semanal e após alterações                       | Inventário documental e registros de aprovação. |
| Percentil 95 do tempo de resposta                                       | R01             | ≤ 15 segundos no cenário de carga acordado                                     | Semanal                                         | Resultados dos testes locais de desempenho.     |
| Recuperação de evidências esperadas entre os cinco primeiros resultados | R03             | ≥ 90%, com cobertura integral das evidências indispensáveis nos casos críticos | Semanal                                         | Relatório de avaliação da recuperação.          |
| Cumprimento das entregas planejadas                                     | R08             | ≥ 90% por período e entrega essencial até a semana 12                          | Semanal                                         | Cronograma e registro de entregas aceitas.      |
| Respostas indevidas diante de evidências insuficientes                  | R05             | ≤ 5%, sem ocorrências nos casos críticos avaliados                             | Semanal                                         | Relatório de testes de abstenção.               |
| Abstenções indevidas em perguntas respondíveis                          | R05             | ≤ 10%                                                                          | Semanal                                         | Registro de perguntas respondíveis recusadas.   |
| Exposições indevidas identificadas nos testes                           | R12             | Zero ocorrência nos cenários avaliados                                         | A cada alteração relevante e antes da liberação | Resultados dos testes de autorização.           |

Todas as metas dependem de aprovação institucional e de conjuntos de avaliação representativos. Os relatórios deverão indicar também a quantidade de casos avaliados, sua distribuição por assunto e eventuais limitações da amostra.

### 9.2. Fluxo de acompanhamento das respostas

```mermaid
flowchart TD
    A["Resposta planejada"]
    B["Execução das ações aprovadas"]
    C["Medição dos indicadores"]
    D{"Critérios atendidos?"}
    E["Acompanhamento da exposição residual"]
    F["Investigação do desvio"]
    G{"Risco materializado ou prevenção insuficiente?"}
    H["Execução da contingência"]
    I["Revisão da resposta"]
    J["Registro dos resultados e efeitos secundários"]

    A --> B
    B --> C
    C --> D
    D -->|Sim| E
    D -->|Não| F
    F --> G
    G -->|Sim| H
    G -->|Não| I
    H --> J
    I --> J
    E --> J
    J --> C
```

O acompanhamento poderá ser integrado às reuniões de progresso do projeto, reduzindo a necessidade de reuniões adicionais e evitando duplicidade de registros.

### 9.3. Interpretação dos resultados

Os resultados deverão ser interpretados conjuntamente, considerando possíveis conflitos entre os indicadores.

Exemplos relevantes incluem:

- Uma redução do tempo de resposta poderá ser acompanhada de perda de qualidade.
- Uma taxa elevada de respostas fundamentadas poderá coexistir com excesso de abstenções.
- A exclusão de documentos inadequados poderá reduzir a cobertura dos assuntos.
- Um cronograma aparentemente favorável poderá ocultar funcionalidades essenciais ainda incompletas.
- A ampliação da rastreabilidade poderá aumentar a exposição de informações armazenadas.

A efetividade das respostas dependerá da preservação conjunta dos objetivos técnicos, gerenciais e institucionais.

---

## 10. Decisões dependentes dos stakeholders

Determinadas respostas dependem de decisões que ultrapassam a autonomia operacional da equipe de desenvolvimento.

| Decisão necessária                                                          | Riscos relacionados     | Justificativa                                                                                  |
| --------------------------------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------- |
| Aprovação do escopo essencial da primeira versão                            | R08, R09, R10           | Estabelece os limites de trabalho e os critérios para incorporar novas demandas.               |
| Definição dos assuntos administrativos prioritários                         | R02, R03, R04, R15      | Orienta a curadoria documental e a seleção dos casos de referência.                            |
| Disponibilidade de representantes para validação dos conteúdos              | R02, R04, R05, R14      | Permite verificar a validade institucional das orientações apresentadas.                       |
| Aprovação dos critérios de qualidade e confiabilidade                       | R02, R03, R05, R15      | Define as condições mínimas aceitáveis para a geração e a recuperação de informações.          |
| Aprovação das regras de acesso e tratamento dos registros                   | R07, R12, R13           | Estabelece os limites institucionais de utilização, armazenamento e auditoria das informações. |
| Definição do canal de encaminhamento das dúvidas                            | R05, R14, R15           | Permite organizar o atendimento das situações não respondidas pelo assistente.                 |
| Aprovação das metas de desempenho e do cenário de carga                     | R01, R11, R15           | Permite avaliar a compatibilidade entre expectativas de utilização e capacidade computacional. |
| Aprovação de eventuais alterações no prazo ou nas funcionalidades entregues | R08, R09, R11, R14      | Permite resolver incompatibilidades entre escopo, capacidade, custos e prazo.                  |
| Definição dos critérios de aceitação da primeira versão                     | R02, R05, R08, R12, R15 | Estabelece as condições necessárias para a disponibilização inicial da solução.                |

Essas decisões constituem insumos para a etapa posterior de comunicação e alinhamento institucional.

---

## 11. Síntese gerencial

A definição das estratégias de resposta aos riscos do projeto Ágora resultou no planejamento de ações para os 15 riscos identificados e analisados nas etapas anteriores.

A distribuição das estratégias demonstra a predominância da mitigação, selecionada para 13 riscos, equivalente a aproximadamente 86,67% do registro.

### 11.1. Síntese dos resultados

| Elemento                                          | Resultado |
| ------------------------------------------------- | --------- |
| Total de riscos originais contemplados            | 15        |
| Riscos críticos contemplados                      | 2         |
| Riscos altos contemplados                         | 10        |
| Riscos moderados contemplados                     | 3         |
| Estratégias de mitigação                          | 13        |
| Estratégias de prevenção por eliminação da ameaça | 1         |
| Estratégias de aceitação ativa                    | 1         |
| Estratégias de transferência                      | 0         |
| Planos detalhados de resposta                     | 7         |
| Ações integradas identificadas                    | 9         |
| Ações de atenção gerencial inicial                | 5         |
| Possíveis riscos secundários identificados        | 8         |

### 11.2. Principais benefícios esperados

A implementação das respostas propostas poderá contribuir para:

- Aumento da confiabilidade e da fundamentação documental das respostas.
- Redução da utilização de informações institucionais inadequadas.
- Melhoria da recuperação de evidências documentais.
- Maior capacidade de identificação de perguntas sem fundamentação suficiente.
- Melhor utilização da infraestrutura computacional disponível.
- Redução de retrabalhos e alterações não controladas do escopo.
- Maior previsibilidade do cronograma.
- Preservação da confidencialidade das informações institucionais.
- Melhoria das condições de aceitação pelos coordenadores de projetos.

### 11.3. Limitações das respostas propostas

A efetividade das estratégias permanecerá condicionada à capacidade computacional existente, à disponibilidade dos representantes institucionais, à qualidade dos documentos, à capacidade da equipe e à adequação das metas de aceitação.

As ações propostas também poderão produzir efeitos secundários, especialmente relacionados ao aumento temporário da carga de trabalho, à redução da cobertura documental e ao encaminhamento excessivo de dúvidas.

Não existem, neste momento, resultados de implementação que permitam afirmar uma redução efetiva das probabilidades ou dos impactos originalmente atribuídos aos riscos.

### 11.4. Aspectos de maior atenção gerencial

A gerência do projeto deverá acompanhar especialmente cinco áreas:

1. **Confiabilidade das respostas e validade das fontes institucionais**, considerando a prioridade crítica dos riscos R02 e R04.
2. **Viabilidade técnica da execução local**, diante das limitações de desempenho e orçamento.
3. **Estabilidade do escopo e capacidade da equipe**, considerando a sobrecarga e o prazo de 12 semanas.
4. **Segurança e privacidade das informações**, em razão das consequências potencialmente críticas de uma exposição indevida.
5. **Efetividade das respostas planejadas**, mediante acompanhamento dos indicadores, contingências, riscos residuais e efeitos secundários.

### 11.5. Conclusão

O planejamento das respostas evidencia que o gerenciamento de riscos do projeto Ágora deverá integrar as dimensões tecnológica, documental, organizacional e gerencial.

A prioridade gerencial deverá concentrar-se na construção de uma base de conhecimento confiável, na fundamentação das respostas, na identificação dos limites da Inteligência Artificial e na compatibilidade entre os requisitos da solução e os recursos disponíveis.

A estratégia proposta privilegia ações incrementais, reutilização de recursos, controles integrados e avaliações verificáveis, respeitando as restrições financeiras, humanas e computacionais apresentadas no cenário.

A aprovação das metas, do escopo essencial, das regras institucionais e dos critérios de aceitação constituirá uma condição relevante para a execução dos planos.

Os resultados consolidados nesta etapa fornecem os subsídios necessários para a **Etapa 4 — Comunicação dos Riscos aos Stakeholders**, incluindo as prioridades de tratamento, as decisões pendentes, as limitações das respostas e os benefícios esperados.
