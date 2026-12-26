# LeadFlow Ia — Gestão Inteligente de Leads Educacionais

Aplicação web desenvolvida em **OutSystems Developer Cloud (ODC)** para centralizar o acompanhamento de leads de cursos, apoiar consultores comerciais na priorização de atendimentos e registrar auditoria de decisões de Inteligência Artificial.

> **Link de demonstração:** `https://personal-heoubtmq-dev.outsystems.app/LeadFlowIa/Dashboard`\
> *(Nota: o acesso às telas exige autenticação com um usuário válido do ambiente, como perfil Admin, ConsultorComercial ou GestorDeLead.)*

---

## 1. Problema e Solução

Instituições de ensino que dependem de planilhas e mensagens manuais perdem visibilidade do funil de vendas, atrasam prazos de retorno (SLA) e têm dificuldade para priorizar interessados com maior chance de matrícula.

O **LeadFlow Ia** resolve esse cenário reunindo em uma única plataforma:

* **Dashboard analítico** com indicadores e gráficos de prioridade, funil de status e origem dos leads;
* **Gestão de Leads e Interações** com controle de status, responsável, prazo SLA e histórico;
* **Catálogo de Cursos de Interesse** com modalidade, mensalidade e status de ativação;
* **Camada de IA e Auditoria** com campos de *Score IA*, *Resumo IA*, *Sugestão de Resposta IA* e tabela de logs (*LogDecisaoIA*).

---

## 2. Principais Funcionalidades

* **Dashboard:** KPIs de *Total de Leads*, *Leads de Alta Prioridade* e *Taxa de Conversão*, além de gráficos de *Leads por Prioridade*, *Funil de Status* e *Leads por Origem*.
* **Listagem e Filtros de Leads:** busca por nome/texto, filtro por status, visualização de *Score IA* e *Prazo SLA*, e botão para criação de novo lead (*Add Lead*).
* **Detalhe e Edição de Lead (`LeadDetailScreen` e `LeadEdit`):** visualização completa da mensagem inicial, resumo e sugestão de resposta da IA, além de formulário validado para atualização de dados.
* **Cursos de Interesse (`CursoInteresses`):** cadastro e listagem de cursos com busca e ordenação por nome, modalidade, mensalidade e status.
* **Auditoria de Decisões de IA (`LogDecisaoIAEdit`):** registro de *Prompt Sanitizado*, *Resposta Bruta*, *Prioridade Sugerida*, *Score Sugerido*, *Data de Execução*, *Sucesso* e *Mensagem de Erro*.

---

## 3. Arquitetura e Tecnologias

A solução foi construída no **OutSystems Developer Cloud (ODC)** e organizada logicamente segundo os princípios da **Arquitetura Canvas** dentro do módulo `LeadFlow Ia`:

| Camada | Responsabilidade | Principais Elementos |
| :--- | :--- | :--- |
| **Interface** | Telas, formulários, navegação e gráficos | `Dashboard`, `Leads`, `LeadDetailScreen`, `LeadEdit`, `CursoInteresses`, `LogDecisaoIAEdit` |
| **Core** | Regras de negócio, validações e transições de estado | Entidades `Lead`, `CursoInteresse`, `Interacao`, `LogDecisaoIA` e *Server Actions* de fluxo |
| **Foundation** | Componentes visuais e de visualização | `OutSystemsUI`, `OutSystemsCharts`, `OutSystemsMaps` e tema `LeadFlowIa` |

### Tecnologias e Componentes do OutSystems Forge

* **OutSystems Developer Cloud (ODC Studio)**
* **OutSystemsUI** (layout, formulários, tabelas, navegação e acessibilidade)
* **OutSystemsCharts** (gráficos do Dashboard)
* **OutSystemsMaps** (dependência disponível na solução)

---

## 4. Recurso de IA e Limitações Conhecidas

O projeto modela o suporte à decisão por IA diretamente no fluxo do lead, exibindo **Score IA**, **Resumo IA** e **Sugestão de Resposta IA** na tela de detalhes, além da entidade de auditoria **LogDecisaoIA**.

**Transparência sobre limitações atuais:**

* O **Score IA** não é editável manualmente em `LeadEdit` para preservar a integridade da pontuação automática. Na inspeção atual, o fluxo `SaveDetail` ainda não invoca uma API/ação de recálculo de score ao salvar leads manuais, fazendo com que novos registros criados pela tela fiquem com `Score IA = 0` até a integração do gatilho automático.
* Na tela **Curso Interesses**, o campo *Valor Mensalidade* ainda exibe o símbolo de dólar (`$`) devido à formatação padrão de moeda.
* No **Dashboard**, o cartão *Taxa de Conversão* exibe a quantidade absoluta de leads matriculados (`2`) em vez do percentual calculado.

---

## 5. Como Testar a Aplicação

1. Acesse o link da aplicação: `https://personal-heoubtmq-dev.outsystems.app/LeadFlowIa/Dashboard`.
2. Faça login com uma conta autorizada do ambiente.
3. No **Dashboard**, navegue pelos indicadores e gráficos do funil.
4. Acesse a aba **Leads**, utilize a busca ou o filtro de status e abra um lead (ex.: *Júlia Martins Caetano*) para visualizar os campos de IA (*Score IA*, *Resumo IA* e *Sugestão Resposta IA*).
5. Clique em **Edit details** para testar as validações do formulário `LeadEdit`.
6. Acesse **Curso Interesses** para consultar ou cadastrar cursos.
7. Para testar a auditoria de IA, abra a rota `/LogDecisaoIAEdit?LeadId=4&LogDecisaoIAId=0` (ajustando o `LeadId` conforme necessário).

---

## 6. Prints da Aplicação

*(Substitua os caminhos abaixo pelos arquivos de imagem capturados do seu projeto antes da entrega final.)*

* `prints/dashboard.png` — Visão geral do Dashboard (KPIs e gráficos).
* `prints/leads.png` — Listagem de Leads com *Score IA* e *Prazo SLA*.
* `prints/lead-detail.png` — Tela de detalhe com *Resumo IA* e *Sugestão de Resposta IA*.
* `prints/curso-interesses.png` — Catálogo de Cursos de Interesse.
* `prints/log-decisao-ia.png` — Formulário de auditoria `LogDecisaoIAEdit`.