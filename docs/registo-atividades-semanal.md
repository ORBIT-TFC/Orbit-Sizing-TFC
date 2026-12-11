# Registo de atividade semanal – ORBIT Sizing (TFC 2026/27)

Autores: Gonçalo Oliveira (a22407799) e Francisco Graça (a22409338). Módulo: Intelligent Sizing & Team Recommendation Engine (projeto ORBIT, com a CGI).

## Sobre este documento
- **Pedido:** o professor pediu um registo semanal que mostre, no final, o que se fez em cada semana e a evolução do trabalho. O formato é livre.
- **O que se regista:** o que aconteceu desde que o grupo foi atribuído ao TFC. A primeira atividade registada é a reunião de 23/10/2026.
- **Registo por dias, não por horas.** As horas que aparecem são só as das reuniões.
- **Quem escreve:** as entradas até 11/11/2026 são do grupo (Gonçalo e Francisco), reconstruídas a partir das notas das reuniões, dos emails e do registo de IA, e corrigidas pelo Gonçalo. O Francisco acrescenta as suas atividades a partir de agora, com o nome na coluna "Quem". O que está marcado com `[ ]` não está documentado e não se inventa.
- **"Com IA":** a atividade teve apoio de IA; o resumo está em [registo-uso-ia.md](registo-uso-ia.md).
- **Relação com o Notion:** o regulamento pede registo de atividades numa ferramenta de gestão. O detalhe das tarefas está no Notion do grupo; este documento é o resumo semanal.
- **Semanas:** de segunda a domingo.

## Evolução em resumo
| Semana | Fase | Marco principal |
|---|---|---|
| 19–25/10 | Arranque | 1.ª reunião com a CGI (23/10); Notion definido como ferramenta oficial; análise inicial do GitBook do ORBIT |
| 26/10–01/11 | Preparação | Sem reunião com a CGI; template do Notion recebido (30/10); planeamento das dúvidas para a reunião seguinte |
| 02–08/11 | Levantamento de requisitos (início) | Reunião de trabalho com a CGI (05/11, com o orientador); prioridade até 13/12 definida; requisitos FR/US organizados; equipas ORBIT identificadas |
| 09–15/11 | Levantamento de requisitos | Reunião ORBIT de 10/11 cancelada e substituída pelo email da CGI; contactos das equipas registados; registo semanal criado |
| 16–22/11 | Início do relatório | Reunião de acompanhamento com a CGI (19/11); regras para contactar as outras equipas; meeting notes enviadas |
| 23–29/11 | Organização e relatório | Notion montado com o template da CGI (tarefas até 13/12, riscos, dependências, reuniões); email à CGI com as dúvidas em aberto; sessão "Support & Follow-up" de 27/11 com os professores; repositório criado em ORBIT-TFC; emails de alinhamento às cinco equipas de que dependemos (27/11) e primeiras respostas (NBQ, Backend); relatório preliminar enviado ao orientador (29/11), com feedback muito positivo |
| 30/11–06/12 (em curso) | Alinhamento com as outras equipas e relatório | As cinco equipas de que dependemos responderam (Risk, Knowledge e Avaliação de IA entre 30/11 e 01/12); relatório atualizado com as respostas e o feedback do orientador; reunião de integração da CGI (02/12) |

---

## Semana 19–25/10/2026 – Arranque com a CGI
**Resumo:** primeira reunião com a equipa da CGI e primeira leitura da documentação do ORBIT.

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 23/10, 16:00–16:30 | **1.ª reunião com a CGI** (apresentação). Participantes: Ana David, Mariana Sousa, José Brás, Luís Sousa, Tiago Martins (CGI e orientação); Francisco Graça e Gonçalo Oliveira. Temas: apresentação das pessoas, enquadramento do TFC, relação com os outros TFC do ORBIT, apresentação do GitBook, ferramentas (Notion), pedido de meeting notes após cada reunião | Grupo | Meeting notes enviadas à CGI |
| 23/10 | Redação das meeting notes no formato pedido pela CGI (assunto com o nome do TFC e a data, saudação, despedida), com IA, revistas e alteradas pelo Gonçalo. Enviadas à Mariana Sousa com os restantes em Cc | Grupo (com IA) | Email de meeting notes |
| 23/10 | Leitura e análise do GitBook do ORBIT (cerca de metade das páginas): o que é do módulo Sizing, o que toca no nosso e o que é só contexto; identificação do Talent como dependência mais crítica; inconsistências de nomes de campos entre módulos; dúvida sobre se os dados de risco chegam diretamente ou via Backend | Grupo (com IA) | `[ ]` (análise feita em conversa, não guardada em ficheiro) |

