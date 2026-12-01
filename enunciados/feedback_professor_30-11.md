# LIAA e LEAS · Feedback do professor (30/11/2026)

Recebido em 30/11/2026, sobre o vídeo do semestre (`ignis-alert-semestre.mp4`), o site, o DATASHEET e este repositório. Texto como foi recebido.

```text
COMENTÁRIOS E SUGESTÕES

1. O resultado mais importante do vídeo é a dependência de cor: um classificador que só olha as cores já acerta 91,3%, e a rede cai de 99,1% para 25% em tons de cinza. Isso diz que a maior parte dos 99% vem da cor, e que o pôr do sol (22% de alarme falso) é consequência direta disso. Vale apresentar este achado como a conclusão central do trabalho, porque ele é mais valioso do que o próprio 99%.
2. Sobre o tom de cinza: a queda é esperada em parte, porque a rede nunca viu imagens em cinza, e a meta não precisa ser chegar a 95% em cinza (a cor é uma pista legítima do fogo). O objetivo é reduzir a dependência exclusiva da cor. Sugestões de experimento, um de cada vez e sempre comparando com a versão atual: (a) aumento de dados com conversão aleatória para cinza e variação forte de matiz e saturação só no treino; (b) incluir no treino cenas laranja sem fogo (pôr do sol, nascer do sol, luzes de cidade, outono) como negativos, separadas das que ficam para teste; (c) repetir o teste de cinza, os negativos difíceis e o Grad-CAM depois de cada mudança. O número a acompanhar é o alarme falso no pôr do sol, sem perder recall de fogo no teste principal.
3. Os negativos difíceis vieram da mesma segunda fonte. Isso foi uma boa escolha para isolar o efeito do tipo de cena (cenas comuns da mesma fonte ficaram perto de 1%), mas ainda falta um conjunto externo, de outra fonte, para medir generalização. Um conjunto pequeno, de 100 a 200 imagens rotuladas por vocês, já ajuda.
4. Com 27 fotos de pôr do sol e 19 de faróis, os intervalos são largos (no pôr do sol, de 10,6% a 40,8%). Ampliar essas duas categorias para algo perto de 100 imagens cada torna a comparação entre redes e entre versões do treino mais confiável.
5. Os 34 pares de mesma cena ou mesmo incêndio confirmados ainda não estão agrupados na divisão (o DATASHEET registra isso). O teste se manteve em 99,0% sem eles, o que é ótimo, mas a próxima versão do dataset deve juntar cada par num único conjunto, como já é feito com as duplicatas do dHash.
6. A revisão foi feita por uma única pessoa, o que impede medir a concordância entre revisoras. Se der tempo, a Maria Heduarda pode revisar às cegas uma amostra de 100 imagens já revisadas, para calcular o kappa. O desacordo no ambiente (87 de 400) mostra que essa é a parte mais difícil da rotulagem e que o guia de rotulagem precisa de exemplos claros de "floresta" e "outros".
7. Há pequenas inconsistências entre os documentos: o README ainda fala em 184 imagens revisadas e em 578 imagens de floresta sem fogo, enquanto o DATASHEET e o vídeo falam em 400 revisadas e 579. Vale alinhar tudo pela versão mais recente.
8. Adiar a medição no celular faz sentido, mas registrem no site que essa etapa ficou para depois e por quê. Uma alternativa intermediária é medir o tamanho do modelo e a latência no computador com quantização INT8 (exportando para TFLite ou ONNX), o que já antecipa o comportamento no aplicativo.
9. Sobre a atividade de dicas de uso de IA: o repositório está muito bem organizado e é, em si, uma boa dica (um histórico e um arquivo de instruções anexados a cada conversa nova, para manter o contexto entre as ferramentas). No próprio README, porém, a atividade ainda aparece como "a fazer". A apresentação precisa transformar esse material em dicas práticas: escolham três ou quatro exemplos reais (as regras escritas para a IA no início do dataset, a auditoria cega em que a IA sugere e a pessoa decide, a diferença entre os LLMs causada pelo acesso ao artefato, a produção dos vídeos), mostrem o prompt usado, o que funcionou, o que deu errado e uma estimativa do tempo economizado, se possível com uma demonstração ao vivo.
10. No vídeo da LEAS, o nome do artefato avaliado nas Tarefas 7 e 8 não chegou a ser dito. Na apresentação, abram com um slide que diga qual é o artefato, quais LLMs e versões exatas foram usadas e quais selos cada uma deu, ao lado dos selos oficiais.

PERGUNTAS PARA AS PRÓXIMAS ETAPAS

1. Com aumento de dados em cinza e negativos laranja no treino, quanto cai o alarme falso no pôr do sol, e quanto muda o recall de fogo no teste principal?
2. Depois dessas mudanças, o classificador só de cor continua acertando mais de 90%? E o Grad-CAM dos alarmes falsos ainda cai no céu laranja?
3. Como as três redes se saem num conjunto externo, de outra fonte, com rótulo humano?
4. Quanto muda o resultado quando os 34 pares de mesma cena ou mesmo incêndio são agrupados na divisão?
5. Qual é a concordância entre as duas revisoras numa amostra, sobretudo no ambiente?

ENCAMINHAMENTO PARA A PRÓXIMA APRESENTAÇÃO

Apresentar a atividade de dicas de uso de IA a partir do material do repositório, com exemplos reais e, se possível, demonstração ao vivo, e trazer um primeiro experimento para reduzir a dependência de cor (aumento de dados em cinza ou negativos laranja no treino), com o novo alarme falso no pôr do sol.

Mais uma vez, parabéns, Maria de Lurdes e Maria Heduarda! Responder a uma avaliação exigente com novos experimentos, revisão humana completa e a coragem de mostrar que a rede ainda confunde pôr do sol com incêndio é exatamente o que se espera de um trabalho de pesquisa. O Ignis Alert está cada vez mais sólido, e o achado sobre a cor dá ao projeto uma contribuição concreta.```

