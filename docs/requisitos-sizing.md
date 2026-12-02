# Requisitos do Sizing (GitBook v1.3, módulo ORBIT Sizing)

Atualizado a 02/12/2026 para o GitBook v1.3: **15 requisitos funcionais (FR-01 a FR-15), 6 não funcionais (NFR-01 a NFR-06) e 14 user stories (US-01 a US-14)**. Antes estava na versão de 05/11 (12 FR e 12 US). A fonte de verdade é o GitBook; o relatório tem os mesmos requisitos com pré-condições, pós-condições, critérios de aceitação e matriz de rastreio.

Somos nós que os mantemos e refinamos (critérios de aceitação, matriz de rastreio) para o capítulo de Engenharia do relatório. Podem mudar: tratamos alterações como proposta à CGI. O GitBook não define épicos; **o relatório propõe agrupar as user stories num épico e cinco *features*** (proposta nossa, por validar). Falta ainda acrescentar tipologias de projeto, NBQ, custo e horas (ver reunião de 05/11).

## Requisitos funcionais
| ID | Requisito | Prioridade | US |
|---|---|---|---|
| FR-01 | Receção de dados de entrada | Must | US-01 |
| FR-02 | Estimativa de capacidade | Must | US-01 |
| FR-03 | Recomendação de perfis de equipa e FTE | Must | US-04 |
| FR-04 | Fatores de dimensionamento | Must | US-02 |
| FR-05 | Pressupostos explícitos | Must | US-03 |
| FR-06 | Indicador de confiança | Should | US-05 |
| FR-07 | Comparação de pelo menos dois cenários | Should | US-06 |
| FR-08 | Suporte a dados de risco | Should | US-08 |
| FR-09 | Maturidade da documentação como fator | Could | US-09 |
| FR-10 | Versionamento do modelo e da configuração | Must | US-07, US-10 |
| FR-11 | Explicação em linguagem natural (sem alterar resultados numéricos) | Could | US-11, US-12 |
| FR-12 | API REST versionada | Must | sem US própria (ligação ao US-01 é inferência nossa) |
| FR-13 | Estimativa de capacidade ajustada por IA (cenários S0 a S3) | Must | US-13, US-14 |
| FR-14 | Separação de capacidade humana e de agentes | Must | US-13, US-14 |
| FR-15 | Análise de sensibilidade da produtividade de IA | Should | US-14 |

Novos na v1.3: FR-13 a FR-15, NFR-06, US-13 e US-14 (IA). O GitBook usa prioridades MoSCoW (Must, Should, Could).

## Requisitos não funcionais
| ID | Requisito | Tipo; prioridade |
|---|---|---|
| NFR-01 | Reprodutibilidade dos resultados (mesmo input e versão do modelo dão o mesmo resultado; testes de regressão) | Não funcional; Must |
| NFR-02 | Núcleo de cálculo determinístico (o cálculo numérico não pode depender só de um LLM) | Restrição; Must |
| NFR-03 | Explicabilidade (inputs, fatores e pressupostos auditáveis) | Não funcional; Must |
| NFR-04 | Testes automáticos (unitários, de modelo e de API; cenários de referência em CI) | Não funcional; Must |
| NFR-05 | Contentorização OCI (Rancher Desktop preferido, sem Docker Desktop) | Restrição; Should |
| NFR-06 | Fronteira de simulação segura (sem execução de agentes em produção nem acesso a sistemas externos de clientes) | Restrição; Must |

## User stories
| ID | História | Persona | Prioridade | FR |
|---|---|---|---|---|
| US-01 | Estimativa de dimensionamento | Gestor de serviço | Must | FR-01, FR-02 |
| US-02 | Ver os fatores de dimensionamento | Gestor de serviço | Must | FR-04 |
| US-03 | Ver os pressupostos | Gestor de serviço | Must | FR-05 |
| US-04 | Ver perfis de equipa e FTE | Gestor de serviço | Must | FR-03 |
| US-05 | Ver confiança e incerteza | Decisor | Should | FR-06 |
| US-06 | Comparar cenários | Decisor | Should | FR-07 |
| US-07 | Configurar parâmetros do modelo | Sizing Analyst | Should | FR-10 |
| US-08 | Usar indicadores de risco | Sizing Engine | Should | FR-08 |
| US-09 | Usar a maturidade da documentação | Sizing Engine | Could | FR-09 |
| US-10 | Identificar versões para reproduzir resultados | Auditor | Must | FR-10, NFR-01 |
| US-11 | Explicação legível da recomendação | Decisor | Could | FR-11 |
| US-12 | Identificar execuções das explicações | Avaliação de IA | Should | FR-11 |
| US-13 | Comparar cenários tradicional, assistido por IA, com agentes e híbrido | Gestor de serviço | Must | FR-13, FR-14, NFR-06 |
| US-14 | Versionar e avaliar elegibilidade, produtividade, sobrecarga e taxas de exceção | Sizing Analyst | Must | FR-13, FR-14, FR-15, NFR-01, NFR-03 |

Dependências por user story (GitBook de 05/11, ainda válidas para US-01 a US-12): US-01 Backend; US-02 a US-05 Sizing Model; US-06 Scenario Model; US-07 e US-10 Model Config; US-08 Risk; US-09 Knowledge; US-11 LLM; US-12 AI Evaluation.

## Matriz de rastreio (o que o relatório propõe)
O GitBook só dá exemplos genéricos de casos de teste. Os identificadores de teste por requisito que usamos na matriz do relatório são propostas nossas, não do GitBook. Os componentes previstos seguem o starter kit do ORBIT (ainda "Planned"). Os casos de uso, o modelo de dados e o diagrama de classes conceptual do relatório também são propostas nossas, por validar com o orientador e a CGI.

## Acrescentos prováveis (reunião de 05/11, por confirmar)
- Tipologias de projeto AMS como dado de entrada (a CGI não nos deu uma classificação).
- Mais de um algoritmo (por exemplo, Erlang para atendimento telefónico).
- Output principal FTE; depois horas, perfis e custo.
- Interface com o NBQ (indicar a informação de que o Sizing precisa): o NBQ propôs a 28/11 o fluxo Backend → NBQ → Backend, com a lista das chaves dos `drivers` definida por nós.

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
