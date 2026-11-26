# Testes com usuários do MVP Retena — resultados consolidados

> Gerado por `consolidar_testes.py` em 26/11/2026 13:59 a partir de 3 ficha(s)/linha(s) de planilha. Só sessões com data e consentimento registrados entram. Campos não informados aparecem como "—".

## Resultados dos testes com usuários

**Método.** 3 sessões moderadas com participantes recrutados pela equipe, no período de 24/11 a 25/11, em formato Meet / presencial, sobre o MVP local (Oracle AI Database + OML), seguindo `02_Testes_Usuarios/protocolo_teste_mvp.md`: seis tarefas observáveis (fila, painel do aluno, registro no Oracle, filtros, diretoria), SUS e três perguntas de valor. Participantes pseudonimizados (P1, P2…); nomes e contatos não constam dos arquivos. Dados brutos: `consolidacao_testes.xlsx` e fichas `P*_ficha.md`; relatório completo: `resultados_testes.md`.

| Participante | Papel | Tipo de IES | Tempo na função | Familiaridade com dashboards | Tarefas T1–T6 concluídas | SUS |
|---|---|---|---|---|---|---|
| P1 | coordenação de permanência | privada com fins | > 5 anos | baixa | 6/6 | 80 |
| P2 | tutoria | privada com fins | > 5 anos | baixa | 6/6 | 90 |
| P3 | outro: Acadêmica de Psicologia | privada com fins | 2–5 anos | baixa | 6/6 | 90 |

**Perfil da amostra.** Só P1 está no núcleo do público-alvo: coordenação de permanência em IES privada, há mais de 5 anos na função, com cerca de 200 alunos sob responsabilidade. P2 atua em tutoria há mais de 5 anos, mas a ficha registra alunos de 2 a 10 anos (educação básica, não EAD superior). P3 é estudante de Psicologia e trouxe a visão de quem é aluno, não de quem opera a fila. As três sessões são reais e seguiram o mesmo roteiro. Ainda assim, o requisito de "3 usuários do público-alvo" fica atendido **em parte**. Os números de P2 e P3 indicam usabilidade para quem tem pouca familiaridade com painéis (as três pessoas declararam familiaridade baixa); não validam o mercado. As fichas de P2 e P3 não registram o tempo por tarefa nem o moderador.

| Tarefa | Meta | Sucesso (sozinho + com dica) | Sozinho | Tempo médio (s) / alvo | Erros médios | Principal dificuldade observada |
|---|---|---|---|---|---|---|
| T1 Quem chamar primeiro | 80% | 3/3 (100%) | 67% | 30 (1 de 3) / 60 | — | P1: Demorou para entender que era para procurar na aba Coordenação |
| T2 Entender o risco / "e se" | 60% | 3/3 (100%) | 100% | 40 (1 de 3) / 120 | — | — |
| T3 Registrar resultado no Oracle | 80% | 3/3 (100%) | 100% | 60 (1 de 3) / 150 | — | — |
| T4 Filtros e grupos | 60% | 3/3 (100%) | 67% | 220 (1 de 3) / 90 | — | P1: Demorou para entender que os alunos "Resgate" são os inativos a mais de 60 dias |
| T5 Receita, ticket e meta | 60% | 3/3 (100%) | 100% | 100 (1 de 3) / 120 | — | — |
| T6 Risco por fase | 60% | 3/3 (100%) | 67% | 110 (1 de 3) / 60 | — | P1: Ficou preso Scrollando a tabela de situação dos alunos e demorou para encontrar as informações de risco por Fase |

Tempo entre parênteses: só parte das sessões teve a tarefa cronometrada (nas demais a ficha não registra tempo); a média vale apenas para as cronometradas.

**Satisfação e valor.** SUS médio **86,7** (3 respostas; referência de mercado: 68). "Isso resolveria seu problema?": 3 sim (de 3). "A instituição pagaria?": 2 sim, 1 talvez (de 3). NPS informado por 3 pessoa(s): 10, 9, 9 (amostra pequena demais para um NPS agregado).

