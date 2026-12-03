# ReurbLote

Ferramenta para o QGIS que extrai, de uma planta de loteamento em DXF, as informações usadas nos memoriais descritivos de lotes e gera os memoriais no modelo adotado pela COHAB-CT.

## Requisitos

- QGIS 3
- conexão com a internet, apenas se a consulta ao GeoCuritiba for usada.

## Instalação

1. Baixe o repositório em **Code → Download ZIP**.
2. No QGIS, abra **Complementos → Gerenciar e Instalar Complementos → Instalar a partir do ZIP**, escolha o arquivo baixado e clique em **Instalar Complemento**.

O ReurbLote aparece no menu **Complementos → ReurbLote**.

## Planta padronizada

A planta de entrada deve estar em DXF, com lotes, quadras, ruas e terrenos confrontantes desenhados como polilinhas fechadas, cada grupo em uma camada própria, e com um rótulo de texto dentro de cada polígono.

O arquivo [`dados_teste/MParolins_PADRAO.dxf`](dados_teste/MParolins_PADRAO.dxf) é a planta usada nos testes e serve de modelo. Nela, as camadas são:

| Elemento | Camada dos polígonos | Camada dos rótulos | Exemplo de rótulo |
|---|---|---|---|
| Lotes | `LOTES_POL` | `TXTNLOTE` | `Lote 11` |
| Quadras | `QUADRAS_POL` | `TXTNUMQUADRA` | `Q7-B` |
| Ruas | `RUAS_POL` | `TXTRUAS` | `TRAVESSA A (S 266 K)` |
| Terrenos confrontantes | `CONFRONTANTES_POL` | `CONFRONTANTE` | `002.000` |

Os nomes das camadas podem ser outros, pois elas podem ser escolhidas na janela do ReurbLote.

## Como usar

1. Abra o ReurbLote pelo menu **Complementos → ReurbLote**
2. Em **Selecionar DXF**, escolha a planta e o sistema de coordenadas em que ela foi desenhada
3. Em **Camadas de Dados**, marque as camadas de polígonos e de rótulos
4. Marque **Consultar o GeoCuritiba** se o loteamento estiver em Curitiba. Para essa consulta, a planta deve estar em SIRGAS 2000 / UTM 22S
5. Em **Dados Gerais**, preencha Planta, Bairro, Arquiteto(a), CAU e Carimbo. O Carimbo é usado como título de cada memorial
6. Em **Saída**, escolha onde salvar o GeoPackage e o DOCX dos memoriais
7. Clique em **Gerar Memoriais**

Ao final, a camada de lotes é adicionada ao mapa.

## Resultados

- **DOCX** com um memorial descritivo por página, no modelo da COHAB-CT. Os campos que não puderam ser preenchidos aparecem como `[PREENCHER]`, em vermelho.
- **GeoPackage** com a camada `lotes`: a geometria de cada lote e, na tabela de atributos, as informações do memorial (quadra, lote, área, perímetro, vértices, lados, confrontantes, rua da frente, número predial, indicação fiscal, forma, distância até a esquina e o texto do memorial).

## Autoria

Maíra T. de Camargo, Universidade Federal do Paraná (UFPR).
