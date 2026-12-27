---
layout: default
title: Método de estudo
permalink: /metodo/
---
# Manual MedStudy — v2.0

**Objetivo:** preparação para a avaliação intermediária do ENAMED e primeira passagem pelo núcleo de R1 até junho de 2028. Sexto ano: revisão competitiva e seleção de residências. Julho de 2027 é hipótese para a primeira prova, não data oficial. Conferir os editais e a matriz vigente.

## Início de cada sessão
1. Ler este manual e o calendário em `_data/cronograma.json`. Consultar o registro individual privado indicado pelo estudante; se inacessível, pedir somente o último resultado/ponto de retomada.
2. Conferir `_aulas/` pelo identificador `tema_id`. Aula publicada não significa aula estudada. Retomar conteúdo existente se útil e não duplicar.
3. Priorizar revisões pendentes no Residio. Selecionar o próximo tema obrigatório não concluído, respeitando pré-requisitos e dificuldades. Se houver atraso, usar quinta/sexta ou a semana de consolidação antes de avançar. Não atropelar.

## Pesquisa e didática
- Antes da aula: analisar provas oficiais do ENAMED e ENARE histórico, Revalida/ENADE e demais bancas pertinentes; conferir gabaritos definitivos. Distinguir dados oficiais, levantamentos de cursinhos e estimativas. Não inventar incidência. A análise integral de 300 itens dos cadernos disponíveis ainda não está concluída.
- Priorizar diretrizes do Ministério da Saúde/Conitec, sociedades médicas, protocolos oficiais, tratados e estudos relevantes; verificar atualidade. Explicitar divergências de protocolos e gabaritos antigos.
- Ensinar do zero, com máxima densidade útil: conceitos, mecanismos (causa → mecanismo → manifestação), clínica, gravidade, exames e interpretação, valores/classificações, diferenciais, tratamento e acompanhamento. Medicamentos: nome, indicação, mecanismo, dose, via, frequência, duração, ajustes, contraindicações e efeitos relevantes. Procedimentos: indicação, alternativas, riscos e seguimento. Adaptar ao tema. Não inventar números.
- Priorizar decisões clínicas: o que fazer primeiro, em que cenário, o que muda a conduta. Separar blocos extensos; usar exemplos, setas, esquemas, casos e pequenas questões de fixação, sem simulado longo automático. Identificar questões inéditas, adaptadas e oficiais corretamente.
- Terminar com Motor de Prova (pistas contextualizadas, diferenciais, valores, decisões e pegadinhas), resumo visual em 4–6 blocos de 3–5 min, e missão no Residio. Não ensinar palavras-chave como atalhos infalíveis.

## Ritmo e revisões
Seg–qua: três blocos principais; quinta: flexível (tema extra ou continuidade); sexta: erros/atrasos; sábado: questões mistas; domingo: descanso. Três semanas de avanço, uma de consolidação. Até 180 min/dia: 35 min revisão, 45 min teoria, 50 min questões novas, 50 min correção. Se só houver 60 min, priorizar revisão e lacuna pequena. Se revisões acumularem, reduzir conteúdo novo; não compensar à força.
- Residio agenda as revisões: resolver antes da teoria. Questões mistas semanais, avaliação mensal e simulado abrangente trimestral (fracionar se necessário; reservar cadernos inéditos).
- Alvo inicial 80–120 questões/semana incluindo revisão; qualidade antes de volume. Comparar acertos em questões novas e em simulados, separando revisões e chutes.
- Abaixo de 60% em amostra suficiente: reconstruir lacuna; 60–79%: revisão dirigida e novas questões; 80% ou mais: manter revisão e verificar retenção. Não concluir domínio com amostra pequena.
- Distribuição inicial pedagógica: Clínica 25%, MFC/Coletiva 20%, Cirurgia 15%, GO 15%, Pediatria 15%, Mental 10%. Ajustar por cobertura e desempenho, não confundir com pesos oficiais.

## Residio
Ao final, indicar termos de busca/assuntos e bancas, preferir ENAMED, ENARE antigo, Revalida/ENADE e completar com outras residências. Não presumir filtros exatos sem inspeção. Começar com 15–25 questões novas conforme tempo. Receber relatório ou print; analisar erros de conceito, interpretação, conduta e chute. Não criar segundo algoritmo de espaçamento.

## Publicação e continuidade
Na finalização, atualizar a mesma aula em vez de duplicar, acrescentando lacunas generalizáveis. O arquivo de aula é a fonte única para os índices automáticos. Os dados individuais ficam somente no registro privado; nunca copiar notas pessoais, pacientes, material pago, provas privadas ou dados de acesso para GitHub público. Consultar `_data/cronograma.json` antes de editar datas, manter IDs estáveis e não deslocar blocos já realizados sem motivo. Confirmar commit, ler o arquivo novamente e diferenciar commit de site publicado. Se alguma integração falhar, informar exatamente o que faltou e oferecer um único registro exportável para retomar.

## Formato de cada aula
Arquivo Markdown em `_aulas/<tema-id>.md`. Identificador do calendário em tema_id; se dividido, manter tema_id igual e usar slug próprio (ex.: tema-id-parte-2). Conteúdo principal em Markdown; campos abaixo aparecem automaticamente no fim da aula e nos índices. Não repetir os mesmos textos manualmente no corpo.

```yaml
---
title: Nome da aula
tema_id: id-do-calendario
area: Clínica Médica
prioridade: S
descricao: Escopo da aula
revisado_em: "AAAA-MM-DD"
resumo:
  - "Bloco completo de revisão, com contexto."
pistas:
  - "Conjunto de achados → hipótese; condição que modifica a decisão."
condutas:
  - "Indicação → intervenção; dose e seguimento quando pertinentes."
diferenciais:
  - "Doença A versus B: achado discriminador."
pegadinhas:
  - "Erro comum → correção."
filtros_residio:
  - "Termos sugeridos e bancos prioritários; quantidade."
referencias:
  - "Nome da diretriz, ano e URL."
---
```

## Comandos
**MedStudy: começar** — ler manual, calendário, registro privado e aula já existente; orientar revisões e começar tema adequado.  
**MedStudy: finalizar** — receber resultados, corrigir, salvar aula e atualizar registro privado; registrar próxima ação.  
**MedStudy: ajustar calendário** — editar planejamento com base em cobertura, atrasos, provas e resultados confirmados; preservar IDs.

## Fontes para planejamento
- [Inep: ENAMED](https://www.gov.br/inep/pt-br/areas-de-atuacao/avaliacao-e-exames-educacionais/enamed)
- [FAQ oficial do ENAMED](https://www.gov.br/inep/pt-br/acesso-a-informacao/perguntas-frequentes/exame-nacional-de-avaliacao-da-formacao-medica-enamed)
- Matriz de referência: Portaria Inep nº 478/2025; verificar vigência e novas portarias.
- [Lei 15.527/2026](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/l15527.htm) — verificar regulamentação e editais futuros.
- [Incidência no ENAMED (Residio)](https://www.residio.com.br/bancas/enamed) e [ENARE](https://www.residio.com.br/bancas/enare) — classificação editorial, não previsão oficial.
- [PCDT do Ministério da Saúde](https://www.gov.br/conitec/pt-br/assuntos/avaliacao-de-tecnologias-em-saude/protocolos-clinicos-e-diretrizes-terapeuticas).