**Decisões:** o Notion é a ferramenta oficial de gestão; o Trello do grupo fica para dúvidas, decisões e links.
**Dependências identificadas:** Talent (consome o Sizing); Risk (fluxo por definir).
**Próximos passos (na altura):** ler o resto da documentação e preparar a reunião de trabalho.

---

## Semana 26/10–01/11/2026 – Preparação
**Resumo:** não houve reunião com a CGI nem avanço no trabalho em si. O grupo preparou a reunião seguinte.

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 30/10 | Receção do email da Mariana Sousa "NextGen \| Notion - Template a usar para TFC", com o link do template do Notion para duplicar e as instruções | CGI | Email de 30/10 |
| Durante a semana (dias `[ ]`) | Planeamento das dúvidas a tirar na reunião seguinte; balanço do que já estava disponível e do que faltava; recolha de informação | Grupo | `[ ]` |

**Decisões:** nenhuma.
**Dependências identificadas ou atualizadas:** nenhuma.
**Bloqueios e questões pendentes:** nenhum registado.
**Próximos passos (na altura):** reunião de trabalho com a CGI (realizada a 05/11).

---

## Semana 02–08/11/2026 – Reunião de trabalho e requisitos
**Resumo:** reunião de trabalho com a CGI (com o orientador) que definiu a prioridade até 13/12, organização dos requisitos fornecidos e identificação de todas as equipas do ORBIT.

Início de novembro (datas exatas `[ ]`, até 04/11): criação do quadro Trello do grupo (é nosso, serve para nos organizarmos); acesso à organização GitHub ORBIT-TFC e ao repositório de infraestrutura; template Notion da CGI duplicado.

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 04/11 | Leitura do repositório de infraestrutura do ORBIT, do template Notion e do resto do GitBook (âmbito, requisitos FR/NFR, user stories, modelo ER, starter kit, contratos, governação, roadmap, ambientes, Git, dados de referência, métricas) | Grupo (com IA) | [registo-uso-ia.md](registo-uso-ia.md) |
| 04/11 | Reestruturação do Trello: backlog dividido em "1.ª entrega" e "depois da 1.ª entrega"; perguntas para a CGI organizadas; cartões de decisões e de links | Grupo (com IA) | Quadro Trello |
| 04–05/11 | Preparação da reunião com a CGI: perguntas ordenadas por prioridade e explicadas | Grupo (com IA) | Documento de preparação (uso interno) |
| 05/11, 12:00–12:30 | **Reunião de trabalho com a CGI.** Participantes: Mariana Sousa, Ana David, Tiago Martins (CGI); José Brás (orientador); Francisco Graça e Gonçalo Oliveira | Grupo | [Notas da reunião](reunioes/2026-11-05-reuniao-cgi.md) |
| 05/11 | Análise do transcript da reunião e redação das meeting notes: decisões, ações da CGI e do grupo, próximos passos. Feitas com IA, revistas e alteradas pelo Gonçalo. Enviadas à Mariana Sousa | Grupo (com IA) | [Notas da reunião](reunioes/2026-11-05-reuniao-cgi.md); email enviado |
| 05/11 | Trello: lista com os 24 requisitos fornecidos (FR-01 a FR-12 e US-01 a US-12); lista de datas; lista de perguntas já respondidas pela CGI | Grupo (com IA) | [requisitos-sizing.md](requisitos-sizing.md) |
| 05/11 | Estrutura de documentos de apoio (decisões, dependências, requisitos, glossário, calendário); confirmação de que o COCOMO é o modelo de estimativa de custos dado em aula | Grupo (com IA) | Documentos de apoio |
| 05/11 | Registo da apresentação obrigatória de 09/12 (regras do Moodle, avaliação por pares) | Grupo (com IA) | [calendario.md](calendario.md) |
| 05/11, 16:00 | Receção do email da Mariana Sousa com as equipas do ORBIT e as regras de colaboração (tratado a 11/11) | CGI | Email "TFC \| Projeto ORBIT \| Equipas" |

