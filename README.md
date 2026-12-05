# Prompts — biblioteca por finalidade

> Prompts reutilizáveis, sem marca embutida: cada um traz as variáveis `{{…}}` que você preenche
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

| Pasta | Prompts | Variáveis |
| --- | --- | --- |
| [`imagem/`](imagem/) | `[Prompt] Biblioteca de Características de Realismo Imperfeito.md` | — |
| [`noticias/`](noticias/) | `00-SISTEMA.md`, `01-narrativa-evolutiva.md`, `02-noticia-de-produto.md`, `03-tematica-correlacionada.md`, `04-noticia-de-mercado.md`, `05-lote-em-massa.md` | `{{blog}}`, `{{conteudo_do_arquivo}}`, `{{data_fonte}}`, `{{descricao_marca}}`, `{{entidade}}`, `{{faixa_palavras}}`, `{{fonte}}`, `{{formato}}`, `{{idioma}}`, `{{manchete_original}}`, `{{marca}}`, `{{n}}`, `{{narrativa}}`, `{{oferta_relacionada}}`, `{{ordem_geografica}}`, `{{pais_prioritario}}`, `{{palavras_evitar}}`, `{{promessa_da_marca}}`, `{{publico}}`, `{{tabela_backlinks}}`, `{{tema}}`, `{{url_referencia}}`, `{{voz_da_marca}}` |
| [`video/`](video/) | `notas.json` | `{{areas_da_marca}}`, `{{assinatura_da_marca}}`, `{{cor_destaque}}`, `{{cor_escura}}`, `{{cor_fundo}}`, `{{cor_primaria}}`, `{{cor_primaria_escura}}`, `{{fonte_texto}}`, `{{frase_de_negacao_da_marca}}`, `{{frase_de_posicionamento}}`, `{{marca}}`, `{{mascote}}`, `{{oferta_principal}}`, `{{papel_antes}}`, `{{papel_depois}}`, `{{setor}}`, `{{unidades_da_oferta}}` |

## Como usar

1. Abra a pasta da finalidade; o README dela diz o que cada variável recebe e de onde tirar o valor
   (geralmente do seu `CONTEXTO-DO-PROJETO.md` e do `marca.json`).
2. Troque cada `{{variável}}` pelo valor real. Nunca deixe número sem fonte: os prompts marcam
   `[NÚMERO A CONFIRMAR]` onde o dado tem de vir de você.
3. Envie ao modelo. Em `noticias/`, o `00-SISTEMA.md` vai como instrução de sistema e o modo escolhido
   como mensagem do usuário.
4. Texto gerado por IA passa por revisão humana antes de publicar.

### Passo a passo de um prompt

1. Preencha o CONTEXTO-DO-PROJETO.md (marca, público, idioma, país prioritário, tom de voz) e, para vídeo, o marca.json (cores e fontes).
2. Escolha a pasta pelo resultado: noticias/ para texto de blog, imagem/ para fotos de aparência espontânea, video/ para estilos de motion; abra o README da pasta.
3. Em notícias, use 00-SISTEMA.md como prompt de sistema e cole o prompt do formato (01 a 04) com a fonte; em vídeo, escolha uma ficha em notas.json por categoria, nota e potencial e use o prompt_modelo; em imagem, combine sujeito genérico com uma característica por seção.
4. Substitua cada {{variável}} antes de rodar; sem valor, pergunte e nunca invente número ou fonte.
5. Revise o resultado (fatos, links, marcas [VERIFICAR]) antes de publicar.

## Exemplo

**Pedido ao agente:**

> Uma clínica de fisioterapia em Lisboa quer um reel vertical de 30 segundos com os números do seu serviço, no estilo de dados com esfera de pontos que vira mapa.

**O que você recebe:**

Escolho em video/notas.json a ficha de reel vertical de dados (categoria Dados e gráficos, nota 5, produção só com código local). Preencho o prompt_modelo com {{marca}}, {{cor_primaria}}, {{fonte_texto}} e os números reais da clínica no lugar de [NÚMERO A CONFIRMAR]. O resultado é um prompt de HyperFrames com cenas de 5 segundos: abertura com a marca, contador de pacientes atendidos, esfera de pontos que se espalha em mapa da cidade e cartão final com o contato. Falta só confirmar os números e rodar a renderização.


Não há instalação nem segredo: são arquivos de texto.


## Relacionados

- A suíte de skills que usa estes prompts: [`Skills`](https://github.com/clubmartech/Skills).

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
