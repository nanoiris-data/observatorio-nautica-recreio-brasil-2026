Página canônica do estudo: https://velejarei.com.br/nautica/observatorio

# Observatório da náutica de recreio no Brasil 2026 — dados agregados

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25045546.svg)](https://doi.org/10.5281/zenodo.25045546)

Dados agregados do «Observatório da náutica de recreio no Brasil 2026», estudo da NanoIris com exclusividade para o Velejarei (https://velejarei.com.br/nautica/observatorio). Só tabelas agregadas, tiradas dos dados do observatório (página, Excel e CSV do relatório): nenhum nome de empresa, nenhum CNPJ, nenhum dado de pessoas.

- **Autoria:** NanoIris (https://nanoiris.com)
- **Data:** 2026-12-09 (dados), 2026-12-10 (publicação)
- **Licença:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Atribuição: «Elaboração NanoIris para o Velejarei (CC BY 4.0), sobre dados públicos da Receita Federal, do IBGE (Censo 2022) e do Comex Stat (MDIC)» e link para https://velejarei.com.br/nautica/observatorio.
- **DOI:** https://doi.org/10.5281/zenodo.25045546

## Arquivos

### `data/observatorio-nautica-2026-estados.csv`

Empresas da náutica de recreio com CNPJ ativo por estado, nas quatro atividades com código próprio na Receita (estaleiros, manutenção, lojas e passeios), com a densidade por milhão de habitantes do Censo 2022. 28 linhas: 27 UFs e o total do Brasil (é o CSV público da página do observatório).

| Colunas | |
|---|---|
| Estado | unidade da federação |
| Empresas (4 atividades) | estabelecimentos ativos com atividade principal 3012-1/00, 3317-1/02, 4763-6/05 ou 5099-8/01 (Receita Federal, base de 03/2026) |
| Participação % | participação no total do Brasil |
| Estaleiros; Manutenção; Lojas; Passeios | estabelecimentos por atividade |
| Por milhão de habitantes | densidade sobre a população do Censo 2022 (IBGE, tabela 9514) |
| fonte; licenca; atualizado | repetidos em cada linha |

### `data/comex-stat-barcos-motores-de-popa-por-ano-2015-2026.csv`

Importação e exportação brasileira de iates e barcos de recreio (NCM 8903, por tipo) e de motores de popa a gasolina (NCM 8407.21), de 2015 a 2026 (2026 de janeiro a novembro), em dólares FOB e unidades. Um pedido ao Comex Stat por ano.

| Colunas | |
|---|---|
| Ano; Período | ano e meses cobertos (12 meses, ou jan-nov em 2026) |
| Fluxo | importação ou exportação |
| Tipo | lanchas e iates com motor de centro, veleiros, infláveis, outros (inclui motos aquáticas e barcos com motor de popa), motores de popa |
| US$ FOB; Unidades | valor FOB em dólares correntes e quantidade |
| NCM | 8903 ou 8407.21 |
| fonte; licenca; atualizado | repetidos em cada linha |

### `data/comex-stat-barcos-motores-de-popa-por-pais.csv`

Países de origem e de destino dos barcos de recreio (NCM 8903) em 2025 e, na importação, de janeiro a novembro de 2026; países de origem dos motores de popa importados em 2025 (NCM 8407.21).

| Colunas | |
|---|---|
| Ano; Fluxo | ano (ou período) e fluxo |
| Produto; NCM | barcos de recreio (8903) ou motores de popa (8407.21) |
| País | país de origem (importação) ou de destino (exportação) |
| US$ FOB | valor FOB em dólares correntes |
| fonte; licenca; atualizado | repetidos em cada linha |

### `data/observatorio-nautica-2026-municipios-8-ou-mais.csv`

Os 120 municípios com pelo menos 8 empresas da náutica de recreio com CNPJ ativo (3.665 dos 4.937 estabelecimentos), por atividade.

| Colunas | |
|---|---|
| Município; UF | município e unidade da federação |
| Empresas (4 atividades) | total de estabelecimentos ativos nas quatro atividades |
| Estaleiros; Manutenção; Lojas; Passeios | estabelecimentos por atividade |
| fonte; licenca; atualizado | repetidos em cada linha |

Formato: CSV com separador «;», UTF-8 com BOM, vírgula decimal; valores em dólares sem centavos.

## Método

- Empresas: dados abertos do CNPJ da Receita Federal (base de 03/2026, lidos de uma cópia pública de terceiros), estabelecimentos ativos com atividade principal 3012-1/00 (estaleiros de embarcações para esporte e lazer), 3317-1/02 (manutenção dessas embarcações), 4763-6/05 (comércio de embarcações e peças) e 5099-8/01 (passeios turísticos em barco): 4.937 em 722 municípios.
- População: IBGE, Censo Demográfico 2022, tabela 9514.
- Comércio exterior: Comex Stat (MDIC), posição 8903 e subposição 8407.21, um pedido por ano de 2015 a 2026 (2026 até novembro), consulta de 04/12/2026.
- O arquivo de municípios traz só os que têm pelo menos 8 empresas.

## Limites

- A Receita conta a atividade principal declarada: marinas, iate clubes e escolas náuticas não têm código próprio e ficam fora; o mesmo vale para empresas com a náutica como atividade secundária.
- A loja de embarcações (4763-6/05) inclui revendas de motos aquáticas e de outros veículos recreativos; o passeio em barco inclui escunas e travessias.
- O Comex Stat registra o estado do importador declarado, não onde o barco navega; a subposição 8903.93 não separa motos aquáticas de outros barcos pequenos.
- Regatas, operadores, preços de charter, buscas no Google e notícias do estudo não estão nestes arquivos.

## Fontes

- Receita Federal, dados abertos do CNPJ — https://www.gov.br/receitafederal/pt-br/assuntos/orientacao-tributaria/cadastros/consultas/dados-publicos-cnpj
- IBGE, Censo 2022, SIDRA tabela 9514 — https://sidra.ibge.gov.br/tabela/9514
- Comex Stat (MDIC) — https://comexstat.mdic.gov.br/

## Como citar

```
NanoIris (2026). Observatório da náutica de recreio no Brasil 2026 — dados agregados (versão 2026.12) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25045546. Estudo: https://velejarei.com.br/nautica/observatorio
```

O relatório completo (38 páginas, PDF), com os cinco capítulos, as figuras e os dados em Excel e CSV, é gratuito em https://velejarei.com.br/nautica/observatorio.

Próxima atualização: edição 2027. Dúvidas e pedidos de dados: intelligence@nanoiris.com

## English

Aggregated tables from the 2026 Observatory of recreational boating in Brazil, by NanoIris for Velejarei: 4,937 active establishments (CNPJ) in the four activities with their own code in the federal register (boatyards, boat maintenance, boat and parts retail, boat tours), by state and by municipality (municipalities with at least 8), with density per million inhabitants (2022 IBGE Census); and Brazilian imports and exports of yachts and pleasure boats (HS 8903) and outboard engines (HS 8407.21), by year and type from 2015 to November 2026, and by country for 2025 (imports also January–November 2026), from Comex Stat. No company or personal names, no CNPJ. Data in Portuguese; licence CC BY 4.0.

Canonical page: https://velejarei.com.br/nautica/observatorio · DOI: https://doi.org/10.5281/zenodo.25045546 · Cite as: NanoIris (2026), Observatory of recreational boating in Brazil 2026 — aggregated data, Zenodo, https://doi.org/10.5281/zenodo.25045546