**Decisões (da CGI, 05/11):**
- Até 13/12 a prioridade é o relatório: requisitos funcionais e não funcionais, âmbito e dependências. Ainda não se programa.
- Os dados do Backend consomem-se por API, como caixa preta, sem acesso direto à base de dados; o módulo testa-se com mocks.
- Se precisarmos de base de dados própria, a escolha é nossa (evitar SQL se for leve, por custos).
- O fluxo de dados do Risk (direto ou via Backend) é proposta nossa, com as equipas Backend e Risk; a CGI decide depois.
- O output principal do Sizing é o FTE; depois horas, perfis e custo. O método de cálculo ainda não está definido (investigar COCOMO e fórmulas de Erlang).

**Dependências identificadas ou atualizadas:** Backend (API caixa preta); Risk; NBQ (o Sizing deve indicar que perguntas fazer por tipologia de projeto); Talent; contacto necessário para "assessments" (grupo por confirmar).
**Bloqueios e questões pendentes:** âmbito (só operação ou também transição e onboarding); dados históricos para calibrar; quais os dados da CGI que podem ir para ferramentas de IA externas.
**Próximos passos (na altura):** levantamento de requisitos; pesquisa de COCOMO e Erlang.

---

## Semana 09–15/11/2026
**Resumo:** a reunião com todas as equipas foi cancelada e substituída por um email da CGI; contactos organizados; preparação da apresentação, do relatório e deste registo.

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 10/11 | **A reunião com toda a equipa ORBIT não se realizou.** Foi cancelada e substituída pelo email da Mariana Sousa com as equipas, os contactos e as regras de colaboração. Motivo e data do aviso: `[ ]` | CGI | Email "TFC \| Projeto ORBIT \| Equipas" |
| 11/11 | Registo das equipas ORBIT, dos contactos e de quem contactar por tema; registo das regras de colaboração entre equipas pedidas pela CGI (contacto direto, meeting notes obrigatórias com dependências e bloqueios, validação com a CGI de alterações de âmbito e arquitetura) | Grupo (com IA) | [dependencias.md](dependencias.md), [decisoes.md](decisoes.md) |
| 11/11 | Registo do tema da apresentação de 09/12: ponto de partida, o que foi pedido e objetivo final | Grupo (com IA) | Notas internas |
| 11/11 | Criação deste registo semanal e preenchimento das semanas anteriores, corrigido com as respostas do Gonçalo | Grupo (com IA) | Este documento |

**Decisões:** o registo semanal é por dias (sem horas); o Francisco acrescenta as suas entradas.
**Dependências identificadas ou atualizadas:** contactos das equipas Backend, Risk, NBQ, Talent, Knowledge, Avaliação de IA e Gerador de avaliações já disponíveis.
**Bloqueios e questões pendentes:** as dúvidas que se iam levar à reunião de 10/11 (âmbito, dados históricos, confidencialidade e uso de IA, contacto de "assessments", contrato com o Talent) continuam por perguntar e têm de ir por email à CGI.
**Próximos passos:** contactar diretamente Backend e Risk para propor o fluxo do Risk; rever FR/US e acrescentar o que falta (tipologias, NBQ, custo e horas); pesquisar COCOMO e Erlang; rascunho do relatório ao orientador até 04/12; preparar a apresentação de 09/12; repartir tarefas entre o Gonçalo e o Francisco.

---

## Semana 16–22/11/2026
**Resumo:** arranque da escrita do relatório da 1.ª entrega intercalar, plano da semana definido e reunião de acompanhamento com a CGI.

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 19/11 | Plano do que avançar no relatório (estrutura segundo o Anexo A do regulamento; primeiros rascunhos dos capítulos do problema e da viabilidade; requisitos; mapa de dependências; primeira leitura de COCOMO e Erlang) e guião oral curto para o ponto de situação à CGI | Grupo (com IA) | [registo-uso-ia.md](registo-uso-ia.md) |
| 19/11, horário `[ ]` | **Reunião de acompanhamento com a CGI.** Participantes: Mariana Sousa, Ana David, Tiago Martins (CGI); Francisco Graça e Gonçalo Oliveira. Temas: ponto de situação do Orbit Sizing; validação das meeting notes das reuniões com outras equipas; confirmação das decisões técnicas com a CGI; como contactar as outras equipas; Notion como ferramenta oficial | Grupo | [Notas da reunião](reunioes/2026-11-19-reuniao-cgi.md) |
| 19/11 | Envio dos pedidos de acesso ao Notion à equipa da CGI (recebidos) | Gonçalo | Dito na reunião de 19/11 |
| 19/11 | Análise do transcript parcial da reunião e redação das meeting notes; lista das dúvidas técnicas ainda em aberto | Grupo (com IA) | [Notas da reunião](reunioes/2026-11-19-reuniao-cgi.md) |
| Entre 19 e 23/11 (dia `[ ]`) | Envio das meeting notes de 19/11 à Mariana Sousa, com os restantes em Cc | Grupo | Email enviado |

