# Reunião de trabalho com a CGI – 05/11/2026 (Orbit Sizing)

**Data e horário:** 05/11/2026, 12:00 – 12:30
**Participantes:** CGI (Mariana Sousa, Ana David, Tiago Martins), José Brás (orientador), Francisco Graça e Gonçalo Oliveira (Orbit Sizing). O Luís F. Sousa não esteve, mas recebeu as notas em Cc.

Estas são as meeting notes preparadas pelo grupo e enviadas à Mariana Sousa (o texto do email enviado teve algumas alterações do Gonçalo). Os prazos das ações do Orbit Sizing são propostas nossas, não foram ditas pela CGI. Atualizado a 11/11 com a informação de que a reunião de 10/11 foi cancelada.

**Assunto do email:** Meeting notes – ORBIT – Intelligent Sizing & Team Recommendation Engine – Reunião de 05/11/2026

## Principais temas
1. **Dependências entre módulos:** o Sizing precisa de contacto com Backend, Risk, NBQ, "assessments" e Knowledge; o Talent depende do Sizing. O fluxo do Risk (direto ou via Backend) é proposta nossa, com Backend e Risk; a CGI decide depois.
2. **Dados e arquitetura:** sem acesso direto à base de dados do Backend (anti-padrão); dados por API como caixa preta; testes independentes com mocks; base de dados própria à nossa escolha, evitando SQL se for leve (custos Azure).
3. **Output e método:** o output principal é o FTE (depois horas, perfis e custo); dados de entrada de muitas tipologias; método ainda por definir; investigar COCOMO e fórmulas de Erlang; a Ana David apoia a implementação; o Sizing deve indicar ao NBQ que perguntas fazer por tipologia.
4. **Relatório e seminário:** a prioridade até 13/12 é o relatório (requisitos funcionais e não funcionais, âmbito, dependências), sem programar; seminário a 09/12 às 18:30; MVP e protótipos mais tarde; cada elemento apresenta o seu trabalho.
5. **Comunicação:** dúvidas por email para Mariana, Tiago e Ana; as técnicas para Ana e Tiago; Mariana e orientadores em Cc.

## Decisões
- Prioridade até 13/12: o relatório; não se programa nesta fase.
- Dados do Backend consumidos por API (caixa preta), com mocks para testes independentes.

## Ações
| Ação | Responsável | Prazo |
|---|---|---|
| Marcar reunião com toda a equipa ORBIT e enviar email com nomes e contactos | Mariana Sousa | Semana de 09/11 (reunião a 10/11). Atualização de 11/11: reunião cancelada; o email com nomes e contactos chegou a 05/11 |
| Levantar requisitos funcionais e não funcionais, âmbito e dependências | Orbit Sizing | Rascunho ao orientador até 04/12; entrega 13/12 |
| Reunir com Backend e Risk para propor o fluxo de informação | Orbit Sizing | Após a reunião de 10/11. Atualização de 11/11: sem reunião; contacto direto |
| Investigar COCOMO e Erlang para o rascunho do relatório | Orbit Sizing | Até 04/12 |
| Preparar o seminário | Orbit Sizing | Até 09/12 |

**Ações de seguimento do Orbit Sizing**
- Rever os FR e as US do GitBook e acrescentar o que falta (tipologias, NBQ, custo e horas), até 04/12.
- Proposta de fluxo do Risk (direto ou via Backend).
- Atualizar o mapa de dependências (incluindo NBQ e Talent): feito a 11/11.
- Rever a escolha de base de dados, até 04/12.

## Questões em aberto (a levar por email, porque a reunião de 10/11 foi cancelada)
- O Sizing cobre só a operação ou também a transição e o onboarding?
- Método de cálculo (fórmulas, estatística ou ML) e lista final de dados de entrada.
- Dados históricos reais para calibrar, ou dataset sintético; como validamos a estimativa.
- Que dados da CGI podem ser usados em ferramentas de IA externas.
- Formato do contrato com o Talent (`TeamRequirement`) versus o do Sizing (`profiles`).
- Nomes dos ambientes (Local/Integration/Demo no GitBook; DEV/TEST no plano de infraestrutura).
- Se há coorientador e a frequência e o formato das reuniões de acompanhamento.
- Linguagem e framework da API e contacto do IT para os ambientes.
- "Assessments" (palavra usada na reunião): a que grupo se refere (Gerador de avaliações ou Avaliação de IA e guardrails)?

Nota: quase todas estas questões foram respondidas depois, na sessão de 27/11 (ver [notas de 27/11](2026-11-27-support-follow-up.md)).

## Contexto e implicações
- Calendário: 10/11 reunião ORBIT (cancelada), 04/12 relatório ao orientador, 09/12 seminário (18:30), 13/12 entrega.
- Avaliação individual: repartir o trabalho para cada um ter partes suas.
- Requisitos prováveis a acrescentar: tipologias de projeto, mais de um algoritmo (por exemplo, Erlang para atendimento telefónico), horas e custo como outputs, interface com o NBQ.
- Pesquisa sugerida: COCOMO (visto em aula), Erlang C, outros modelos de dimensionamento (turnos, filas, SLA).
