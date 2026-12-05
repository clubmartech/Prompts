# Prompt: Notícia de Mercado (v2)

> Variáveis (`{{...}}`): as do topo de `00-SISTEMA.md`.

> `formato = Notícia de mercado`. Empresa, pessoa, dinheiro, movimento.
> Mais curto: 450 a 600 palavras.

```
Escreva uma nota de mercado para o blog de {{marca}}, em {{idioma}},
com 450 a 600 palavras.

## Pauta
- Manchete original: {{manchete_original}} · Ator: {{entidade}}
- Tema: {{tema}} · Oferta relacionada: {{oferta_relacionada}}
- Fonte: {{fonte}}: {{url_referencia}} ({{data_fonte}})

## Material
{{conteudo_do_arquivo}}

## Backlinks internos disponíveis
{{tabela_backlinks}}

## Como abordar
1. Primeiro parágrafo: o fato, direto, com número e data.
2. **Reflexo em {{pais_prioritario}}:** a empresa opera aqui? Afeta cliente local? Responda.
3. O que o movimento sinaliza para o mercado de {{marca}} e de {{publico}}.
4. Bullets com os números que importam.
5. Feche em `## E agora?`.

Seja econômico: nota que vira ensaio perde a função.

## Cuidado
Não especule motivação de empresa ou pessoa sem base no material. Interpretação sua vai
marcada: "a leitura possível é que…".
```