**Decisões (da CGI, 19/11):**
- O Notion é a ferramenta oficial e tem de estar sempre disponível para a CGI; o Trello pode continuar como rascunho interno. O trabalho passa para o Notion, com páginas de riscos e dependências.
- As notas das reuniões com outras equipas vão à equipa envolvida (que valida) e à CGI.
- As decisões técnicas com impacto noutras equipas confirmam-se com a CGI antes de avançar.
- Contactar já as outras equipas: email com o que identificámos, como agenda, e reunião em chamada.
- Próxima reunião de acompanhamento daqui a 15 dias (por volta de 04/12).

**Bloqueios e questões pendentes:** continuam por enviar à CGI as dúvidas de âmbito e de dados históricos; o repositório Git do módulo ainda não existe.
**Próximos passos (na altura):** contactar as outras equipas; passar o Trello para o Notion; rascunho do relatório ao orientador até 04/12.

---

## Semana 23–29/11/2026
**Resumo:** organização do trabalho no Notion, plano do relatório por capítulo, envio das dúvidas em aberto à CGI, sessão de 27/11 com os professores, criação deste repositório, emails de alinhamento às cinco equipas de que dependemos, primeiras respostas e envio de uma versão preliminar do relatório ao orientador, com feedback.

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 23/11 | Plano do relatório da 1.ª entrega por capítulo do Anexo A (o que já dá para escrever, o que falta, ordem sugerida, atenção ao vídeo de 2 minutos) e análise do que o template do Notion e o GitBook pedem | Gonçalo (com IA) | [registo-uso-ia.md](registo-uso-ia.md) |
| 23/11 | Proposta do que pôr no Notion, revista e aprovada pelo Gonçalo (nome "Orbit Sizing TFC", colunas Prioridade/Requisito/Evidência, US já na base, estado em palavras, responsáveis por definir) | Gonçalo (com IA) | [decisoes.md](decisoes.md) |
| 23/11 | O espaço Notion antigo atingiu o limite de blocos do plano gratuito. Passagem a um espaço novo com plano de estudante | Gonçalo | Notion |
| 23/11 | Notion novo, página "Orbit Sizing TFC": base de tarefas com atividades feitas desde 23/10, tarefas até 13/12, marcos e US-01 a US-12; visão geral e estado atual; páginas "Riscos e bloqueios" (10 riscos), "Dependências" e "Reuniões e decisões" | Gonçalo (com IA) | Notion |
| 23/11 | Convites do Notion enviados: Francisco com acesso completo; CGI e orientadores com permissão de edição | Gonçalo (com IA, pelo browser) | Lista de partilha da página |
| 23/11 | Template original da CGI duplicado para o espaço novo; a base, as vistas e as linhas passaram para esse template | Gonçalo (com IA) | Notion |
| 23/11 | Email à CGI enviado pelo Gonçalo (rascunho feito com IA e revisto por ele): novo convite do Notion, motivo da mudança e dúvidas em aberto (âmbito, dados, "assessments", repositório, ambientes) | Gonçalo (com IA no rascunho) | Email enviado a 23/11 |
| 24/11 | Pesquisa sobre o COCOMO II e sobre o modelo de Erlang C, como opções para o método de cálculo | Francisco | Notion (tarefas de pesquisa de 24/11) |
| 24–26/11 | Relatório: modelo e estrutura, e capítulos 1 a 3 (identificação do problema, viabilidade e pertinência, benchmarking) | Francisco | Relatório em preparação (fora deste repositório) |
| 25/11 | Receção de uma template de apresentação dada pelo professor; resumo das regras e da estrutura para preparar a apresentação de 5 minutos de 09/12 | Gonçalo (com IA) | Notas internas |
| 25/11 | Receção do convite do José Brás para a reunião "TFC ULHT - Support & Follow-up" (realizada a 27/11) | José Brás | Email de 25/11 |
| 25–27/11 | Primeira versão do PowerPoint da apresentação de 09/12 e do guião das falas | Francisco | Versão final em [apresentacao-tfc-2026-12-09.pptx](apresentacao-tfc-2026-12-09.pptx) |
| 26/11 | Receção do convite da Mariana Sousa para a reunião "TFC \| Integração Projeto ORBIT", enviado às equipas e à CGI (data e hora `[ ]`) | CGI | Email de 26/11 |
| 27/11 | Preparação de perguntas para a reunião com os professores, centradas no relatório da 1.ª intercalar | Gonçalo (com IA) | [registo-uso-ia.md](registo-uso-ia.md) |
| 27/11, 16:00–19:00 | **Sessão "TFC ULHT - Support & Follow-up" com os professores José Brás e Luís Sousa.** Método de cálculo para o FTE (ainda sem decisão da CGI; o professor vai enviar documentação sobre algoritmos); tamanho do relatório (50 a 55 páginas, detalhe dos requisitos em anexo); marcos no cronograma; perguntas do Gonçalo sobre o relatório e respostas às dúvidas do email de 23/11 (repositório em ORBIT-TFC, ambientes Local, DEV e TEST, sem dados históricos, "assessments" aponta para o grupo de avaliação de IA, só se codifica no ambiente da CGI); regra de prova de atividade no Git | Gonçalo e Francisco | [Notas da sessão](reunioes/2026-11-27-support-follow-up.md) |
| 27/11 | Registo do que foi respondido e do que ficou por perguntar; rascunho de email ao professor a pedir a documentação sobre os algoritmos; atualização das decisões, dependências e requisitos | Gonçalo (com IA) | [Notas da sessão](reunioes/2026-11-27-support-follow-up.md), [decisoes.md](decisoes.md) |
| 27/11 | **Criação do repositório Orbit-Sizing-TFC na organização ORBIT-TFC** e primeiro envio da documentação do trabalho feito (registos, reuniões, decisões, dependências, requisitos) | Gonçalo (com IA) | Este repositório |
| 27/11 | **Emails de alinhamento de dependências** às equipas Backend, Risk, NBQ, Knowledge e Avaliação de IA: o que identificámos como dependência com cada uma, perguntas por equipa, resposta pedida até 02/12 e chamada de 20 a 30 minutos se for preciso. Rascunhos feitos com IA, revistos e enviados pelo Gonçalo | Gonçalo (com IA nos rascunhos) | Emails enviados a 27/11 |
| 27/11 | Email ao professor José Brás a relembrar a documentação sobre algoritmos | Gonçalo (com IA no rascunho) | Email enviado a 27/11 |
| 28/11 | **Resposta do NBQ** ao email de dependências: prefere receber de nós a lista das unidades de informação do Sizing; fluxo Backend → NBQ → Backend, sem chamada direta. Resposta nossa enviada no mesmo dia | Gonçalo (com IA no rascunho) | Emails de 28/11 |
| 28/11 | **Email do orientador** com os pedidos para o relatório: usar a página de fundamentos matemáticos do GitBook como ponto de partida, complementar com fontes originais, justificar o método por tipo de atividade AMS e acrescentar as referências indicadas | José Brás | Email de 28/11 |
| 28/11 | **Relatório da 1.ª intercalar:** primeira versão completa, em LaTeX (Overleaf), seguida de revisão independente feita com outra instância de IA e de correções; repartição dos capítulos entre os dois autores | Grupo (com IA) | Relatório em preparação (fora deste repositório) |
| 29/11 | **Email à coordenação de TFC** a perguntar se o vídeo de 2 minutos da 1.ª entrega é obrigatório quando ainda não há código nem resultados (resposta pedida até 04/12) | Gonçalo | Email enviado a 29/11 |
| 29/11 | **Respostas do Backend** (duas): contrato por módulo, operações longas com estado próprio, identificador de pedido e formato de erro, fluxo do Risk via Backend por omissão. Respondemos com quatro perguntas de confirmação | Gonçalo / Backend | Emails de 29/11 |
| 29/11 | **Relatório preliminar enviado ao orientador** para feedback (estrutura, hipóteses, opções de método, planeamento) | Francisco | Email enviado a 29/11 |
| 29/11 | Organização do quadro Trello: cartões dos entregáveis e das dúvidas, com etiquetas | Francisco | Quadro Trello |
| 29/11 | **Feedback do orientador:** apreciação muito positiva; correções de modelação e de organização, a fazer de forma progressiva e sem reformular o relatório; coorientador em Cc de tudo. Agradecimento enviado aos dois orientadores | José Brás / Gonçalo | Emails de 29/11 |
| 29/11 | Relatório atualizado com as correções principais: casos de uso com atores e relações `include`/`extend`, user stories agrupadas em épico e *features*, modelo de dados com atributos e cardinalidades, diagrama de classes conceptual | Grupo (com IA) | Relatório em preparação |