**Feedback (falas literais, anotadas pelo observador).**

- P1: "Trabalhei muitos anos no financeiro de outra IES e isso ajudaria muito."
- P2: "Muito diferente de qualquer ferramenta…; não conheço…"
- P3: "Grande parte do motivo da desistência de alunos nas universidades está relacionada à saúde mental e física. É necessário olhar para isso também."

**Dificuldades encontradas e ajustes.**

| ID | Tela | Dificuldade observada | Severidade (1–4) | Participantes | Ajuste | Status |
|---|---|---|---|---|---|---|
| PB01 | Coordenação e Diretoria | Familiaridade muito baixa com painéis e dashboards; sugeriu explicar como usar a plataforma (ficha P1) | 4 | P1 | Guia "Como usar esta tela" por aba: abre na 1ª visita e pelo botão no topo | Feito |
| PB04 | Coordenação e Diretoria | Rolou a tabela da fila procurando o risco por fase; as duas barras de rolagem (página e tabela) confundiram (ficha P1) | 4 | P1 | Uma rolagem só (cabeçalho da tabela fixo); risco por fase logo abaixo dos indicadores da Diretoria; filtro "Fase do curso" na fila | Feito |
| PB03 | Coordenação | Demorou para entender o que são os alunos do grupo "Resgate" (ficha P1, 220 s para alvo de 90 s) | 2 | P1 | Legenda fixa dos 4 grupos acima da fila (Resgate = risco alto e mais de 30 dias sem acessar) | Feito |
| PB02 | Coordenação | Demorou para entender que era para procurar na aba Coordenação (ficha P1) | 1 | P1 | Guia da Coordenação abre ao entrar: "comece pelo nº 1, grupo Agir agora" | Feito |
| PB05 | Painel offline (análise completa) | Termos técnicos confusos, como "Importância por permutação" (ficha P2) | 1 | P2 | Título em linguagem simples ("Quais sinais mais pesam no modelo") e explicação da técnica no subtítulo | Feito |
| PB06 | Coordenação | Diferença entre "Tendência" e "Probabilidade" na fila não ficou clara (relatado pelo participante na ficha P3; o observador não classificou severidade) | — | P3 | Legenda da fila e guia explicam que Risco 21 dias = probabilidade e que a tendência de uso é só um dos motivos (2 últimas semanas × 2 anteriores) | Feito |

Severidade: 1 cosmético · 2 menor · 3 grave · 4 impeditivo.

## O MVP resolve o problema?

**Evidência técnica (real, anterior aos testes):** o sinal existe e é forte (AUC 0,95 em teste temporal; 85% dos casos da faixa alta ficaram de fato 21 dias inativos no teste, contra 5% na faixa baixa) e o ciclo fila → contato → resultado → receita funciona de ponta a ponta no banco.

**Evidência com usuários (seção 2.3), contra os critérios definidos antes dos testes:**

| Critério | Meta | Resultado | Atendido? |
|---|---|---|---|
| Sucesso em T1 e T3 (fluxo crítico) | ≥ 80% | T1 100% · T3 100% | Sim |
| Nenhuma tarefa (T1–T6) abaixo de | 60% | menor taxa 100% | Sim |
| SUS médio | ≥ 68 | 86,7 (3 respostas) | Sim |
| Problemas severidade 4 sem ajuste | 0 | 0 | Sim |
| V1 "sim" ou "em parte" | maioria | 3 de 3 | Sim |

**Leitura dos números:** critérios atendidos nos números, mas só 1 de 3 participantes está no núcleo do público-alvo (ver perfil da amostra). Amostra pequena: os resultados indicam direção, não significância estatística.

