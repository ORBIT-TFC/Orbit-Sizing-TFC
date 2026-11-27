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

## Pendentes (por decidir)
- Fluxo do Risk: direto ou via Backend (proposta nossa; contactar Backend e Risk).
- Base de dados: manter PostgreSQL do starter kit ou usar outra solução mais leve.
- Método de cálculo: fórmulas, estatística ou ML. O formato no relatório está decidido (opções, critérios e opção provisória); falta escolher a opção provisória. O José Brás vai enviar documentação sobre algoritmos.
- Contrato síncrono ou assíncrono (`/api/v1/sizing/evaluate`) e quem aprova alterações.
- Fork do repositório na organização do DEISI. O repositório principal fica em ORBIT-TFC; o regulamento exige commits regulares desde o início.
- Repartição de tarefas entre Gonçalo e Francisco (avaliação individual), incluindo quem envia os emails e as meeting notes às outras equipas.
- Âmbito: só operação ou também transição e onboarding.
- Vídeo de 2 minutos da 1.ª entrega sem código: o que mostrar e onde alojar.
- Quando recebemos acessos e computadores no ambiente da CGI.
- Estrutura do relatório: Anexo A (Desenvolvimento) ou B (Ciência de Dados), e se o cap. 6 (testes) fica para a 2.ª entrega.
- Validação do relatório pelo orientador: como e quando (envio até 04/12).
- Confidencialidade e uso de IA: o que da CGI pode ir para o relatório, o vídeo público e ferramentas de IA.
- Formato do relatório: LaTeX no Overleaf (preferido pelo regulamento) ou LibreOffice com o modelo do Moodle.
- Formato das nossas meeting notes: acrescentar as secções "Dependências identificadas ou atualizadas" e "Bloqueios e questões pendentes", pedidas no email da Mariana.