**Decisões (dos professores, 27/11):**
- Método de cálculo no relatório: opções, critérios de escolha e opção provisória, com a indicação de que falta afinar, justificados academicamente.
- Contexto e compromissos: escrever o que sabemos e o que achamos que vamos conseguir, como hipóteses, sem prometer o que possamos não atingir.
- Dependências sem resposta das outras equipas: escrevem-se como pressuposto, a aguardar confirmação.
- Cap. 3.3 do relatório: pode referir-se a disponibilização às congéneres da CGI, sem venda externa.
- Relatório com cerca de 50 a 55 páginas no máximo; detalhe dos requisitos em anexo.
- Repositório do Sizing na organização ORBIT-TFC; ambientes Local, DEV e TEST.
- Não existem dados históricos de sizing.
- Só se codifica no ambiente da CGI, por privacidade de dados.
- Prova de atividade no Git: commit com as datas das reuniões e das atividades, com print do email ou markdown.

**Decisões e orientações de 28 e 29/11:**
- Método de cálculo: sem algoritmo imposto; justificar o método mais adequado por tipo de atividade AMS, a partir da página de fundamentos do GitBook e das fontes originais (orientador, 28/11).
- Backend: contrato conceptual com `serviceId` e `drivers`; resposta síncrona se rápida e 202 com identificador se longa; `X-Request-Id`; Risk via Backend por omissão (29/11). Modo e formato de erro por validar com a CGI.
- NBQ: enviamos a lista das unidades de informação do Sizing; fluxo Backend → NBQ → Backend (28/11).
- Orientação: coorientador em Cc de tudo; aplicar só as correções principais do feedback, sem reformular o relatório (29/11).

