# Referência Rápida: Formato das Notas de Gastos

## Estrutura

```
DD/MM
destino infos extra [categoria]: valor banco (forma de pagamento)
```

- **destino** → primeira palavra; vai para a coluna B (Destino)
- **infos extra** → tudo após a primeira palavra e antes de `[categoria]`; vai para a coluna G (Infos Extra)
- Se houver apenas uma palavra antes de `[categoria]`, Infos Extra copia o Destino automaticamente

## Exemplos

```
24/02
açaí compras do dia [comida]: 15 Nubank (Pix)
uber ida trabalho [transporte]: 12,32 Nubank
beats [saida]: 8 dinheiro
evento womens day [saida]: 56,10 Nubank
faixa azul ginástica [transporte]: 4,95 Inter (Pix)
protetor solar farmácia [higiene]: 38,90 Nubank
```

| Coluna | açaí (1ª linha) | uber (2ª linha) | beats (3ª linha) |
|---|---|---|---|
| B — Destino | `açaí` | `uber` | `beats` |
| G — Infos Extra | `compras do dia` | `ida trabalho` | `beats` *(cópia)* |

## Regras rápidas

- **Data** → linha sozinha, formato `DD/MM`
- **Listas** → pode escrever a nota como lista com marcadores (`⁃`, `-`, `•`) ou numerada (`1.`); o marcador é ignorado e não vira Destino
- **`[categoria]`** → obrigatório (para preencher MOTIVO na planilha); tolerante a maiúsculas, plural e pequenos erros de digitação
- **Forma de pagamento** (`pix`, `debito`, `papi`, `cami`...) → depois do banco; omitir = Cartão de Crédito
- **`dinheiro`** no lugar do banco = pagamento em espécie
- Valor pode ser inteiro (`15`) ou decimal com vírgula (`56,10`)
- Banco não é case-sensitive (`nubank` = `Nubank`)

## Tags de categoria

A tag aceita variações de maiúsculas, plural e pequenos erros (`[Comida]`, `[comidas]`, `[comdia]` → todas resolvem para `Comida - dia a dia`).

| Tag | Planilha |
|---|---|
| `[comida]` | Comida - dia a dia |
| `[saida]` | Saída entre amigos |
| `[viagem]` | Passagens de Viagem |
| `[acomodacao]` | Acomodação em Viagem |
| `[higiene]` | Higiene / Skin Care |
| `[transporte]` | Transporte |
| `[roupas]` | Roupas / Bolsas / Joias / Sapatos |
| `[lazer]` | Lazer / Experiências |
| `[fitness]` | Vida Fitness / Saúde |
| `[estudos]` | Estudos |
| `[burocracia]` ou `[trabalho]` | Burocracias / Trabalho |
| `[telefone]` | Telefone / Eletrônicos |
| `[presentes]` | Presentes |
| `[investimentos]` | Investimentos |
| `[casa]` | Coisas para Casa |
| `[faixaazul]` | Faixa Azul |
| `[aluguel]` | Aluguel |

O texto da categoria é gravado sempre sem espaços extras (início, fim ou duplicados), para que as fórmulas de soma da planilha funcionem.

## Bancos disponíveis

`Nubank` · `Inter` · `Ifood` · `Alelo` · `Wise` · `Revolut` · `Deblock` · `Redot Pay` · `Outros`

Banco não reconhecido é gravado como `Outros`. Pequenos erros de digitação são tolerados (`nubnak` → `Nubank`).

## Formas de pagamento

| Na nota | Na planilha |
|---|---|
| `pix` / `(Pix)` | Pix |
| `dinheiro` (no lugar do banco) | Dinheiro |
| `credito` / `crédito` | Cartão de Crédito |
| `debito` / `débito` | Cartão de Débito |
| `papi` / `(Papi)` | Papi |
| `cami` / `(Cami)` | Cami |
| *(omitido)* | Cartão de Crédito |

A forma de pagamento vem depois do banco, com ou sem parênteses: `50 Nubank papi` ou `50 Nubank (Papi)`. Sem banco também funciona: `50 papi`.

## Gastos em outra moeda (conversão automática para BRL)

Se o gasto foi feito em euro, dólar ou lira, escreva a moeda como uma palavra logo depois do valor (antes do banco). A automação converte automaticamente para reais usando a cotação do dia (API gratuita [Frankfurter](https://frankfurter.dev/), câmbio oficial do Banco Central Europeu; se ela não responder, usa o serviço reserva [ExchangeRate-API](https://www.exchangerate-api.com/docs/free)) e grava o valor **já em BRL** na coluna Valor. O valor original fica registrado entre parênteses na coluna Infos Extra.

```
jantar paris [saida]: 50 euro Wise (Pix)
compras turquia [roupas]: 200 lira Nubank
mercado ny [comida]: 30 dolar Inter
```

**Palavras de moeda reconhecidas:**

| Escreva | Moeda |
|---|---|
| `real` / `reais` *(padrão, pode omitir)* | Reais (BRL) — sem conversão |
| `euro` / `euros` / `eur` | Euro (EUR) |
| `dolar` / `dólar` / `dolares` / `dólares` / `dol` / `usd` | Dólar (USD) |
| `lira` / `liras` / `try` | Lira turca (TRY) |
