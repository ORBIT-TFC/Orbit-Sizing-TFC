# Decisões – ORBIT Sizing

Regra de trabalho: o que fizermos sobre stack, contrato da API e ambiente é proposta para validação, não decisão, até a CGI confirmar.

## Tomadas
| Data | Decisão | Quem | Fonte |
|---|---|---|---|
| 23/10/2026 | O Notion é a ferramenta oficial de gestão (tarefas e registo de atividades). O Trello do grupo fica para dúvidas, decisões e links. | CGI / reunião | Reunião de 23/10 |
| 05/11/2026 | Até 13/12 a prioridade é o relatório (requisitos funcionais e não funcionais, âmbito e dependências). Ainda não se programa. | CGI | [Reunião 05/11](reunioes/2026-11-05-reuniao-cgi.md) |
| 05/11/2026 | Os dados do Backend consomem-se por API, como caixa preta. Sem acesso direto à base de dados do Backend (anti-padrão). O módulo testa-se de forma independente com mocks. | CGI | Reunião 05/11 |
| 05/11/2026 | Se precisarmos de base de dados própria, a escolha é nossa. Evitar SQL se for leve (custos Azure). | CGI | Reunião 05/11 |
| 05/11/2026 | O fluxo do Risk (direto ou via Backend) é proposta nossa, com Backend e Risk; a CGI decide depois. Evitar chamadas redundantes e o Backend como "cérebro de tudo". | CGI | Reunião 05/11 |
| 05/11/2026 | Dúvidas por email para Mariana, Tiago e Ana; técnicas para Ana e Tiago; Mariana e orientadores em Cc. | CGI | Reunião 05/11 |
| 05/11/2026 | Meeting notes: assunto começa por "Meeting notes" antes do nome do TFC; enviadas à Mariana com os restantes em Cc. | CGI | Reunião 05/11 |
| 05/11/2026 | Nas comunicações o nosso grupo chama-se "Orbit Sizing". | Grupo | Conversa |
| 05/11/2026 | O seminário de 09/12 é em português se o público for da Lusófona; em inglês nas apresentações na CGI com convidados. | CGI | Reunião 05/11 |
| 05/11/2026 | Colaboração entre equipas ORBIT: contacto direto e proativo entre equipas; dependências identificadas cedo; meeting notes obrigatórias em qualquer reunião entre equipas, com dependências e bloqueios, enviadas às equipas envolvidas, à CGI e aos orientadores; ações com responsável e prazo; decisões que alterem âmbito, arquitetura ou compromissos validam-se com a CGI e os orientadores. | Mariana Sousa (CGI) | Email "TFC \| Projeto ORBIT \| Equipas", 05/11/2026 |
| 10/11/2026 | A reunião com toda a equipa ORBIT foi cancelada e substituída pelo email da Mariana. Consequência: as ações que dependiam dela (propor o fluxo do Risk com Backend e Risk, perguntar quem é o contacto de "assessments") fazem-se por contacto direto. | CGI | Grupo, 11/11/2026 |
| 11/11/2026 | Registo de atividade semanal (pedido do professor): documento único, só por dias (sem horas), a partir da atribuição do tema (a primeira entrada é 23/10). O Francisco acrescenta as suas entradas. | Grupo | Conversa, 11/11 |
| 11/11/2026 | O quadro Trello é do nosso grupo, criado por nós para nos organizarmos; não faz parte do trabalho da CGI. | Grupo | Conversa, 11/11 |
| 19/11/2026 | O Notion é a ferramenta oficial e tem de estar sempre disponível para a CGI. O Trello pode continuar como rascunho interno, mas o trabalho passa para o Notion, com páginas de riscos, dependências e restante informação. | CGI (Mariana, Ana) | [Reunião 19/11](reunioes/2026-11-19-reuniao-cgi.md) |
| 19/11/2026 | Notas das reuniões com outras equipas: enviar à equipa envolvida e à CGI (Cc), pedir à outra equipa que valide e insistir se não responder. | CGI (Mariana) | Reunião 19/11 |
| 19/11/2026 | Decisões técnicas com impacto noutras equipas (por exemplo, tipo de base de dados, quem comunica com quem) confirmam-se com a CGI antes de avançar. Pode adiantar-se algum trabalho, mas é preferível ter a confirmação. | CGI (Ana, Tiago) | Reunião 19/11 |
| 19/11/2026 | Contacto com as outras equipas: email com o que já identificámos, como agenda, e reunião em chamada. Perguntas cuja resposta é quase certa podem tratar-se como pressupostos até haver confirmação. | CGI | Reunião 19/11 |
| 19/11/2026 | Próxima reunião de acompanhamento com a CGI daqui a cerca de 15 dias (por volta de 04/12); dúvidas até lá por email. | CGI | Reunião 19/11 |
| 23/11/2026 | O Notion passa para um espaço novo (plano de estudante, blocos ilimitados), porque o espaço antigo atingiu o limite de blocos do plano gratuito. Página "Orbit Sizing TFC", com o template original da CGI. | Gonçalo | Conversa, 23/11 |
| 23/11/2026 | Permissões no Notion: o Francisco com "Acesso completo"; a CGI e os orientadores com "Pode editar". | Gonçalo | Conversa, 23/11 |
| 23/11/2026 | Estrutura do Notion (seguindo a página "Notion – TFC Project Management" do GitBook): base de tarefas com colunas extra Prioridade, Requisito e Evidência; US-01 a US-12 já na base, sem datas; estado do projeto escrito em palavras; páginas de riscos, dependências e reuniões e decisões. | Gonçalo | Conversa, 23/11 |
| 23/11/2026 | Responsáveis ("Assigned To") ficam vazios até repartirmos as tarefas. | Gonçalo | Conversa, 23/11 |
| 27/11/2026 | **Método de cálculo no relatório:** basta apresentar as opções (COCOMO, Erlang, regras) com critérios de escolha e uma opção provisória, dizendo que ainda precisa de testes de afinação. O Erlang defende-se se o AMS tiver componente de atendimento telefónico. O relatório é honesto sobre a fase: investigação que fundamenta a codificação posterior, com indicação de onde e quando entram os algoritmos. Tem de se justificar academicamente como se implementam os algoritmos. | José Brás (com Luís Sousa) | [Sessão 27/11](reunioes/2026-11-27-support-follow-up.md) |
| 27/11/2026 | **Contexto e compromissos no relatório:** escrever o que já sabemos, o que achamos que vamos conseguir e qual será a solução, como hipóteses e investigação, sem afirmações que possamos não atingir. Cuidado com o âmbito e com os compromissos. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Dependências sem resposta até à entrega:** escrevem-se como pressuposto (por exemplo, no cap. 5), indicando que aguardam confirmação dos respetivos grupos. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Cap. 3.3 (oportunidade de negócio):** pode mencionar-se o potencial de disponibilizar a solução às congéneres da CGI, com custo de licenciamento ou de uso. Venda externa ainda não foi pensada: não prometer. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Talent só se faz para o ano.** O Sizing não tem módulos que dependam dele; só depende dos outros grupos. Por confirmar com a CGI por escrito (regra de 19/11). | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Repositório do Sizing na organização ORBIT-TFC** (criado a 27/11). O fork na organização do DEISI não foi abordado. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Ambientes a considerar: Local, DEV e TEST.** O ambiente Azure já está criado; ainda não temos acessos. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Dados históricos: não existem.** Não foi dito explicitamente que se usa o dataset sintético do GitBook (`[ ]` confirmar). | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **"Assessments":** sobretudo o grupo de Avaliação de IA e guardrails, porque o Sizing terá componente de IA; o Risk também interage. O grupo Gerador de avaliações não pareceu ser o certo, mas não ficou explícito. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Só se codifica no ambiente da CGI, por privacidade de dados.** Ainda não temos computadores nem acessos; é a razão de não haver código nesta fase. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Prova de atividade no Git:** cada grupo faz commit com as datas das reuniões e das atividades, com print do email ou markdown com o texto. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Tamanho e anexos do relatório:** limite à volta de 50 a 55 páginas. No capítulo de requisitos entram só os mais importantes e o detalhe (critérios de aceitação, pré e pós-condições) vai para anexo. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Cronograma:** pré-preencher os marcos principais; até à 1.ª entrega mostrar as tarefas de levantamento de requisitos e preparação; depois decompor em user stories. | José Brás (com Luís Sousa) | Sessão 27/11 |
| 27/11/2026 | **Email ao José Brás** (o Gonçalo envia) a relembrar que partilhe a documentação sobre os algoritmos. | Gonçalo | Sessão 27/11 |
| 23/11/2026 | **Formato do relatório:** LaTeX no Overleaf (referências IEEE, índices automáticos, histórico de quem escreveu o quê). | Gonçalo | Conversa, 23/11 |
| 28/11/2026 | **NBQ:** prefere receber de nós a lista das unidades de informação do Sizing (as chaves dos `drivers`). Fluxo Backend → NBQ → Backend, sem chamada direta entre NBQ e Sizing. | NBQ / grupo | Resposta do NBQ, 28/11 |
| 28/11/2026 | **Método de cálculo por tipo de atividade AMS:** não há algoritmo imposto. Usar a página de fundamentos matemáticos do GitBook como ponto de partida, complementar com as fontes originais, justificar o método mais adequado por tipo de atividade e acrescentar à bibliografia as referências indicadas pelo orientador. | José Brás | Email do orientador, 28/11 |
| 28/11/2026 | **Repartição de tarefas (por agora):** Francisco nos capítulos 1 a 3 e no anexo de validação; Gonçalo nos capítulos 4 e 5 e no anexo de requisitos; os dois nos capítulos 7 e 9 e no Anexo C, com revisão cruzada. | Grupo | Relatório, secção 7.4 |
| 29/11/2026 | **Backend:** contrato conceptual `POST /api/v1/sizing/evaluate` com `serviceId` e `drivers` (pares chave–valor). O Sizing é dono do estado das suas operações: resposta síncrona se o cálculo for rápido e 202 com identificador e endereço de estado se for longo; `X-Request-Id` no cabeçalho e `errorCode` + `requestId` nos erros. Modo e formato de erro **por validar com a CGI**. | Backend (com o grupo) | Respostas do Backend, 29/11 |
| 29/11/2026 | **Risk via Backend por omissão:** o Backend envia os indicadores de risco no pedido ao Sizing; chamada direta ao Risk só como exceção; nunca acesso à base de dados do Risk. Confirmado pelo Risk a 30/11. | Backend / Risk | Respostas de 29/11 e 30/11 |
| 29/11/2026 | **Coorientador em Cc:** o Luís F. Sousa vai em simultâneo com o orientador em tudo o que é para a orientação. | Orientação | Feedback do orientador, 29/11 |
| 29/11/2026 | **Feedback do orientador ao relatório preliminar:** apreciação muito positiva; aplicar só as correções principais (modelação e organização) e o resto de forma progressiva, sem reformular o relatório. A análise económica passa a texto simples, sem fórmulas. | José Brás / grupo | Email do orientador, 29/11 |
| 01/12/2026 | **Knowledge:** o resumo de maturidade documental deve chegar ao Sizing via Backend (a confirmar com o Backend e a CGI). Um serviço não avaliado é tratado como dado ausente, nunca como zero (proposta nossa). | Knowledge / grupo | Resposta do Knowledge, 01/12 |
| 01/12/2026 | **Avaliação de IA:** só avalia a explicação, não o cálculo (determinístico). Vamos prever guardar, por execução da explicação, o input, o texto, a referência ao resultado usado, o modelo, a versão do prompt e um identificador (proposta nossa, por validar com o Backend e a CGI). | Avaliação de IA / grupo | Resposta de 01/12 |
| 01/12/2026 | **NBQ, dados em falta:** um dado está em falta quando se aplica ao serviço e ainda não há valor conhecido; zero é valor conhecido; um valor dado antes mantém-se; o NBQ envia ao Backend só os valores que mudaram. Mantemos "ausente, nunca zero". Formato por acordar com o Backend. | NBQ / grupo | Resposta do NBQ, 01/12 |
| 01/12/2026 | **Referências bibliográficas:** avançar sem ferramenta de gestão de referências por agora; rever depois da 1.ª entrega. | Grupo | Conversa, 01/12 |
| 02/12/2026 | **Cadência a partir de janeiro:** sem dailies; weeklies em algumas equipas (talvez duas por semana); reunião conjunta, formato a definir pela CGI. | CGI (Mariana Sousa) | [Reunião 02/12](reunioes/2026-12-02-reuniao-integracao.md) |
| 02/12/2026 | **Reuniões de integração entre grupos** levam "integração" no assunto. | CGI | Reunião 02/12 |
| 02/12/2026 | **Canais de comunicação:** até haver código, canais informais; a partir de janeiro, Teams CGI; com código, só canais oficiais. | CGI | Reunião 02/12 |
| 02/12/2026 | **Documento de dependências de todos os grupos**, pedido pela CGI; o Excel de unidades de informação do NBQ pode ser adaptado para isso. | CGI / NBQ | Reunião 02/12 |
| 02/12/2026 | **Frontend:** o painel de dimensionamento (RF09) mostra sempre pressupostos, fatores, confiança, versão do modelo e da configuração e identificador do pedido, sem recalcular valores; a explicação em linguagem natural é opcional; "não fornecido" e nunca zero; cenários lado a lado, identificados como simulações; estado da operação se o cálculo for assíncrono. Não pedem campos adicionais e esperam que o contrato com o Backend estabilize. | Frontend | Email de 02/12 |
| 03/12/2026 | **Um dado em falta não é representado por zero**, para não se confundir com um valor real. | Grupo (a CGI concordou) | [Reunião 03/12](reunioes/2026-12-03-reuniao-cgi.md) |
| 03/12/2026 | **Assinatura do contrato CGI remarcada** para 04/12, nos escritórios da CGI. | CGI | Reunião 03/12 |
| 11/12/2026 | **Sem fork na organização do DEISI**, porque temos NDA com a CGI. O repositório fica na ORBIT-TFC; mais tarde recebemos uma lista de pessoas a quem dar acesso. O NDA vai anexado à entrega e o relatório explica-o. | Professores do TFC | Indicação recebida a 11/12 |

