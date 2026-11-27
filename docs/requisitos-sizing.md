# Requisitos do Sizing (fornecidos no GitBook do ORBIT, módulo Sizing)

Somos nós que os mantemos e refinamos (critérios de aceitação, matriz de rastreio) para o capítulo de Engenharia do relatório. Podem mudar: tratamos alterações como proposta à CGI. Não há épicos definidos. Os requisitos não funcionais NFR-01 a NFR-05 existem no GitBook e estão resumidos no fim.

## Requisitos funcionais
| ID | Requisito | Prioridade | Critério | US |
|---|---|---|---|---|
| FR-01 | Receção de dados de entrada | Alta/Must | API aceita entrada válida | US-01 |
| FR-02 | Estimativa de capacidade | Alta/Must | devolve estimativa numérica | US-01 |
| FR-03 | Recomendação de perfis de equipa e FTE | Alta/Must | composição estruturada | US-04 |
| FR-04 | Fatores de dimensionamento | Alta/Must | fatores e valores listados | US-02 |
| FR-05 | Pressupostos explícitos | Alta/Must | pressupostos incluídos e revisíveis | US-03 |
| FR-06 | Indicador de confiança | Média/Should | metadados de confiança | US-05 |
| FR-07 | Comparação de ≥2 cenários | Média/Should | dois cenários executados e comparados | US-06 |
| FR-08 | Suporte a dados de risco | Média/Should | risco influencia resultado por regras documentadas | US-08 |
| FR-09 | Maturidade da documentação | Baixa/Could | maturidade usada como fator | US-09 |
| FR-10 | Versionamento do modelo | Alta/Must | resultado inclui versão do modelo/configuração | US-07, US-10 |
| FR-11 | Explicação em linguagem natural | Baixa/Could | não altera resultados numéricos | US-11, US-12 |
| FR-12 | API REST versionada | Alta/Must | API documentada e chamável | sem US própria (inferência nossa) |

## User stories
| ID | História | Persona | Prioridade | FR | Dependência |
|---|---|---|---|---|---|
| US-01 | Estimativa de dimensionamento | Gestor de Serviço | Alta/Must | FR-01, FR-02 | Backend |
| US-02 | Ver fatores de dimensionamento | Gestor de Serviço | Alta/Must | FR-04 | Sizing Model |
| US-03 | Ver pressupostos | Gestor de Serviço | Alta/Must | FR-05 | Sizing Model |
| US-04 | Ver perfis de equipa e FTE | Gestor de Serviço | Alta/Must | FR-03 | Sizing Model |
| US-05 | Ver confiança/incerteza | Decisor | Média/Should | FR-06 | Sizing Model |
| US-06 | Comparar cenários | Decisor | Média/Should | FR-07 | Scenario Model |
| US-07 | Configurar parâmetros do modelo | Analista de Dimensionamento | Média/Should | FR-10 | Model Config |
| US-08 | Consumir indicadores de risco | Motor de Dimensionamento | Média/Should | FR-08 | Risk |
| US-09 | Consumir maturidade documental | Motor de Dimensionamento | Baixa/Could | FR-09 | Knowledge |
| US-10 | Identificar versões para reproduzir resultados | Auditor | Alta/Must | FR-10, NFR-01 | Model Config |
| US-11 | Explicação legível da recomendação | Decisor | Baixa/Could | FR-11 | LLM |
| US-12 | Identificar execuções de explicações | Avaliação de IA | Média/Should | FR-11 | AI Evaluation |

## Requisitos não funcionais (resumo)
- **NFR-01 Reprodutibilidade:** o mesmo input e a mesma versão do modelo dão o mesmo resultado; testes de regressão.
- **NFR-02 Núcleo determinístico:** restrição; o cálculo numérico não pode depender só de um LLM.
- **NFR-03 Explicabilidade:** inputs, fatores e pressupostos auditáveis.
- **NFR-04 Testes automáticos:** unitários, de modelo e de API; cenários de referência em CI.
- **NFR-05 Contentorização:** restrição, prioridade média; correr em Docker.

## Acrescentos prováveis (reunião de 05/11, por confirmar)
- Tipologias de projeto AMS como dado de entrada.
- Mais de um algoritmo (por exemplo, Erlang para atendimento telefónico).
- Output principal FTE; depois horas, perfis e custo.
- Interface com o NBQ (indicar perguntas por tipologia).

## Candidatos a fatores de dimensionamento (sessão de 27/11, por confirmar e por validar com a CGI)
Exemplos dados pelos professores sobre o que faz variar o dimensionamento de um serviço AMS. São ideias para FR-04 (fatores), FR-08 (risco) e FR-03 (perfis e FTE), não requisitos aprovados. Detalhe em [notas de 27/11](reunioes/2026-11-27-support-follow-up.md).
- Âmbito e complexidade do serviço.
- Setor do cliente (por exemplo, telecomunicações, banca, seguros, energia).
- Região do pedido.
- Ferramentas e competências raras (podem exigir uma pessoa dedicada).
- Distribuição do esforço por competência (um perito dedicado a cada vertente, em vez de uma pessoa a cobrir tudo).
- Dificuldade, tempo e custo de encontrar, trazer e reter recursos (ligação ao Risk).
- Os exemplos concretos podem ser confidenciais: usar só de forma genérica até a CGI confirmar.

## Nota sobre o relatório
O detalhe dos requisitos (critérios de aceitação, pré e pós-condições, matriz de rastreio) vai para anexo do relatório, como combinado a 27/11. No capítulo de Engenharia entram só os mais importantes.
