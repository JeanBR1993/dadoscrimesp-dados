# Dados de Crimes São Paulo — dados abertos

Ocorrências criminais registradas por mês em cada uma das 94 delegacias de área da cidade de São Paulo desde 2002, com as áreas oficiais, a população de cada área (Censo 2022) e indicadores dos últimos 12 meses. Organizado a partir das estatísticas mensais da Secretaria da Segurança Pública do Estado de São Paulo (SSP-SP).

Dados até **novembro de 2026**. Atualizado quando a SSP publica um mês novo ou corrige meses do ano corrente e do anterior.
Site: https://dadoscrimesp.com.br · Metodologia: https://dadoscrimesp.com.br/metodologia/

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `ocorrencias_mensais.csv.gz` | Casos por mês, delegacia e categoria da SSP, de jan/2002 até o último mês publicado (formato longo). |
| `delegacias.csv` | As 94 delegacias da capital: nome, nome oficial na SSP, endereço, coordenadas, zona, moradores (Censo 2022), distritos e página no site. |
| `delegacias.geojson` | Áreas oficiais das delegacias (GeoSampa/SSP), simplificadas em ~11 m. |
| `indicadores_12_meses.csv` | Roubos, furtos, mortes violentas (cvli) e estupros dos últimos 12 meses, com taxas por 100 mil moradores e o índice ponderado do site. |
| `distritos_delegacias.csv` | Ligação entre delegacias e os 96 distritos, pelos moradores dos setores censitários. |
| `dicionario.csv` | O que é cada coluna dos arquivos CSV. |

## Antes de somar: categorias que se sobrepõem

A SSP publica totais junto com as partes que os compõem e mistura ocorrências com vítimas.
Somar todas as categorias conta a mesma ocorrência duas vezes.

Partes que já estão dentro de um total:
- `HOMICÍDIO DOLOSO POR ACIDENTE DE TRÂNSITO` já está dentro de `HOMICÍDIO DOLOSO (2)`
- `Nº DE VÍTIMAS EM HOMICÍDIO DOLOSO POR ACIDENTE DE TRÂNSITO` já está dentro de `Nº DE VÍTIMAS EM HOMICÍDIO DOLOSO (3)`
- `ESTUPRO` já está dentro de `TOTAL DE ESTUPRO (4)`
- `ESTUPRO DE VULNERÁVEL` já está dentro de `TOTAL DE ESTUPRO (4)`
- `ROUBO - OUTROS` já está dentro de `TOTAL DE ROUBO - OUTROS (1)`
- `ROUBO DE CARGA` já está dentro de `TOTAL DE ROUBO - OUTROS (1)`
- `ROUBO A BANCO` já está dentro de `TOTAL DE ROUBO - OUTROS (1)`

Categorias que contam vítimas, não ocorrências:
- `Nº DE VÍTIMAS EM HOMICÍDIO DOLOSO (3)`
- `Nº DE VÍTIMAS EM HOMICÍDIO DOLOSO POR ACIDENTE DE TRÂNSITO`
- `Nº DE VÍTIMAS EM LATROCÍNIO`

## A soma das 94 delegacias e o total da cidade

Este pacote traz as 94 delegacias com área no mapa. As outras 26 unidades que a SSP publica para a capital, como as
Delegacias da Mulher, não têm área e ficam de fora. Desde 2022 elas não têm nenhum caso, e a soma das 94 é o total da
cidade. **Antes disso a soma fica abaixo do total**: faltam de 30% a 39% dos estupros até 2009, de 17% a 27% em
2010–2013 e até 2,3% em 2014–2021; até 29% das lesões corporais dolosas em alguns anos até 2013; e de 9% a 13% dos
furtos de 2004 a 2006. Em roubos e em homicídios dolosos a diferença nunca passa de 2%. Uma alta entre esses anos pode
ser só a mudança do lugar onde o caso era contado.

## Lacunas e quebras de série

Mês que não aparece no arquivo não foi publicado pela SSP: não é zero.

- `ESTUPRO` e `ROUBO - OUTROS`: em 2015 só novembro; nada em 2016; completos a partir de 2017.
- `ESTUPRO DE VULNERÁVEL`: começa em 2016, mas a SSP devolve zero de janeiro a agosto daquele ano, quando ainda não
  separava a categoria; completo a partir de 2017.
- `LESÃO CORPORAL SEGUIDA DE MORTE`: a SSP devolve só zeros de 2002 a 2009 e nada de 2010 a 2015; a série começa em
  2016, e também ali há só zeros até agosto.
- `HOMICÍDIO DOLOSO POR ACIDENTE DE TRÂNSITO` e o número de vítimas dele: a SSP devolve só zeros de 2002 a 2010 e, em
  2011, linhas de só duas delegacias; completos a partir de 2012.
- `ROUBO DE CARGA`, `ROUBO A BANCO` e os totais estão completos desde 2002.
- A Lei 12.015 (agosto de 2009) ampliou a definição de estupro.
- Em algumas linhas antigas, quase todas de 2004 a 2007, a SSP publica menos vítimas do que ocorrências.
- 2020 foi afetado pela pandemia.

São registros de boletins de ocorrência, não todos os crimes que acontecem.

## Fontes e licença

- Ocorrências: Secretaria da Segurança Pública do Estado de São Paulo (SSP-SP), estatísticas mensais por delegacia.
- Áreas das delegacias e distritos: GeoSampa, Prefeitura de São Paulo (CC BY-SA 4.0).
- População: IBGE, Censo Demográfico 2022, agregados por setor censitário.

Os dados derivados deste pacote estão sob a licença [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br).
Projeto independente, sem vínculo com a SSP-SP.

## Como citar

Dados de Crimes São Paulo. *Ocorrências criminais por delegacia na cidade de São Paulo, 2002–2026*.
Dados até novembro de 2026. Disponível em: https://dadoscrimesp.com.br/dados/