**Dependências identificadas ou atualizadas:** o Talent só se faz para o ano (dito a 27/11, por confirmar com a CGI por escrito). "Assessments" aponta para o grupo de Avaliação de IA e guardrails. Backend e NBQ responderam; Risk, Knowledge e Avaliação de IA foram contactados e responderam na semana seguinte.
**Bloqueios e questões pendentes:** sem resposta: âmbito (operação ou também transição e onboarding), o que mostrar no vídeo de 2 minutos sem código (pergunta enviada à coordenação de TFC a 29/11) e quando recebemos acessos ao ambiente da CGI; por perguntar: Anexo A ou B, confidencialidade e uso de IA com dados da CGI e fork do repositório na organização do DEISI.
**Próximos passos:** aplicar o feedback do orientador; esperar as respostas das outras equipas; enviar o relatório completo ao orientador até 04/12; preparar a apresentação de 09/12.

---

## Semana 30/11–06/12/2026 (em curso)
**Resumo (até 04/12):** as cinco equipas de que dependemos responderam; o relatório foi atualizado com as respostas; reunião de integração da CGI a 02/12 e reunião com a CGI a 03/12; lista de informação enviada ao NBQ; segunda resposta do Risk; repositório e Notion atualizados.

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 30/11 | **Pedido do Frontend** sobre o painel de dimensionamento (RF09): se o motor devolve explicação e pressupostos e o que o painel deve mostrar. Respondemos com o que o Sizing garante em dados estruturados (pressupostos, fatores, confiança, versões) e o que é opcional (explicação em linguagem natural) | Gonçalo (com IA no rascunho) | Email enviado a 30/11 |
| 30/11 | **Resposta do Risk:** produz o valor de cada risco individual (probabilidade e impacto) e um score geral em cinco dimensões; os dados chegam via Backend; ainda sem formato nem exemplo; o âmbito está a ser discutido com a CGI. Respondemos com três perguntas (escala, tipos de aplicação, exemplo provisório) | Gonçalo (com IA no rascunho) | Emails de 30/11 |
| 01/12 | **Resposta do Knowledge:** pontuação de maturidade documental por serviço (0 a 100) com três dimensões; prefere que chegue via Backend; sem data de entrega nem contrato fechado. Respondemos com duas perguntas e informámos o Backend, com a proposta de tratar um serviço não avaliado como dado ausente, nunca como zero | Gonçalo (com IA nos rascunhos) | Emails de 01/12 |
| 01/12 | **Resposta da Avaliação de IA:** só avalia a explicação, não o cálculo; precisa por execução do input, do texto, das fontes, do modelo e da versão do prompt. Respondemos com a proposta de guardar esses dados por execução e uma pergunta sobre o momento da avaliação | Gonçalo (com IA no rascunho) | Email enviado a 01/12 |
| 01/12 | Relatório atualizado com as respostas do Risk, do Knowledge e da Avaliação de IA (tabela de dependências, requisitos e planeamento) | Grupo (com IA) | Relatório em preparação |
| 01/12 | Notion e Trello atualizados com as respostas das equipas, as decisões, os riscos e as tarefas | Gonçalo (com IA) | Notion e Trello |
| 01/12 | **Resposta do NBQ** (à noite) à nossa pergunta sobre dados em falta: um dado está em falta quando se aplica ao serviço e ainda não há valor conhecido; zero é valor conhecido; um valor dado antes mantém-se. Mantemos "ausente, nunca zero" | NBQ / grupo | Email do NBQ, 01/12 |
| 02/12 | Relatório atualizado com a resposta do NBQ | Grupo (com IA) | Relatório em preparação |
| 01–02/12 | PowerPoint da apresentação refeito: design mais simples e menos texto, só como suporte visual (8 diapositivos, com notas para quem apresenta) | Francisco | [apresentacao-tfc-2026-12-09.pptx](apresentacao-tfc-2026-12-09.pptx) |
| 02/12 | **Resposta do Frontend** à nossa resposta de 30/11: está tudo alinhado com o que previam para o painel de dimensionamento (RF09) e não pedem campos adicionais; esperam que o contrato com o Backend estabilize para avançar com a integração. Registámos a resposta nas dependências e nas decisões | Gonçalo (com IA na leitura e no registo) | Email recebido a 02/12 |
| 02/12, 15:30–16:00 | **Reunião de integração ORBIT** (CGI, orientação e todas as equipas). Informativa: cadência de reuniões em janeiro, documento de dependências de todos os grupos, contratos CGI e canais de comunicação | Gonçalo e Francisco | [Notas da reunião](reunioes/2026-12-02-reuniao-integracao.md) |
| 02/12, 17:18 (hora agendada) | **Envio das meeting notes** da reunião de integração à CGI (Mariana Sousa, com os restantes da CGI, a orientação e o Francisco em Cc), com o assunto "ORBIT – Intelligent Sizing & Team Recommendation Engine – Reunião de 02/12/2026" | Gonçalo | Email agendado no Gmail para as 17:18 |
| 02/12 | Atualização deste repositório com o que se fez desde 27/11 (registo semanal, decisões, dependências, requisitos, calendário, reunião de 02/12) | Gonçalo (com IA) | Commits de 02/12 |
| 03/12 | Preparação da reunião com a CGI: o que apresentar e que perguntas fazer | Francisco | Notas internas |
| 03/12, 12:00–12:30 | **Reunião com a CGI:** apresentámos os alinhamentos com as outras equipas e fizemos as perguntas técnicas (modo de resposta, caminho dos dados, dados em falta, stack e base de dados) | Gonçalo e Francisco (com IA na preparação) | [Notas da reunião](reunioes/2026-12-03-reuniao-cgi.md) |
| 03/12 | Envio das meeting notes à CGI, com a orientação em Cc | Francisco | Email de 03/12 |
| 03/12 | Notion: tarefas atribuídas a cada um; novidades do Notion passadas para o Trello | Francisco | Notion e Trello |
| 03/12 | **Respostas às perguntas para a próxima reunião com a CGI** (a parte do Francisco): âmbito e tipologias AMS, perfis, cenários, avaliação de IA, modelo de dados, stack e base de dados | Francisco | [respostas-perguntas-cgi-francisco.docx](respostas-perguntas-cgi-francisco.docx) |
| 03/12 | Primeira versão da lista de informação do Sizing enviada ao NBQ, com o Backend em cópia (provisória) | Gonçalo (com IA) | Email de 03/12 |
| 03/12 | **Segunda resposta do Risk**, com um exemplo provisório para o mock | Equipa do Risk | Email de 03/12 |
| 04/12 | Análise da resposta do Risk e atualização das dependências, do Notion e deste repositório | Gonçalo (com IA) | Commits de 04/12 |

