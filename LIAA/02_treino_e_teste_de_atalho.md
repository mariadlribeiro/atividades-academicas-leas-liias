# LIAA · Treino das redes e teste de atalho

| Campo | Registro |
|---|---|
| Disciplina | LIAA |
| Atividade | Etapas 12 (treino) e 13 (teste de atalho) |
| Data | 18 e 19/11/2026 |
| Situação | **Concluída** |
| Scripts | `scripts/12_treinar.py`, `13a_selecao_atalho.py`, `13b_avaliar_atalho.py` |

## Protocolo

- Redes: **ResNet18, DenseNet121, EfficientNet-B0**, pré-treinadas no ImageNet.
- Aumento de dados só no treino; perda com peso por classe.
- Melhor época e limiar escolhidos pelo **F2 na validação** (num alerta, perder um incêndio custa mais que um alarme falso).
- Teste de 207 imagens usado **uma única vez**, no fim.
- Treinos rodados pelas autoras na CPU do próprio computador.

## Resultados no teste (207 imagens)

| Rede | F2 | Fogo perdido | Alarme falso |
|---|---|---|---|
| DenseNet121 | 99,1% | 1 | 1 |
| EfficientNet-B0 | 99,1% | 1 | 1 |
| ResNet18 | 97,8% | 3 | 0 |

## Teste de atalho (etapa 13)

297 fotos novas da segunda fonte, todas de floresta, **quadradas e pequenas** (148 com fogo, 149 sem), sem quase-duplicatas do dataset. É o formato que, no treino, quase só aparecia sem fogo. Mesmo limiar da validação.

| Rede | Recall de fogo no teste principal | Recall nas 297 fotos |
|---|---|---|
| ResNet18 | 97,3% | 95,3% |
| EfficientNet-B0 | 99,1% | 96,6% |
| DenseNet121 | 99,1% | 100% (297/297) |

Maior queda: 2,5 pontos. **Não há sinal de que as redes usem o formato no lugar da chama.** Limite: são casos claros, rotulados às cegas por IA e conferidos por amostra.

## Análise de erros

- Fogo que nenhuma rede achou: muita fumaça e chama pequena junto ao chão.
- Alarme falso da EfficientNet-B0: neblina num vale, parecida com fumaça.
- ResNet18 perdeu um fogo evidente por pouco (53% contra limiar de 58,5%): erro de limiar.
- Alarme falso da DenseNet121: árvore de outono alaranjada.

## Robustez (Etapas 14 e 15, 25–26/11) — o achado central

O professor destacou, no feedback de 30/11, que este é o resultado **mais importante** do trabalho, mais valioso que o 99%:

| Teste | Resultado |
|---|---|
| Classificador que só olha o histograma de cor | **91,3%** de acurácia no mesmo teste (recall de fogo 98,2%) |
| EfficientNet-B0 com a imagem em tons de cinza | recall de fogo cai de **99,1% para 25%** |
| Alarme falso em negativos difíceis (EfficientNet-B0) | **pôr do sol 6/27 = 22%** (intervalo de 95%: 10,6% a 40,8%); luzes à noite 9,5%; cenas comuns da mesma fonte ~1% |
| Pares de mesma cena / mesmo incêndio (CLIP + revisão cega) | 4 + 30 pares; sem eles, o teste continua em 99,0% |

**Leitura:** a maior parte do acerto vem da cor ("laranja = fogo"), e o alarme falso no pôr do sol é consequência direta disso. Em cinza a queda é em parte esperada (a rede nunca viu cinza), e a cor é uma pista legítima; o objetivo é reduzir a dependência **exclusiva** da cor.

## Experimento em andamento: reduzir a dependência de cor (Etapa 17)

Pedido do professor em 30/11. Um experimento de cada vez, sempre comparando com o treino atual:

