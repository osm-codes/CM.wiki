

## Grade versão 1

Conforme  `osmCode_definition` do arquivo [`conf.yaml`](https://github.com/osm-codes/CM/blob/main/conf.yaml#L37) foram fixadas as seguintes convenções:
```yaml 
  srid: 102022
  grid_xy_origin: -1745000 170000
  grid_cell_side: 262144
  grid_lc: 4 6
  grid_l0_cell: 00 01 02 03 10 11 12 20 21 22 31 32 42 52
  grid_l0_cell_sci_base: b c d e 8 9 a 5 6 7 3 4 2 1
  eez_in_l0_coverage: no
  territorial_sea_in_l0_coverage: no
  sci_base: 16h
  sci_sep: +
  sci_size_min: 1
  sci_size_max: 10
```

A projeção identificada por `srid=102022` corresponde à [Albers Africa](https://epsg.io/102022) (com elipsoide WGS84). Nesta projeção o ponto  `grid_xy_origin` corresponde à origem do sistema métrico convensionado para Camarões. É onde vai ser encaixado o canto inferior direito da célula *L0* inferior direita.    

![image](https://github.com/osm-codes/CM/assets/1651447/c37afd69-9de9-486c-84a8-e67b1aca9724)

As células *L0* podem ser identificadas pelas coordendas *ij*, com *i* representando a linha (de baixo para cima) e *j* a coluna (da esquerda para a direita). Por exemplo a célula com *ij*=21 corresponde à linha 2 e coluna 1. O tamanho do lado dessas células *L0* é `grid_cell_side=262144` (em metros). O conjunto de células eleitas como "cobertura *L0* de Camarões" é dado por `grid_l0_cell` (achuradas na ilustração). Por fim, o batismo base16 dessas células de cobertura é indicado por `grid_l0_cell_sci_base`, que corresponde ao primeiro dígito dos geocódigos científicos de Camarões.

## Grade versão 2
Tal como na Colômbia, não existe um padrão nacional de igual-área, principalmente porque padrão UTM já adotado para outras finalidades, mesmo não sendo igual-área, tem baixa distorção de área na região equatorial (onde se localizam Camarões e Colômbia). 

A República de Camarões é coberta por duas [zonas UTM padrão](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system#UTM_zone), a zona 32, sobre mais de 90% do território; e a zona 33.  O identificador da zona 32 é [epsg:32632](https://epsg.io/32632). 

Reaproveitando a versão 1, apenas o parâmetro `grid_xy_origin`  precisa ser revisado. Podemos traduzir as coordenadas do ponto origem para a nova projeção: 

```sql
SELECT round(st_x(g)) x, round(st_y(g)) y
FROM (
  SELECT ST_Transform(  ST_SetSRID(ST_MakePoint(-1745000, 170000), 102022),  32632)
) t(g); -- 408593 | 164150
```
O resultado tolera ajuste de uma centena de metros, de modo que podemos ainda arredondar para `grid_xy_origin: 408600 164150`. Daí em diante, mantendo o mesmo tamanho de célula, `grid_cell_side: 262144`, reobtemos a mesma grade.

Disso resultou a seguinte proposta inicial, inspirada na versão 1:

```yaml 
  srid: 32632
  grid_xy_origin: 408600 164150
  grid_cell_side: 262144
  grid_lc: 4? 6?
  grid_l0_cell: 00 01 02 03 10 11 12 20 21 22 31 32 42 52
  grid_l0_cell_sci_base: b c d e 8 9 a 5 6 7 3 4 2 1
  eez_in_l0_coverage: no
  territorial_sea_in_l0_coverage: no
  sci_base: 16h
  sci_sep: +
  sci_size_min: 1
  sci_size_max: 10
```
Resultado da aplicação direta e depois seleção mais adequada da cobertura, corrigindo `grid_l0_cell`:

![image](https://github.com/osm-codes/CM/assets/1651447/5801f6cc-8983-421b-a8c2-1d8736a1f81d)