**Decisões:**
- Knowledge: o resumo de maturidade chega via Backend (a confirmar); serviço não avaliado tratado como ausente, nunca como zero (01/12).
- Avaliação de IA: só avalia a explicação; vamos guardar por execução os dados de que precisa (proposta nossa, 01/12).
- Referências: sem ferramenta de gestão por agora (01/12).
- Um dado em falta não é representado por zero (03/12).
- CGI (02/12): sem dailies a partir de janeiro; weeklies em algumas equipas; "integração" no assunto das reuniões de integração; canais informais até haver código, depois Teams CGI.

**Dependências identificadas ou atualizadas:** as cinco equipas responderam; nenhuma tem contrato ou mock fechado. O Frontend confirmou (02/12) o alinhamento do painel (RF09) e espera pelo contrato com o Backend. A CGI pediu (02/12) um documento com as dependências de todos os grupos; o Excel do NBQ pode ser adaptado.
**Bloqueios e questões pendentes:** campos do pedido e da resposta; representação de um dado em falta; lista de informação por validar com a CGI; campos do Risk; modo síncrono ou assíncrono e formato de erro do contrato com o Backend, por validar com a CGI; caminho da maturidade documental e dos dados da explicação; âmbito do Risk (recursos humanos); confirmação da saída do Talent; vídeo da 1.ª entrega; data dos acessos ao ambiente da CGI; formato e prazo do documento de dependências.
**Próximos passos:** assinatura do contrato nos escritórios da CGI (04/12); enviar o relatório ao orientador; validar com a CGI a lista de chaves dos `drivers`; responder ao Risk; definir os campos de entrada e de saída; preparar a apresentação de 09/12; entregar a 13/12; reunião de acompanhamento por volta de 17/12.

