# Orbit Sizing TFC

**ORBIT – Intelligent Sizing & Team Recommendation Engine**
Trabalho Final de Curso 2026/27, Engenharia Informática, Universidade Lusófona, em colaboração com a CGI.

| | |
|---|---|
| Grupo | Orbit Sizing |
| Alunos | Gonçalo Oliveira (a22407799) e Francisco Graça (a22409338) |
| Projeto | ORBIT (vários TFC que se articulam entre si: Backend, Risk, NBQ, Knowledge, Frontend, entre outros) |
| Módulo | Sizing: estimar a dimensão e a composição de equipas (FTE e perfis) para serviços AMS |
| Orientação | José Brás (com Luís Sousa), Universidade Lusófona e CGI |
| Gestão do trabalho | Notion (página "Orbit Sizing TFC"), como decidido com a CGI |

## Estado atual (11/12/2026)

A **1.ª entrega intercalar foi submetida a 11/12/2026** (prazo: 13/12), com o relatório e, nele, o link do [vídeo da 1.ª entrega](https://youtu.be/1Ja2qTtpXfI) e deste repositório. Como temos um acordo de confidencialidade (NDA) com a CGI, os professores indicaram (11/12) que não fazemos o fork na organização do DEISI: o repositório fica aqui, na ORBIT-TFC, e mais tarde daremos acesso às pessoas de uma lista que nos vão entregar. O NDA segue anexado à entrega. Enviámos o relatório à orientação a 29/11 e, com o feedback aplicado, a 04/12. Contactámos as equipas de que dependemos (Backend, Risk, NBQ, Knowledge e Avaliação de IA) e as cinco responderam; ainda não há contratos fechados entre módulos, por isso o que escrevemos sobre elas é pressuposto, assinalado como provisório. A 03/12 reunimos com a CGI: ficou decidido que um dado em falta não é representado por zero e vamos apresentar propostas para os campos do pedido e da resposta, os dados em falta, a stack e a base de dados. A apresentação de 5 minutos na Lusófona foi feita a 09/12. Ainda **não há código**: só se pode codificar no ambiente da CGI, por razões de privacidade de dados, e ainda não temos computadores nem acessos a esse ambiente. Quando os tivermos, o código fica neste repositório.

Este repositório reúne, para já, o registo do trabalho feito:

| O quê | Onde |
|---|---|
| O que fizemos em cada semana, com datas e evidências | [docs/registo-atividades-semanal.md](docs/registo-atividades-semanal.md) |
| Reuniões (notas e resumos) | [docs/reunioes/](docs/reunioes/) |
| Decisões tomadas e por tomar | [docs/decisoes.md](docs/decisoes.md) |
| Dependências com os outros módulos do ORBIT | [docs/dependencias.md](docs/dependencias.md) |
| Requisitos do Sizing (funcionais e user stories) | [docs/requisitos-sizing.md](docs/requisitos-sizing.md) |
| Datas e prazos | [docs/calendario.md](docs/calendario.md) |
| Vídeo da 1.ª entrega intercalar (YouTube) | [https://youtu.be/1Ja2qTtpXfI](https://youtu.be/1Ja2qTtpXfI) |
| Respostas do Francisco às perguntas para a próxima reunião com a CGI | [docs/respostas-perguntas-cgi-francisco.docx](docs/respostas-perguntas-cgi-francisco.docx) |
| PowerPoint da apresentação de 09/12 | [docs/apresentacao-tfc-2026-12-09.pptx](docs/apresentacao-tfc-2026-12-09.pptx) |
| Resumo do uso de ferramentas de IA (Anexo E do regulamento) | [docs/registo-uso-ia.md](docs/registo-uso-ia.md) |

## Reuniões registadas

| Data | Reunião |
|---|---|
| 23/10/2026 | 1.ª reunião com a CGI (apresentação) |
| 05/11/2026 | Reunião de trabalho com a CGI (com o orientador) |
| 19/11/2026 | Reunião de acompanhamento com a CGI |
| 27/11/2026 | Sessão "TFC ULHT - Support & Follow-up" com os professores José Brás e Luís Sousa |
| 02/12/2026 | Reunião de integração ORBIT, com a CGI, a orientação e todas as equipas |
| 03/12/2026 | Reunião com a CGI (alinhamentos com as outras equipas e perguntas técnicas) |

## Convenções

- Texto em português de Portugal.
- Os ficheiros de documentação estão em Markdown, para ficarem no controlo de versões.
- Onde não temos a informação, escrevemos `[ ]` em vez de a inventar.
- Os commits descrevem o que foi acrescentado e porquê. A data de cada commit é a do dia em que o ficheiro foi acrescentado ao repositório; as datas das atividades estão nos registos.
- Algumas notas e rascunhos foram feitos com apoio de IA (Claude), revistos por nós. O resumo está em [docs/registo-uso-ia.md](docs/registo-uso-ia.md).
- Não pomos aqui dados pessoais de outras equipas nem informação confidencial da CGI.