## O que foi feito com cada ponto (registrado em 30/11/2026)

| # | Ponto | O que foi feito | Situação |
|---|---|---|---|
| 1 | Dependência de cor como achado central | Registrado como conclusão principal em [LIAA/02](../LIAA/02_treino_e_teste_de_atalho.md) | A levar para a apresentação |
| 2 | Experimento para reduzir a dependência de cor | **(a) aumento de cor, confirmado com 3 sementes em 1º/12:** pôr do sol ~26% → ~9% e recall em cinza ~41% → ~92%, com as faixas das sementes separadas; luzes à noite sem ganho claro; uma semente perdeu 4 incêndios no teste. Detalhes em [LIAA/02](../LIAA/02_treino_e_teste_de_atalho.md). Grad-CAM refeito em 1º/12: nos 3 pores do sol que ainda dão alarme, o calor continua no laranja (58%). (b) negativos laranja no treino: a fazer | (a) feito; (b) a fazer |
| 3 | Conjunto externo, de outra fonte (100–200 imagens) | — | A fazer |
| 4 | Ampliar pôr do sol e faróis para ~100 imagens cada | — | A fazer |
| 5 | Agrupar os 34 pares de mesma cena / mesmo incêndio na divisão | Já previsto no DATASHEET para a v1.2 | A fazer |
| 6 | Kappa entre revisoras (100 imagens às cegas pela Maria Heduarda) | — | A fazer |
| 7 | README com 184 revisadas e 578 sem fogo | **Corrigido** no README, no site (3 idiomas) e no guia de rotulagem: 400 revisadas, ambiente errado em 87, floresta 511/579 | Feito (falta o push) |
| 8 | Registrar no site que a medição no celular ficou para depois | **Feito:** novo cartão em "Limites", em PT/EN/ES, com a alternativa INT8 (TFLite/ONNX) no computador | Feito (falta o push) |
| 9 | Transformar o repositório em dicas práticas | Plano em [atividades/apresentacao_dicas_ia.md](../atividades/apresentacao_dicas_ia.md) | Em preparação |
| 10 | Na LEAS, abrir com artefato, LLMs, versões exatas e selos | Anotado em [LEAS/02](../LEAS/02_tarefa_8.md) | A fazer nos slides |
