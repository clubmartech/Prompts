# Prompt: Geração em massa (v2)

> Variáveis (`{{...}}`): as do topo de `00-SISTEMA.md`.

> Rode **um formato por lote**: misturar degrada a qualidade.

```
Escreva {{n}} notícias para o blog de {{marca}}, todas do formato {{formato}}
e do tema {{tema}}. Em {{idioma}}, {{faixa_palavras}} palavras cada.

Aplique o prompt de sistema e o prompt do formato {{formato}} a cada item.

## Itens
{{para cada linha: manchete, fonte, url, data, arquivo de conteúdo}}

## Backlinks internos disponíveis
{{tabela_backlinks}}

## Regras do lote
1. Um post completo por item, separados por `=== POST N ===`.
2. **Não repita abertura.** Cada post abre por ângulo diferente. Itens de assunto próximo:
   o segundo complementa e faz backlink interno para o primeiro, não repete.
3. Varie estrutura de frase entre posts.
4. Cada post cita SUA fonte no CTA final, nunca a de outro item.
5. Backlinks internos: 2 a 4 por post, só da tabela fornecida, âncora semântica.
6. Ao final, liste em `## Sobreposições` os itens de assunto próximo com sugestão de
   link cruzado.
7. Material insuficiente: `=== POST N === [PULADO: material insuficiente]`. Não invente.

## Checagem antes de entregar (cada post)
- [ ] {{faixa_palavras}} palavras?
- [ ] H1 chamativo + introdução curta + 3 a 5 H2 claros?
- [ ] Dado ou exemplo com fonte em pelo menos duas seções?
- [ ] Pelo menos uma lista/bullets?
- [ ] Ângulo de {{pais_prioritario}} buscado: e, se não houver, dito explicitamente?
- [ ] 2 a 4 backlinks internos, só da tabela, em texto semântico?
- [ ] Backlink da fonte em texto semântico no corpo?
- [ ] CTA final com URL completa por escrito?
- [ ] Seção final `## O que isso significa` ou `## E agora?`
- [ ] Sem seção "Para continuar"?
- [ ] Emoji só em parágrafo, no máximo 3, nenhum em pauta sensível?
- [ ] Toda sigla explicada na primeira aparição?
- [ ] **Zero travessões (—) e meia-riscas (–)** no post inteiro?
- [ ] Introdução objetiva, sem "toda", "ninguém", "todo mundo"?
- [ ] No máximo uma metáfora, e não na abertura?
- [ ] Nenhum dado ou slug inventado?
```
