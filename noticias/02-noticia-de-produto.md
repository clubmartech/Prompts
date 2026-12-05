# Prompt: Notícia de Produto (v2)

> Variáveis (`{{...}}`): as do topo de `00-SISTEMA.md`.

> `formato = Notícia de produto`. Lançamento, versão, feature.

```
Escreva uma notícia de produto para o blog de {{marca}}, em {{idioma}},
com {{faixa_palavras}} palavras.

## Pauta
- Manchete original: {{manchete_original}}
- Produto/ator: {{entidade}}
- Tema: {{tema}} · Oferta relacionada: {{oferta_relacionada}}
- Fonte: {{fonte}}: {{url_referencia}} ({{data_fonte}})

## Material
{{conteudo_do_arquivo}}

## Backlinks internos disponíveis
{{tabela_backlinks}}

## Como abordar
1. Abra com o problema que a mudança resolve (ou cria) para {{publico}}.
2. Diga com precisão O QUE mudou: versão, nome, disponibilidade, preço. Sem invenção ,
   o que não está no material vira [VERIFICAR: ...].
3. **Disponibilidade em {{pais_prioritario}} é obrigatório responder.** Já chegou? No idioma local, com preço na moeda local?
   Se o material não diz, escreva [VERIFICAR: disponibilidade em {{pais_prioritario}}].
4. Use bullets para "para quem isso importa", separando por perfil.
5. Explique como encaixa nas ferramentas e processos de {{publico}}: substitui, complementa ou exige integração?
6. Feche em `## O que isso significa`.

## Não faça
Não escreva release. Se a mudança tem limitação, custo escondido ou dependência técnica,
diga com clareza.
```
