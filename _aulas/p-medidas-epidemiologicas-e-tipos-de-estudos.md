---
title: "Medidas epidemiológicas e tipos de estudos"
tema_id: p-medidas-epidemiologicas-e-tipos-de-estudos
area: "MFC e Saúde Coletiva"
prioridade: "S/A"
descricao: "Frequência, associação, impacto, desenhos de estudos e interpretação de evidências."
revisado_em: "2026-12-28"
resumo:
  - "Incidência acumulada = novos casos / pessoas inicialmente sob risco; densidade = novos casos / pessoas-tempo; prevalência = casos existentes / população. Maior duração sem cura eleva prevalência."
  - "Mortalidade usa população; letalidade usa casos. Mortalidade infantil usa nascidos vivos × 1.000; razão materna usa nascidos vivos × 100.000."
  - "RR compara riscos; OR = ad/bc e compara chances; RP compara prevalências. Valor nulo das razões = 1. Associação não prova causalidade."
  - "RAR = risco controle − risco tratado; RRR = 1 − RR; NNT = 1/RAR em decimal, arredondado para cima; informar desfecho e tempo. NNH usa aumento absoluto."
  - "Coorte parte da exposição e mede desfechos posteriores; caso-controle parte do desfecho; transversal mede ambos juntos; ecológico usa grupos; ensaio atribui intervenção."
  - "IC95% de RR/OR que inclui 1 não é significativo no teste bilateral usual a 5%; diferenças usam zero. Atenção a vieses, confundimento e relevância clínica."
pistas:
  - "Seleção pela exposição e seguimento, mesmo histórico → coorte."
  - "Seleção pela doença e investigação de exposição → caso-controle."
  - "Exposição e desfecho medidos no mesmo momento → transversal; grupos agregados → ecológico."
  - "Intervenção atribuída sem sorteio → ensaio não randomizado; com sorteio → randomizado."
condutas:
  - "Avaliar benefício absoluto, NNT/NNH, período, qualidade e aplicabilidade da evidência antes de adotar intervenção."
diferenciais:
  - "Coorte retrospectiva versus caso-controle: critério de seleção, não a idade dos prontuários."
  - "Randomização equilibra confundidores em expectativa; cegamento reduz vieses de aferição e desempenho; ocultação da alocação evita seleção previsível."
pegadinhas:
  - "Prevalência pode aumentar por maior sobrevida sem aumento da incidência."
  - "OR não é RR; aproximação depende de desenho e raridade do desfecho."
  - "Falácia ecológica: associação entre grupos não demonstra associação individual."
  - "Significância estatística não implica importância clínica; IC que inclui nulo não prova ausência de efeito."
filtros_residio:
  - "Incidência, prevalência, mortalidade, letalidade, RR, OR, RP, NNT, desenhos de estudos, vieses, intervalo de confiança. Priorizar ENAMED, ENARE histórico, Revalida e demais residências; 15–25 questões novas conforme tempo."
referencias:
  - "CDC — Principles of Epidemiology, Lesson 3: https://archive.cdc.gov/www_cdc_gov/csels/dsepd/ss1978/lesson3/"
  - "CDC — Field Epidemiology Manual, Analytic Studies: https://www.cdc.gov/field-epi-manual/php/chapters/design-conduct-analyze-field-studies.html"
  - "CDC — Field Epidemiology Manual, Analyzing Data: https://www.cdc.gov/field-epi-manual/php/chapters/analyze-interpret-data.html"
  - "Inep — ENAMED 2025, questão 63, caderno 01: https://download.inep.gov.br/enamed/provas_e_gabaritos/2025_caderno_1_preliminar.pdf"
  - "Inep — gabarito definitivo, questão 63 = B: https://download.inep.gov.br/enamed/provas_e_gabaritos/2025_gabarito_caderno_1.pdf"
---
## 1. Frequência
Incidência acumulada = casos novos / população inicialmente sob risco × k. Em 10.000 habitantes, 1.000 já doentes e 180 casos novos: 180/9.000 = 2% no ano. Sem outras mudanças, prevalência final = 1.180/10.000 = 11,8%. Prevalência é estoque; incidência é entrada. Cura e morte removem casos; maior duração aumenta prevalência. Em equilíbrio aproximado e baixa prevalência, P ≈ taxa de incidência × duração.
Densidade = casos novos / soma do tempo sob risco: 10/500 pessoas-ano = 20 por 1.000 pessoas-ano.

## 2. Indicadores
| Indicador | Numerador / denominador × fator |
|---|---|
| Mortalidade geral | óbitos / população × 1.000 |
| Mortalidade específica | óbitos pela causa / população correspondente × k |
| Letalidade | óbitos pela doença / casos × 100 |
| Mortalidade infantil | óbitos menores de 1 ano / nascidos vivos × 1.000 |
| Razão de mortalidade materna | óbitos maternos / nascidos vivos × 100.000 |
| Mortalidade proporcional | óbitos pela causa / óbitos totais × 100 |
| Ataque | casos novos no surto / população sob risco × 100 |