## Pendentes (por decidir)
- Fluxo do Risk: via Backend por omissão (Backend e Risk de acordo); falta a CGI validar. Âmbito do Risk (riscos além da aplicação, incluindo recursos humanos): o Risk ainda o está a discutir com a CGI.
- Caminho da maturidade documental (Knowledge) via Backend: a confirmar com o Backend e a CGI; e não enviar valor por defeito quando o serviço não está avaliado.
- Caminho dos dados da explicação para a Avaliação de IA (API direta ou via Backend) e campos guardados por execução: a validar com o Backend e a CGI.
- Lista de chaves dos `drivers` (unidades de informação): primeira versão provisória enviada ao NBQ a 03/12, com o Backend em cópia; falta validar com a CGI.
- Campos do pedido e da resposta do Sizing, e se o pedido leva a informação completa ou identificadores: a definir com as equipas e apresentar à CGI.
- Como representar um dado em falta e um dado que não se aplica: vamos comparar as opções e apresentar uma.
- Campos do Risk a incluir no pedido ao Sizing: o Risk enviou um exemplo provisório a 03/12 e pede que digamos quais usamos.
- Documento de dependências de todos os grupos: formato, local e prazo por definir (pedido da CGI a 02/12).
- Saída do Talent: a confirmar com a CGI por escrito.
- Base de dados: manter PostgreSQL do starter kit ou usar outra solução mais leve.
- Método de cálculo: fórmulas, estatística ou ML. O formato no relatório está decidido (opções, critérios e opção provisória); falta escolher a opção provisória. O José Brás vai enviar documentação sobre algoritmos.
- Contrato síncrono ou assíncrono (`/api/v1/sizing/evaluate`), formato de erro e identificador de correlação (`X-Request-Id`, `requestId`): a validar com a CGI; e quem aprova alterações.
- Repartição de tarefas entre Gonçalo e Francisco (avaliação individual): aceite por agora para o relatório (ver tabela); falta preencher os responsáveis no Notion e combinar quem envia os emails e as meeting notes às outras equipas.
- Âmbito: só operação ou também transição e onboarding.
- Vídeo de 2 minutos da 1.ª entrega sem código: o que mostrar e onde alojar. Perguntámos à coordenação de TFC a 29/11; sem resposta até 02/12.
- Quando recebemos acessos e computadores no ambiente da CGI.
- Estrutura do relatório: Anexo A (Desenvolvimento) ou B (Ciência de Dados), e se o cap. 6 (testes) fica para a 2.ª entrega.
- Relatório: versão preliminar enviada ao orientador a 29/11, com feedback; falta combinar quando enviar a versão atualizada (antes da entrega de 13/12, aos dois orientadores em simultâneo).
- Confidencialidade e uso de IA: o que da CGI pode ir para o relatório, o vídeo público e ferramentas de IA.
- Formato das nossas meeting notes: acrescentar as secções "Dependências identificadas ou atualizadas" e "Bloqueios e questões pendentes", pedidas no email da Mariana.