**Conclusão da equipe.** Em parte, sim. As três pessoas concluíram o fluxo central: decidir quem chamar, entender o porquê e registrar o contato no Oracle. Duas delas não precisaram de ajuda em nenhuma tarefa. O SUS ficou entre 80 e 90, e as três disseram que a ferramenta resolveria o problema. P1, a participante mais próxima do cliente real, precisou de dica em três tarefas: onde começar, o que significa "Resgate" e onde ver o risco por fase. Isso mostrou que, para quem não usa painéis, o MVP precisava se explicar sozinho. Os quatro ajustes que saíram dessa sessão já estão no MVP, mas ainda não foram testados com outra coordenadora. P1 também indicou que quem decide a compra é a diretoria (V2 "talvez", valor citado de até R$ 100 mil, sem período definido). Para usar no próximo semestre, ela pediu suporte técnico e infraestrutura. Isso confirma que a venda precisa de um caso de receita para o diretor e que a implantação deve ser assistida. Os pedidos novos são para o roadmap, não para o MVP: notas e situação das mensalidades (P2) e sinais de saúde mental e desmotivação (P3). O segundo pede cuidado com a LGPD e com o papel da instituição. Como só uma participante pertence ao público-alvo central, o próximo passo é repetir o mesmo roteiro com 2 ou 3 coordenações de EAD durante o piloto.

**Ajustes já feitos a partir dos testes:** Guia "Como usar esta tela" por aba: abre na 1ª visita e pelo botão no topo (PB01); Guia da Coordenação abre ao entrar: "comece pelo nº 1, grupo Agir agora" (PB02); Legenda fixa dos 4 grupos acima da fila (Resgate = risco alto e mais de 30 dias sem acessar) (PB03); Uma rolagem só (cabeçalho da tabela fixo); risco por fase logo abaixo dos indicadores da Diretoria; filtro "Fase do curso" na fila (PB04); Título em linguagem simples ("Quais sinais mais pesam no modelo") e explicação da técnica no subtítulo (PB05); Legenda da fila e guia explicam que Risco 21 dias = probabilidade e que a tendência de uso é só um dos motivos (2 últimas semanas × 2 anteriores) (PB06).

**Ajustes feitos antes dos testes, a partir da revisão interna (não de usuários):** fila priorizada por recuperabilidade; botão "e se ele voltar"; mensagem sugerida que usa o nome do responsável; ticket da IES persistido no banco; separação entre "reativado" e "plano combinado" para não inflar a receita preservada.

## Detalhe por participante

### P1 — coordenação de permanência

- Sessão: 24/11/2026 21:04 · presencial · moderação: Lucas Dalmas · gravação: sim
- Perfil: privada com fins · > 5 na função · 200 alunos · familiaridade com dashboards: baixa · persona: Mariana
- Como identifica alunos em risco hoje: Contato após faltas consecutivas
- SUS: 80 · V1: Sim  · V2: Talvez (Diretor. Estaria disposto a contratar pagando até R$100.000,00) · NPS: 10
- O que falta para usar no próximo semestre: Suporte Técnico e Infraestrutura
- Aceita contato para o piloto: sim

| Tarefa | Resultado | Tempo (s) | Erros | Observação |
|---|---|---|---|---|
| T1 | com dica | 30 | — | Demorou para entender que era para procurar na aba Coordenação |
| T2 | sozinho | 40 | — | — |
| T3 | sozinho | 60 | — | — |
| T4 | com dica | 220 | — | Demorou para entender que os alunos "Resgate" são os inativos a mais de 60 dias |
| T5 | sozinho | 100 | — | — |
| T6 | com dica | 110 | — | Ficou preso Scrollando a tabela de situação dos alunos e demorou para encontrar as informações de risco por Fase |

**Respostas pós-tarefa:**

- Buscaria todos os alunos com Faixa de Probabilidade alta e Situação diferente de Ativo
- As duas Barras de Rolamento, uma da página e outra da tabela, me confundiram
- Sim. A instituição depende disso para garantir a sua estabilidade financeira
- Entramos em contato com o aluno que está faltando. Isso agregaria, permitindo com que eu identifique mais facilmente quem eu devo entrar em contato.
- Nenhuma

**Falas literais:**

