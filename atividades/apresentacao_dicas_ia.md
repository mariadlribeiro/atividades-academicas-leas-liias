# Apresentação: dicas práticas de uso de IA e agentes

| Campo | Registro |
|---|---|
| Disciplina | A confirmar (LEAS ou LIAA) |
| Tipo | Individual, apresentada em aula |
| Entrega | Slides ou material da apresentação (arquivo ou link) |
| Prazo | A confirmar |
| Situação | **Em preparação** — apresentar na próxima aula (encaminhamento de 30/11) |

## Enunciado

Texto completo em [enunciados/apresentacao_dicas_ia.md](../enunciados/apresentacao_dicas_ia.md). Em resumo: apresentação individual, em aula, com dicas práticas de uso de IA e/ou agentes a partir da própria experiência; se possível com demonstração ao vivo, ferramentas com links, o que funcionou, o que não funcionou e quanto tempo a IA economizou.

## Orientação do professor (feedback de 30/11)

> O repositório está muito bem organizado e é, em si, uma boa dica (um histórico e um arquivo de instruções anexados a cada conversa nova, para manter o contexto entre as ferramentas). [...] A apresentação precisa transformar esse material em dicas práticas: escolham três ou quatro exemplos reais [...], mostrem o prompt usado, o que funcionou, o que deu errado e uma estimativa do tempo economizado, se possível com uma demonstração ao vivo.

## Roteiro proposto: 5 dicas, cada uma com um caso real

Para cada dica: **prompt usado → o que funcionou → o que deu errado → tempo economizado (estimativa) → demonstração**.

| # | Dica | Caso real | Demonstração ao vivo | Tempo economizado |
|---|---|---|---|---|
| 0 | **Dê memória à IA com arquivos, não com a conversa** | Este repositório: `HISTORICO_ACADEMICO.md` + `INSTRUCOES_PARA_IA.md` anexados a cada conversa, no ChatGPT e no Claude | Abrir uma conversa nova, anexar os dois arquivos e pedir "o que falta para a LEAS?" | _a preencher_ |
| 1 | **Escreva as regras antes de pedir o trabalho** | As 6 regras do dataset ("nunca mexer nos originais", "fumaça não é fogo"), respeitadas em 17 etapas | Mostrar as regras e um script que recusa dividir um grupo de duplicatas | _a preencher_ |
| 2 | **A IA sugere, a pessoa decide — e às cegas** | Página de revisão com auditoria cega: a IA acertou o fogo em 399 de 400, mas errou o ambiente em 87 de 400 | Abrir a página de revisão e marcar 3 imagens | _a preencher_ |
| 3 | **Desconfie do 99%: peça à IA para tentar te derrubar** | Classificador só de cor acerta 91,3%; em cinza a rede cai para 25%; pôr do sol vira alarme | Mostrar uma foto de pôr do sol com o Grad-CAM no céu laranja | _a preencher_ |
| 4 | **LLMs diferentes, respostas diferentes: registre versão e acesso** | Tarefas 7 e 8: o mesmo prompt deu selos diferentes; uma LLM nem acessou o artefato; outra aceitou os números dos autores sem reproduzir | Tabela das LLMs × selos oficiais | _a preencher_ |
| 5 | **Vídeo e legenda com IA: ótimo rascunho, revisão obrigatória** | Vídeo do semestre, curta LEGO, legenda automática da apresentação de 21/11 | Mostrar um trecho legendado e um termo técnico que a transcrição errou | _a preencher_ |

**Fechamento:** o que ficou como regra para a dupla (checklist de verificação) e os links das ferramentas.

**O que só vocês podem preencher:** os prompts exatos de cada caso (estão nas conversas) e a estimativa de tempo economizado. Uma forma honesta: "fazer à mão levaria X; com IA levou Y, mais Z de revisão".

## Material real do semestre que pode virar a apresentação

Exemplos que já existem e podem ser mostrados ao vivo. Os itens "o que funcionou / não funcionou" vêm do que está registrado nos repositórios e nas conversas; **o tempo economizado precisa ser estimado por você**, porque não foi medido.

| Tema do enunciado | Exemplo real | O que funcionou | O que não funcionou / cuidado |
|---|---|---|---|
| Agentes de programação, publicação de sites | 13 etapas do dataset, treino, benchmark e site no GitHub Pages, gerados com o Claude e executados no seu computador | Scripts reprodutíveis com manifestos SHA-256; regras escritas no início ("nunca mexer nos originais") respeitadas do começo ao fim | Push rejeitado por repositório desatualizado; o agente às vezes perdeu a conexão com o computador |
| Engenharia de prompts e de contexto | As 6 regras do dataset; o "Histórico acadêmico" com prompts de continuidade (feito no ChatGPT) | Regras explícitas e um documento de contexto evitam repetir explicações a cada conversa | O histórico do ChatGPT trouxe a sigla "LIIAS" e dados a conferir: contexto também precisa ser verificado |
| IA com revisão humana | Páginas de revisão em HTML: o CLIP sugere, a pessoa decide; auditoria cega | A auditoria cega mede quanto a IA acerta sem influenciar quem revisa | Rótulos dados só por IA (400 fotos) ficaram como limitação declarada |
| Cuidados e limites: verificação | Teste de atalho (297 fotos) e campanha de sementes | Testar se a rede olha a chama ou o formato; mostrar que 1 a 5 alarmes falsos mudam só por acaso | Um número bom no teste não prova que o modelo aprendeu a coisa certa |
| Avaliação de artefatos com LLMs | Tarefas 7 e 8 da LEAS | Mesmo prompt para várias LLMs; verificação de cada evidência no artefato | LLMs diferentes deram selos diferentes; uma não acessou o repositório; uma aceitou os resultados dos autores sem reproduzir |
| Vídeos, imagens e narração com IA | Retrospectiva de 2 min; curta LEGO (Google Flow, Higgsfield/Seedance); legenda automática (Whisper) da apresentação | Personagens e cenários como imagens de referência mantêm a consistência; legenda automática com revisão dos termos técnicos | Geradores de vídeo inventam texto nas telas; créditos e acesso gratuito limitados; transcrição erra nomes técnicos |
| Apresentações e documentos com IA | Slides e roteiro da apresentação final, falas em PDF | Rascunho rápido, revisado a partir dos números reais do repositório | Layout pode quebrar ao apresentar (o título da capa sobrepôs o subtítulo no Meet) |

## Ferramentas usadas no semestre (com links)

- Claude: https://claude.ai · Claude Code: https://claude.com/claude-code
- ChatGPT: https://chatgpt.com
- Grok: https://grok.com · Gemini: https://gemini.google.com
- GitHub e GitHub Pages: https://github.com · https://pages.github.com
- Kaggle (datasets): https://www.kaggle.com
- PyTorch / torchvision: https://pytorch.org
- CLIP (OpenAI): https://github.com/openai/CLIP
- Whisper / faster-whisper: https://github.com/SYSTRAN/faster-whisper
- Google Flow: https://labs.google/flow · Higgsfield: https://higgsfield.ai
- FFmpeg: https://ffmpeg.org

## Próximos passos

1. Confirmar disciplina, prazo e tempo de apresentação.
2. Escolher o foco (sugestão: agentes de programação + verificação dos resultados, com os exemplos acima).
3. Estimar o tempo economizado em cada exemplo.
4. Montar os slides e preparar a demonstração ao vivo.