1. **(a) Aumento de cor — rodado em 30/11 (resultado abaixo).** Mesmo treino, mais variação forte de matiz e saturação e 25% das imagens em cinza, só no treino. Comandos, na raiz do `dataset_ignis_alert`:
   ```powershell
   .\.venv\Scripts\python.exe scripts\12_treinar.py --rede efficientnet_b0 --aumento cor
   .\.venv\Scripts\python.exe scripts\14b_avaliar_negativos.py --revisao relatorios\14_negativos\revisao_negativos_preenchida.csv --redes efficientnet_b0 --sufixo cor
   .\.venv\Scripts\python.exe scripts\15c_teste_cinza.py --redes efficientnet_b0 --sufixo cor
   .\.venv\Scripts\python.exe scripts\17_comparar_cor.py
   ```
   O treino leva até ~1 h na CPU. O número a acompanhar é o **alarme falso no pôr do sol, sem perder recall de fogo no teste principal**.
### Resultado de (a), rodado em 30/11/2026 (EfficientNet-B0, semente 42, 61,7 min na CPU)

| Medida | Treino atual | Aumento de cor |
|---|---|---|
| Limiar calibrado na validação | 0,227 | 0,500 |
| Fogo perdido no teste (de 112) | 1 | 1 |
| Alarme falso no teste (de 95) | 1 | **3** |
| F2 no teste | 99,1% | 98,8% |
| **Recall de fogo em tons de cinza** | **25,0%** | **88,4%** |
| Alarme falso, negativos difíceis | 14/128 = 10,9% | 8/128 = 6,2% |
| **Alarme falso no pôr do sol** | **6/27 = 22,2%** (10,6–40,8%) | **3/27 = 11,1%** (3,9–28,1%) |
| Luzes à noite | 4/42 = 9,5% | 4/42 = 9,5% |

**Efeito do limiar × efeito do treino** (mesmo limiar aplicado às duas versões; `relatorios/17_cor/efficientnet_b0/mesmo_limiar.csv`):

| Treino | Limiar | Fogo perdido (teste) | Alarme falso (teste) | Pôr do sol | Difíceis | Fogo perdido em cinza |
|---|---|---|---|---|---|---|
| atual | 0,227 | 1 | 1 | 6/27 | 14/128 | 84/112 |
| atual | 0,500 | **3** | 0 | 3/27 | 6/128 | 109/112 |
| cor | 0,227 | 0 | 3 | 4/27 | 16/128 | 5/112 |
| cor | 0,500 | 1 | 3 | 3/27 | 8/128 | 13/112 |

**Leitura:**
1. **A dependência exclusiva de cor caiu muito, e isso é claro:** em cinza, o recall subiu de 25% para 88%. A rede passou a usar também forma e textura.
2. **A queda no pôr do sol (22% → 11%) ainda não é conclusiva.** Os intervalos se sobrepõem, e boa parte da queda vem do limiar mais alto: com o mesmo limiar de 0,5, o treino atual também dá 3/27 no pôr do sol, mas perde 3 incêndios no teste. O ganho real do aumento de cor é que ele **sustenta o limiar mais alto sem perder recall** (1 fogo perdido). Com só 27 fotos de pôr do sol, isso precisa ser confirmado com mais imagens (item 4 do feedback).
3. **Custo:** 2 alarmes falsos a mais no teste principal (1 → 3), dentro da variação observada só por troca de semente (1 a 5).
4. Uma única semente. Para afirmar a melhora, repetir com as sementes 7 e 2026, como na campanha `sementes`.

### Confirmação com três sementes (1º/12/2026)

Mesma receita, só a semente muda (42, 7 e 2026), nos dois grupos. Média e, entre parênteses, o menor e o maior valor:

| Medida | Treino atual (3 sementes) | Aumento de cor (3 sementes) | As faixas se separam? |
|---|---|---|---|
| **Alarme falso no pôr do sol** (27 fotos) | **25,9%** (18,5–37,0%) | **8,6%** (0,0–14,8%) | **Sim** |
| **Recall de fogo em tons de cinza** | **41,1%** (25,0–64,3%) | **91,7%** (88,4–96,4%) | **Sim** |
| Alarme falso, todos os negativos difíceis | 17,2% (10,9–20,3%) | 9,4% (3,9–18,0%) | Não |
| Alarme falso, luzes à noite | 24,6% (9,5–35,7%) | 14,3% (4,8–28,6%) | Não |
| Recall de fogo, teste principal | 99,4% (99,1–100%) | 98,5% (96,4–100%) | Não |
| Fogo perdido no teste (de 112) | 0,7 (0–1) | 1,7 (0–4) | Não |
| Alarme falso no teste (de 95) | 2,3 (1–5) | 3,0 (1–5) | Não |

