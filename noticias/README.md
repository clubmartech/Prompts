# Prompts de notícias

Conjunto de prompts para gerar notícias de blog com a voz da sua marca.

- `00-SISTEMA.md`: prompt de sistema (voz, estrutura, links, pontuação, proibições, formato de saída), com a tabela das variáveis `{{...}}`.
- `01` a `04`: um prompt por formato (narrativa evolutiva, notícia de produto, temática correlacionada, notícia de mercado). Entram como mensagem do usuário, junto do texto da fonte.
- `05-lote-em-massa.md`: gera vários itens de uma vez.

## Como usar

1. Preencha as variáveis com o `CONTEXTO-DO-PROJETO.md` (marca, público, idioma, país prioritário, voz).
2. Use `00-SISTEMA.md` como prompt de sistema.
3. Escolha o formato da pauta, cole o prompt correspondente e a fonte; revise o resultado antes de publicar.

Variável sem valor: pergunte; nunca invente. Dado sem base no material sai como `[VERIFICAR: ...]`.