## Semana 07–13/12/2026 (em curso)

| Data | Atividade | Quem | Evidência |
|---|---|---|---|
| 08/12 | Resumo do projeto escrito e publicado no Moodle («ORBIT Sizing – Intelligent Sizing & Team Recommendation Engine») | Francisco | Publicado no Moodle |
| 08/12 | Guião da apresentação exportado em PDF | Francisco | Guião (PDF) |
| 09/12 | PowerPoint atualizado: o coorientador, professor Luís Sousa, passa a aparecer no diapositivo da orientação | Francisco | [apresentacao-tfc-2026-12-09.pptx](apresentacao-tfc-2026-12-09.pptx) |
| 09/12, 18:30–19:00 | **Apresentação do TFC na Lusófona** (5 minutos por TFC): o Francisco apresentou o grupo, a CGI e o ORBIT; o Gonçalo apresentou o problema, a ideia do motor de dimensionamento e como vamos trabalhar. Guião das falas do Gonçalo revisto com IA para ficar mais curto e direto | Francisco e Gonçalo (com IA na revisão do guião) | Apresentação feita a 09/12 |
| 10/12 | Notion atualizado com o trabalho do Francisco; Trello organizado a partir do Notion; respostas e PowerPoint acrescentados a este repositório | Francisco | Commit de 10/12 |
| 10/12 | **Vídeo da 1.ª entrega** gravado e publicado no YouTube | Gonçalo e Francisco | [Vídeo](https://youtu.be/1Ja2qTtpXfI) |
| 10/12 | Relatório da 1.ª entrega atualizado com o link do vídeo e a declaração de uso de IA assinada pelos dois | Gonçalo e Francisco (com IA) | Relatório a entregar na plataforma |
| 11/12 | **Indicação dos professores sobre o NDA:** como temos NDA com a CGI, não fazemos o fork no DEISI; o repositório fica na ORBIT-TFC e mais tarde recebemos uma lista de pessoas a quem dar acesso. Relatório atualizado (explicação e novo anexo) e NDA preparado para anexar à entrega | Gonçalo (com IA) | [decisoes.md](decisoes.md) |
| 11/12 | **1.ª entrega intercalar submetida** na plataforma de TFC: relatório num só PDF, com o NDA no fim como anexo (indicação do professor, porque a plataforma só aceita um ficheiro) e os links do vídeo e do repositório no capítulo 1 | Gonçalo | Submissão na plataforma de TFC |

**Próximos passos:** reunião de acompanhamento com a CGI por volta de 17/12; submeter as avaliações às apresentações dos colegas no Moodle (mínimo de 25 por aluno).
