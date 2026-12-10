# Sessão "TFC ULHT - Support & Follow-up" – 27/11/2026

**Data e horário:** 27/11/2026, 16:00 – 19:00
**Participantes:** professores José Brás (orientador) e Luís Sousa; alunos dos TFC do ORBIT, incluindo Gonçalo Oliveira e Francisco Graça (Orbit Sizing). Restantes participantes: `[ ]`.

Registo interno feito a partir de três gravações parciais da sessão (começam a meio e a identificação de quem fala é pouco fiável). Foi o professor José Brás quem respondeu, com ajuda do Luís Sousa. Não são meeting notes para a CGI. Partes dirigidas a outras equipas não foram usadas.

## 1. Início da sessão: método de cálculo, relatório e cronograma
- **Método de cálculo:** o professor perguntou que cálculo usamos para chegar a um FTE a partir do número de tickets e das características. Respondemos que já vimos o COCOMO e outro método, mas ainda não há resposta da CGI sobre qual usar, por isso ainda não está no relatório de forma definitiva.
- **Algoritmos:** foi dado o exemplo do Erlang, específico para call centers; há outros e é preciso saber cruzá-los. O COCOMO depende da dimensão e da complexidade. Temos de **justificar academicamente** como implementamos os algoritmos para chegar ao tamanho final da equipa.
- **Documentação do professor:** o professor tinha recolhido informação sobre algoritmos para partilhar connosco e não chegou a enviá-la. **Ação:** o Gonçalo envia um email a relembrar (para o endereço da CGI e o da Lusófona).
- **Tamanho do relatório:** cerca de 50 a 55 páginas no máximo. O que for muito detalhado vai para **anexos**.
- **Requisitos:** no capítulo dos requisitos entram os mais importantes; o detalhe fica em anexo, com **critérios de aceitação, pré-condições e pós-condições** (modelo usado em Engenharia de Requisitos). É a informação de que depois precisamos para codificar e testar.
- **Cronograma:** pré-preencher os marcos principais. Até à 1.ª entrega mostram-se as tarefas de levantamento de requisitos e preparação; depois decompõe-se em user stories.

## 2. Perguntas do Gonçalo sobre o relatório
| Tema | O que foi dito |
|---|---|
| Cap. 3.3 (oportunidade de negócio) | Pode incluir-se. Há potencial de disponibilizar a solução internamente às congéneres da CGI, com custo de licenciamento ou de uso segundo os modelos da CGI. Venda externa ainda não foi pensada: não prometer. |
| Quão fechado tem de estar o método | Apresentar as opções com critérios de escolha e uma opção provisória, dizendo que ainda precisa de testes de afinação. O Erlang deve usar-se se o AMS tiver componente de atendimento telefónico. Ser honesto sobre a fase: investigação que fundamenta a codificação posterior; dizer onde os algoritmos entram e quando são invocados. |
| Quanto contexto pôr (júri que não conhece o ORBIT) | O que já sabemos, o que achamos que vamos conseguir e qual vai ser a solução, como hipóteses. Não afirmar o que possamos não atingir. Cuidado com o âmbito e com os compromissos. As secções vão sendo retrabalhadas. |
| Dependências sem resposta das outras equipas | Escrever como pressuposto (por exemplo, no cap. 5), indicando que aguardam confirmação. Levantar os bloqueios nas reuniões com a Mariana. |
| Talent | Só se faz para o ano. O Sizing não cria dependências a ninguém: só trabalha com o que os outros grupos derem. Por confirmar com a CGI por escrito. |
| Vídeo de 2 minutos sem código | Foi reconhecido que ainda não há código. Não foi dito o que mostrar no vídeo. |