**Conclusão para a apresentação:**
1. **O aumento de cor reduziu a dependência exclusiva da cor.** Nas três sementes, a pior rede com aumento de cor ainda vê em cinza mais incêndios (88%) que a melhor sem ele (64%).
2. **O alarme falso no pôr do sol caiu de ~26% para ~9%**, e a pior semente com aumento de cor (14,8%) ficou abaixo da melhor sem ele (18,5%). Com o mesmo conjunto de 27 fotos nas seis redes, é um resultado consistente, mas ainda pequeno: ampliar o pôr do sol para ~100 fotos (item 4 do feedback) continua necessário.
3. **Não houve ganho claro em luzes à noite**, que passa a ser o próximo alvo (negativos noturnos no treino).
4. **Custo a vigiar:** uma das três sementes com aumento de cor perdeu 4 incêndios no teste principal (96,4% de recall). Na média, a diferença de recall (99,4% × 98,5%) está dentro da variação por semente, mas o critério do professor é não perder recall; por isso o próximo passo deve olhar o recall de cada semente, não só a média.
5. **A semente muda muito o resultado** (fogo perdido de 0 a 4; limiar calibrado de 0,17 a 0,5). Comparar redes ou receitas com uma semente só não é confiável; isso também é uma lição para a apresentação.

**Grad-CAM depois do aumento de cor (1º/12, semente 42):** nos acertos com fogo, o calor continua na chama (62%, antes 60%). No pôr do sol, os alarmes caíram de 6 para 3. Os 3 que deixaram de dar alarme eram os de céu mais laranja (calor em cor de chama de 60% a 86%). Os 3 que restam têm probabilidade logo acima do limiar (0,50 a 0,57), e o calor neles ainda cai no laranja (58%, antes 65%). **Resposta à pergunta 2 do professor:** sim, nos alarmes que sobraram a rede ainda olha o céu laranja. Isso aponta para o passo (b).

2. **(b) Negativos laranja no treino** (pôr do sol, nascer do sol, luzes de cidade, outono), separados dos que ficam para teste. A fazer depois de (a).
3. Depois de cada mudança: repetir o teste em cinza, os negativos difíceis e o Grad-CAM.

## Decisão

**EfficientNet-B0 vai para o aplicativo**: mesmo F2 da DenseNet121 e cerca de 3 vezes mais rápida (35 ms contra ~97 ms por imagem na CPU, campanha `custo` do benchmark). A DenseNet121 fica como referência de robustez.

## Primeira fase (apresentada em 02/10, segundo a página do professor)

3.259 imagens de três datasets (2.281 treino, 489 validação, 489 teste). ResNet18, DenseNet121 e uma terceira arquitetura, sem e com segmentação e aumento de dados: a limpeza mudou a acurácia de **87,29% para 87,53%**. O professor pediu tabelas comparando os cenários (original, limpo, segmentação, aumento, tudo) e, depois, recomeçar pelo dataset.

## Experimentos anteriores (registrados no documento inicial, a conferir)

O documento inicial (ChatGPT) registra experimentos feitos antes, no repositório `rd_ignisalert`:

| Grupo | Descrição |
|---|---|
| E01–E03 | Sem aumento de dados |
| E04–E06 | Aumento com torchvision |
| E07–E09 | Aumento com Augmentor |
| S05 | DenseNet121 + SLIC-100 + Augmentor |
| S06 | EfficientNet-B0 + SLIC-100 + Augmentor |

Resultado registrado do S05: F2 0,99335; precisão para fogo 0,98175; recall 0,99630; FP 5; FN 1; PR AUC 0,99931; limiar 0,2788004577. **Esses valores vieram do histórico e precisam ser conferidos nos arquivos de métricas antes de uma entrega formal.** Esses experimentos usavam outra divisão de dados, então não são diretamente comparáveis com os da etapa 12.