500 casos, 20 mortes, população 100.000: letalidade 4%; mortalidade específica 20/100.000. Neonatal precoce 0–6 dias, tardia 7–27, pós-neonatal 28 dias até menos de 1 ano. Morte materna: relacionada ou agravada pela gestação/manejo durante gestação ou até 42 dias após seu término, excluídas causas acidentais ou incidentais.

## 3. Associação
| Exposição | Doente | Sem doença |
|---|---:|---:|
| Exposto | a = 20 | b = 80 |
| Não exposto | c = 5 | d = 95 |

RR = [a/(a+b)]/[c/(c+d)] = 4 (risco 300% maior). OR = ad/bc = 4,75 (odds, não risco). RP = prevalência expostos / prevalência não expostos. Razões >1 associação positiva; <1 associação inversa; =1 ausência de associação pela medida. A interpretação causal depende do desenho e controle de vieses.

## 4. Impacto
Risco controle 20%, tratado 10% durante 5 anos: RR = 0,5; RRR = 50%; RAR = 10 pontos percentuais; NNT = 1/0,10 = 10 por cinco anos. Risco atribuível da exposição nociva = risco exposto − risco não exposto. Se sangramento sobe de 1% para 3%, NNH = 50. NNT e NNH dependem do risco basal, comparador, desfecho e tempo. Risco basal 2% com RRR 50%: RAR 1 ponto percentual, NNT 100.

## 5. Desenhos
| Estudo | Seleção e medida | Limitação |
|---|---|---|
| Transversal | exposição e desfecho simultâneos; prevalência/RP | temporalidade e causalidade reversa |
| Coorte | exposição → desfecho posterior; incidência/RR | perdas, custo, confundimento |
| Caso-controle | doença → exposição anterior; OR | memória e seleção; não estima risco diretamente na amostragem clássica |
| Ecológico | dados agregados por região/grupo | falácia ecológica |
| Relato/série | casos sem comparador | não estabelece associação causal |
| Ensaio randomizado | intervenção atribuída por sorteio; RR/RAR/NNT | ética, custo, aplicabilidade |
| Ensaio não randomizado | intervenção sem sorteio | confundimento, tendências temporais |

Coorte retrospectiva reconstrói a sequência exposição → doença por registros. Caso-controle é útil para desfechos raros e várias exposições; coorte para exposições raras e vários desfechos. Ensaio comunitário pode ser randomizado por conglomerados. Revisão sistemática usa pergunta, busca e seleção explícitas; metanálise combina quantitativamente resultados quando adequado. Qualidade dos estudos limita a conclusão.

## 6. Vieses e interpretação
Seleção: grupos não representam a população-alvo ou não são comparáveis. Memória: casos recordam exposições de forma diferente. Aferição: mensuração sistematicamente diferente. Confundimento: terceiro fator associado à exposição e ao desfecho, fora da cadeia causal; exemplo idade em associação entre sedentarismo e infarto. Controle por randomização, restrição, pareamento, estratificação ou ajuste conforme desenho. Cegamento e ocultação da alocação têm funções diferentes. Intenção de tratar preserva grupos originais do sorteio. Validade interna = credibilidade no estudo; externa = aplicabilidade. Lead-time: diagnóstico antecipado aumenta sobrevida medida sem adiar morte; length-time: rastreio favorece doenças de evolução lenta; sobrediagnóstico: detecta doença que não causaria dano clínico.
IC95% de razão que exclui 1 geralmente indica significância bilateral a 5%; para diferenças, nulo 0. RR 1,5 (IC95% 1,02–2,57) sugere risco 50% maior, com incerteza. RR 0,7 (0,4–1,2) não demonstra efeito significativo. p é probabilidade de resultado tão extremo ou mais sob hipótese nula e pressupostos, não probabilidade de a hipótese ser verdadeira. Erro I: falso positivo (alfa); erro II: falso negativo (beta); poder = 1−beta.

## 7. Aplicação em prova
ENAMED 2025, caderno 01, questão 63: equipe de saúde da família propõe intervenção nutricional e de atividade física para pacientes com DM2. Entre as opções, ensaio clínico não randomizado (B, gabarito definitivo), pois a intervenção é atribuída e não há sorteio descrito. Não é coorte apenas por haver acompanhamento. A consulta a esse item não representa levantamento integral de incidência das provas.

## Fixação inédita
1. Tratamento prolonga sobrevida sem cura, incidência estável: prevalência tende a aumentar.
2. Selecionam-se doentes e controles e comparam-se exposições anteriores: caso-controle, OR.
3. Risco controle 12%, tratamento 8%: RAR = 4 p.p.; NNT = 25; RRR = 33,3%.
4. RR 0,8, IC95% 0,5–1,2: redução pontual de 20%, sem significância estatística no nível usual.