## 3. Respostas às dúvidas do email de 23/11
| Dúvida | Resposta |
|---|---|
| Âmbito: só operação ou também transição e onboarding | Sem resposta. |
| Dados históricos | Não existem: para os haver teria de existir já uma ferramenta de sizing. Hoje o staffing é feito pelos diretores de cada projeto. Não foi dito explicitamente que se usa o dataset sintético do GitBook (`[ ]` confirmar). |
| "Assessments": grupo 7 ou 8? | Sobretudo o grupo de **Avaliação de IA e guardrails**, porque o Sizing terá componente de IA. O Risk também interage. O Gerador de avaliações não pareceu ser o certo, mas não ficou explícito. |
| Repositório | Fica na organização **ORBIT-TFC**. O fork na organização do DEISI (regulamento) não foi abordado. |
| Ambientes | **Local, DEV e TEST.** O ambiente Azure já está criado; ainda não temos acessos porque a CGI ainda não tem os nossos utilizadores. |

## 4. Porque ainda não há código
Só se pode codificar no **ambiente da CGI**, por privacidade de dados, e ainda não temos computadores nem acessos. É a razão de não haver código nesta fase. A data em que recebemos os acessos ainda não foi dita (`[ ]`). Para os próximos anos, a CGI quer antecipar o estágio para dar acessos logo no início.

## 5. Prova de atividade no Git
Cada grupo tem de ter no Git um commit com as **datas das reuniões e das atividades**, com a prova: print do email ou markdown com o texto. O Gonçalo explicou que ainda não tínhamos nada no GitHub mas tínhamos tudo registado (reuniões, trabalho, emails), e o professor ficou satisfeito. Este repositório foi criado no mesmo dia para guardar esses registos.

## 6. Exemplos dados para o dimensionamento
O dimensionamento de um serviço AMS depende de características que variam muito de pedido para pedido:
- Âmbito e complexidade do serviço (de um serviço completo com vários níveis de suporte a serviços mais pequenos).
- Setor do cliente (por exemplo, telecomunicações, banca, seguros, energia).
- Região do pedido (ferramentas ou software exclusivos de um país).
- Ferramentas e competências raras, que podem obrigar a ter uma só pessoa dedicada.
- Distribuição do esforço por competência: uma pessoa com várias competências não as cobre ao mesmo tempo, por isso pode ser preciso um perito dedicado a cada vertente.
- Risco ligado ao staffing: ferramentas raras aumentam a dificuldade, o custo e os atrasos para encontrar e reter os recursos. É a ligação ao Risk.
- A IA do Sizing pode ajudar a estimar a dificuldade de encontrar recursos com determinadas características.

Os exemplos concretos dados (clientes, ferramentas) podem ser confidenciais e não estão aqui; ficam só os fatores, de forma genérica. Ver [requisitos-sizing.md](../requisitos-sizing.md).

## 7. O que ficou por perguntar ou sem resposta
- O que mostrar no vídeo de 2 minutos.
- Fork do repositório na organização do DEISI e commits semanais.
- Estrutura do relatório: Anexo A ou B (assumimos o A) e se o cap. 6 (testes) fica para a 2.ª entrega.
- Como e quando o orientador valida o relatório (envio previsto até 04/12).
- Confidencialidade: o que da CGI pode ir para o relatório, o vídeo público e ferramentas de IA.
- Âmbito (operação ou também transição e onboarding).
- Que método de cálculo usar (o professor vai enviar documentação).

## 8. O que muda no nosso trabalho
- **Relatório:** tom de investigação e hipóteses, sem promessas; método de cálculo como opção provisória justificada academicamente; explicar que ainda não há código e porquê; detalhe dos requisitos em anexo (limite de 50 a 55 páginas).
- **Requisitos:** os exemplos dão candidatos a fatores de dimensionamento; para cada requisito importante preparar critérios de aceitação, pré e pós-condições.
- **Cronograma:** confirmar que o Notion mostra os marcos principais e as tarefas de levantamento de requisitos.
- **Dependências:** ver [dependencias.md](../dependencias.md).
- **Git:** repositório criado em ORBIT-TFC; os registos entram aqui como prova de atividade.
- **Email ao José Brás** a pedir a documentação sobre os algoritmos.
