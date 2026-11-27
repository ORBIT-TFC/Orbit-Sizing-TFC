# Dependências do módulo Sizing

"Inferido" quer dizer deduzido do GitBook do ORBIT, não confirmado pela CGI. As dependências por esclarecer resolvem-se por contacto direto entre equipas ou por email à CGI. Os contactos de cada equipa não estão neste repositório.

**Atualização de 27/11/2026** (sessão com os professores José Brás e Luís Sousa, ver [notas](reunioes/2026-11-27-support-follow-up.md)):
- O Talent só se faz para o ano (por confirmar com a CGI por escrito). Se se confirmar, ninguém depende do Sizing este ano: o Sizing só depende de outros grupos (Backend, Risk, NBQ, Knowledge e, se aplicável, Avaliação de IA).
- "Assessments" aponta sobretudo para o grupo de Avaliação de IA e guardrails, porque o Sizing terá componente de IA; o Risk também interage. O Gerador de avaliações não pareceu ser o certo, mas não ficou explícito.
- O que não tiver resposta das outras equipas até à entrega escreve-se como pressuposto, a aguardar confirmação do respetivo grupo.

| Módulo | Relação com o Sizing | Estado / notas |
|---|---|---|
| Backend | O Sizing recebe e devolve tudo via Backend (a matriz de contratos não tem Frontend↔Sizing). Dados por API como caixa preta. | Regra inferida do GitBook; consistente com o que a CGI disse a 05/11. Por contactar. |
| Risk | O Sizing consome indicadores de risco (FR-08, US-08). Ferramentas ou competências raras implicam alto risco de não conseguir os recursos, com custo e atrasos: é a ligação ao dimensionamento. | Fluxo (direto ou via Backend) por propor por nós, com Backend e Risk. Por contactar. |
| NBQ | O Sizing deve dizer ao NBQ que perguntas fazer conforme a tipologia de projeto. | Dito na reunião; o GitBook não define fluxo direto NBQ→Sizing (ambos consomem o Backend). Por contactar. |
| Talent | Saiu este ano (dito a 27/11, por confirmar com a CGI por escrito). Antes, consumia o Sizing e esperava um `TeamRequirement` (teamRequirementId, serviceId, requiredStartDate, roles com fte/mandatorySkills, constraints); o Sizing devolve `teamRecommendationId` + `profiles` (profile, fte). | Se se confirmar, não é preciso contactar este grupo nem resolver a discrepância de contratos este ano. No relatório, tratar o contrato com o Talent como trabalho futuro. |
| Knowledge | Maturidade documental como fator (FR-09, US-09; opcional). | Por contactar. |
| Avaliação de IA e guardrails | US-12: identificar execuções de explicações (FR-11, opcional). Dito a 27/11: é o grupo a contactar sobre "assessments", porque o Sizing terá componente de IA e os guardrails verificam o comportamento da IA. | Por contactar (agenda por email, depois chamada). |
| Gerador de avaliações | "Assessments" foi mencionado a 05/11 como contacto necessário. A 27/11 pareceu não ser este grupo. | Provavelmente sem relação direta; confirmar antes de descartar. |
| Frontend | Sem contrato direto com o Sizing no GitBook. | Regra inferida. |
| Chatbot | Sem relação identificada. | — |

## Notas
- Dependências internas do Sizing (nas user stories): Sizing Model, Scenario Model, Model Config, LLM.
- Ambientes a considerar (27/11): Local, DEV e TEST. O ambiente Azure já está criado; ainda não temos acessos. Só se codifica no ambiente da CGI.
- Starter kit do Sizing no GitBook: Python, FastAPI e PostgreSQL, "pendente de validação".
- Regra da CGI (email de 05/11): as dependências devem ser identificadas cedo e alinhadas diretamente entre as equipas; cada reunião entre equipas gera meeting notes com uma secção de "dependências identificadas ou atualizadas".
- A reunião "TFC | Integração Projeto ORBIT", convocada pela CGI a 26/11, pode esclarecer contratos e fluxos entre equipas; registar aqui o que sair dela.
