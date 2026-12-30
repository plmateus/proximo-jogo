# Catálogo web — Próximo Jogo

Exportação do catálogo normalizado: 18.319 registros, um por jogo/plataforma,
em 30 plataformas. A base de curadoria permanece separada e inalterada.
O HTML local já foi integrado a esta exportação. As instruções de publicação,
carregamento e testes estão em `LEIA-ME-integracao-catalogo.md`, junto do HTML.

## Estrutura

```text
catalogo-web/
  manifest.json
  plataformas/<platform_id>.json
  detalhes/<platform_id>.json
  schemas/data.schema.json
  schemas/details.schema.json
  schemas/manifest.schema.json
```

Todos os arquivos de jogos são arrays JSON em UTF-8. Os dados estão compactos
para reduzir transferência; os schemas e este documento são legíveis.

### manifest.json

- `schema_version`: versão do formato da exportação.
- `catalog_version`: SHA-256 do catálogo normalizado que originou os arquivos.
- `generated_at`: data da exportação, não da pesquisa ou atualização das notas.
- `source`: nome, tamanho e hashes da origem, sem caminhos locais.
- `total_records` e `total_platforms`: contagens globais.
- `platforms`: ID, nome, quantidade de jogos, gêneros e caminhos de cada plataforma.
- `data` e `details` de cada plataforma: caminho relativo ao manifest, bytes e SHA-256.
- `genres`: frequência por jogo dentro da plataforma, não uma nota de preferência.
- `compatibility_platforms_without_records`: PC e Master System, previstos no schema
  de origem mas sem registros na seleção; não existem arquivos vazios para eles.
- `fields`: campos nas listas, nos detalhes e os que ficam só na curadoria.
- `schemas`: caminhos dos schemas desta exportação.

Não montar caminhos a partir dos nomes visíveis. Usar os caminhos fornecidos pelo
manifest, resolvidos em relação à URL do próprio manifest.

### Listas por plataforma

`plataformas/ps1.json`, por exemplo, contém IDs, títulos, plataforma, ano,
gêneros, temas, perspectiva, modos de jogo, duração, classificação indicativa,
avisos de conteúdo, capa e nota de referência. É o conjunto para montar cartões,
filtrar e calcular recomendações sem carregar descrições extensas.

Cada versão de um jogo mantém seu ID original. O mesmo título em duas plataformas
não deve ser fundido automaticamente. Os registros preservam a ordem relativa
da origem; isso não substitui a ordenação personalizada da aplicação.

### Detalhes por plataforma

`detalhes/ps1.json` contém o mesmo conjunto de IDs e a mesma ordem da lista de PS1.
Traz descrições, avaliações externas completas e os demais campos exportados que
não estão na lista leve: desenvolvedoras, publicadoras, visual, data de lançamento
e título de capa. Associar pelo ID, sem depender da posição no array.

Listas e detalhes, unidos pelo ID, recompõem todos os campos da origem exceto
`sources` e `research_note`. Esses dois campos de documentação ficam apenas na
base de curadoria e não são publicados nesta exportação. As notas externas
preservam seus endereços de fonte, escalas, tipos, quantidades e abrangências.

## Uso futuro na página

1. Buscar `manifest.json` e oferecer as plataformas com registros.
2. Buscar somente `data.path` das plataformas escolhidas, sem baixar todas por padrão.
3. Filtrar gêneros e demais características nos registros carregados, sem precisar
   duplicar o catálogo em arquivos por gênero.
4. Ao abrir os detalhes de um jogo, buscar `details.path` da plataforma, localizar
   seu ID e manter os dados em cache durante a navegação.
5. Ao mudar `catalog_version`, revalidar o cache dos arquivos. O SHA-256 de cada
   arquivo está disponível no manifest para conferência de integridade.

Nenhuma biblioteca externa é necessária para ler os arquivos; podem ser servidos
como arquivos estáticos. Testar via HTTP/HTTPS; o acesso por file:// pode restringir
o carregamento de JSON nos navegadores.

## Dados desconhecidos e limitações

- `null` e campos ausentes continuam desconhecidos; não foram preenchidos por inferência.
- As capas continuam vazias: usar a ilustração substituta da página.
- Há descrições em idiomas mistos e modos de jogo não informados ou parciais.
- Número de jogadores não confirma cooperação local ou competição online.
- Não tratar ausência de aviso como ausência comprovada de conteúdo.
- `reference_score` é a nota de referência da curadoria, não uma probabilidade
  personalizada nem necessariamente uma nota Metacritic.
- Os gêneros específicos foram mantidos; agrupar RPG de ação e RPG japonês sob
  um filtro amplo RPG exige uma regra separada na interface.
- Títulos, descrições e rótulos devem ser exibidos como texto, sem inserção direta
  em HTML sem escape.
- O manifest usa 30 plataformas reais. PC e Master System não têm candidatos.

## Reproduzir e conferir

Na pasta `Exercicios/Modulo 3`, o script `exportar_catalogo_web.py` gera a exportação
com Python 3, sem pacotes adicionais. Ele recusa substituir uma pasta existente.

```powershell
python .\exportar_catalogo_web.py --output .\catalogo-web-nova-versao
python .\exportar_catalogo_web.py --output .\catalogo-web --validate-only
```

A conferência verifica a base de origem, IDs, recomposição, ordem, plataformas,
contagens, gêneros, tamanhos e hashes dos arquivos. A validação de JSON Schema
com PowerShell 7 fica no script `validar-catalogo-web.ps1`, fora da pasta pública.

Para publicar posteriormente, copiar a pasta inteira `catalogo-web`, incluindo os
subdiretórios, para junto da página. O ZIP entregue contém essa mesma estrutura.
Não é necessário publicar o catálogo completo, auditorias ou scripts de geração.
