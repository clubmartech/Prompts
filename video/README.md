# Galeria de motion: 233 fichas de estilo

Esta galeria reúne 233 referências de motion design para reproduzir no HyperFrames (HTML renderizado em vídeo). Cada ficha descreve o estilo de um vídeo de referência: o que acontece, a paleta, a tipografia e o ritmo, sem identificar quem o fez.

- **`notas.json`**: os dados, para script ou para uma IA ler. Cada vídeo tem layout, paleta, tipografia, movimento, transições, ritmo, técnica, um prompt de reprodução do original e uma nota de 1 a 5, mais `uso_sugerido` (para que tipo de peça serve) e `classe` (nível de produção, padrão visual, potencial, como adaptar e custo).
- **`adaptacao`**: os 25 estilos com mais potencial para uma marca de conteúdo trazem este bloco neutro. Ele diz como adaptar o estilo à marca de quem usa, sem citar marca nenhuma: título adaptado, canal, tipo de oferta, por que o estilo foi escolhido, um **prompt-modelo** com variáveis `{{...}}`, o que mudar em relação ao original (`adaptacoes`) e os cuidados. As outras 208 fichas têm `adaptacao: null`.
- **`classe.adaptacao`** (em todas as fichas): orientação curta de como trazer o estilo para a paleta e a fonte da marca; também usa as variáveis abaixo.
- **Classificação** (`classe.producao`): `L` só código local (HTML/CSS/SVG/GSAP) · `I` código mais imagens geradas ou do acervo de ativos da marca · `G` gravação própria · `V` vídeo gerado em API paga. Use `potencial` (1 a 5) e `custo_tokens` para priorizar. O guia de decisão por contexto está na skill `producao-de-video`, `references/estilos-por-contexto.md` (se a skill estiver instalada).
- **Quadros**: cada ficha foi feita a partir de 8 quadros por vídeo; os vídeos não foram guardados.

## Variáveis dos prompts-modelo

Substitua cada `{{variável}}` antes de usar, com os valores do `marca.json` e do `CONTEXTO-DO-PROJETO.md` do projeto. Variável sem valor: o agente pergunta; nunca invente.

| Variável | Vem de | O que é |
| --- | --- | --- |
| `{{marca}}` | `marca.nome` | nome da marca (marca pequena, cartão final) |
| `{{fonte_texto}}` | `marca.json` → `fontes.texto` | fonte de todo o texto do vídeo |
| `{{cor_escura}}` | `marca.json` → `cores.secundaria` | fundo escuro (e cor de contorno de caixas) |
| `{{cor_fundo}}` | `marca.json` → `cores.fundo` | fundo claro |
| `{{cor_primaria}}` | `marca.json` → `cores.primaria` | cor de ação, destaque principal |
| `{{cor_destaque}}` | `marca.json` → `cores.destaque` | palavra-chave destacada, partículas |
| `{{cor_primaria_escura}}` | tom escuro derivado de `cores.primaria` | contornos e sombras; início de gradiente |
| `{{cor_tema_1}}` a `{{cor_tema_8}}` | cores de apoio por tema de conteúdo | uma cor por área, só em pill e contorno; sem temas, reutilize a primária |
| `{{mascote}}` | nome e descrição do mascote da marca, se houver | personagem recorrente; sem mascote, use um ícone ou a inicial |
| `{{setor}}` | `mercado.segmento` | assunto do conteúdo (ex.: saúde, varejo, marketing e tecnologia) |
| `{{oferta_principal}}` | `oferta.produtos` | nome do curso, produto ou serviço principal |
| `{{unidades_da_oferta}}` | `oferta.produtos` | o que se conta na oferta (módulos, produtos, serviços), só se a marca divulga o número |
| `{{areas_da_marca}}`, `{{area_1}}` a `{{area_5}}` | `marca.descricao` | áreas de atuação da marca, uma por cena |
| `{{assinatura_da_marca}}` | guia de marca | frase-assinatura curta |
| `{{frase_de_posicionamento}}` | guia de marca | frase de posicionamento ou tese |
| `{{papel_antes}}`, `{{papel_depois}}`, `{{frase_de_negacao_da_marca}}` | guia de marca | transformação que a marca promete (de X para Y) e sua forma de negar o papel antigo |

Todo número nos prompts aparece como `[NÚMERO A CONFIRMAR]`: nenhuma métrica foi inventada, e o texto gerado passa por revisão humana antes de publicar.

## Como foi feito e limites

- Cada ficha é uma análise própria de 8 quadros do vídeo de referência. O movimento entre um quadro e outro é inferido; confira antes de copiar uma técnica fina.
- Os prompts são adaptações escritas do zero, descrevendo o estilo (layout, paleta, movimento, ritmo). Os vídeos e os prompts originais não estão incluídos.
- Regras de marca: aplique a identidade do projeto (`marca.json` e o guia de marca). Como escrever e testar um prompt: skill `producao-de-video`, `references/guia-de-prompt-hyperframes.md` (se instalada).
- As fichas não trazem identificação de origem: o campo `slug` é um número sequencial (`estilo-001` a `estilo-233`).