- "Trabalhei muitos anos no financeiro de outra IES e isso ajudaria muito."

**Dificuldades observadas:**

- T1 (aba Coordenação) - 1
- T4 (Resgate) - 2
- T6 (Rolagem e Risco por Fase) - 4
- Diretoria e Coordenação - Familiaridade muito baixa com Painéis e Dashboards - 4

**Sugestões:**

- Para pessoas que não entendem muito sobre como usar esses painéis, acho que seria mais vantajoso explicar como utilizar a plataforma.

### P2 — tutoria

- Sessão: 25/11/2026 21h57 · presencial · moderação: — · gravação: não
- Perfil: privada com fins · > 5 na função · de 2 a 10 anos alunos · familiaridade com dashboards: baixa · persona: Mariana
- Como identifica alunos em risco hoje: Pela faixa etária não é necessário
- SUS: 90 · V1: Sim  · V2: Sim  · NPS: 9
- O que falta para usar no próximo semestre: Incluir o sistema de notas.
- Aceita contato para o piloto: não

| Tarefa | Resultado | Tempo (s) | Erros | Observação |
|---|---|---|---|---|
| T1 | sozinho | — | — | — |
| T2 | sozinho | — | — | — |
| T3 | sozinho | — | — | — |
| T4 | sozinho | — | — | — |
| T5 | sozinho | — | — | — |
| T6 | sozinho | — | — | — |

**Respostas pós-tarefa:**

- - Analisaria o relatório total e definiria como área de atuação da semana a mais crítica (grande taxa de alunos em risco, fases com muito atrito etc.).
- - Termos como "Importância por permutação" são confusos.
- - Sim, porque o sistema mostra de forma granular o motivo de ele ser considerado um aluno de alto risco de desistência.
- - Não possuo esse sistema.
- - Análise com base em notas, visualização para a secretaria e análise com base no perfil socioeconômico do aluno.

**Falas literais:**

- "Muito diferente de qualquer ferramenta…; não conheço…"

**Dificuldades observadas:**

- Time técnico · Alguns termos técnicos confusos (ex.: "Importância por permutação") · 1

**Sugestões:**

- Inclusão do sistema de notas, visualização para a secretaria e inclusão de análise do pagamento de mensalidades.

### P3 — outro: Acadêmica de Psicologia

- Sessão: 25/11/2026 22h13 · Meet · moderação: — · gravação: não
- Perfil: privada com fins · 2–5 na função · 19 anos alunos · familiaridade com dashboards: baixa · persona: tutor
- Como identifica alunos em risco hoje: Aluno com pouca presença nas aulas presenciais, não é participativo e não realiza as entregas esperadas.
- SUS: 90 · V1: Sim  · V2: Sim  · NPS: 9
- O que falta para usar no próximo semestre: Incluir medidas de saúde mental e física
- Aceita contato para o piloto: não

| Tarefa | Resultado | Tempo (s) | Erros | Observação |
|---|---|---|---|---|
| T1 | sozinho | — | — | — |
| T2 | sozinho | — | — | — |
| T3 | sozinho | — | — | — |
| T4 | sozinho | — | — | — |
| T5 | sozinho | — | — | — |
| T6 | sozinho | — | — | — |

**Respostas pós-tarefa:**

- - Veria a "Fila de segunda-feira"
- - A diferença entre "Tendência" e "Probabilidade", na fila de segunda-feira, não está clara.
- - Sim, pois as métricas usadas na plataforma se alinham com as medidas pessoais para análise de risco.
- - Observando a frequência, as entregas e o estado emocional.
- - Ter uma medida mais relacionada à saúde mental (desmotivação).

**Falas literais:**

- "Grande parte do motivo da desistência de alunos nas universidades está relacionada à saúde mental e física. É necessário olhar para isso também."

**Dificuldades observadas:**

- Nenhuma dificuldade observada

**Sugestões:**

- Inclusão de observação mais humanizada, voltada para a saúde mental e física do aluno.

