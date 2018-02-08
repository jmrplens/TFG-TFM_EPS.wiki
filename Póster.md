En esta página se describe la plantilla del póster. El funcionamiento es similar a la plantilla del documento del TFG/TFM aunque con solo un archivo (no tiene capítulos).

La clase de documento es `tikzposter` (<a href="http://osl.ugr.es/CTAN/graphics/pgf/contrib/tikzposter/tikzposter.pdf">manual</a>). Incluye un sistema de columnas y bloques para facilitar el diseño de contenido para iniciados en LaTeX, aunque para los que tengan algunos conocimientos de `TikZ` (<a href="http://osl.ugr.es/CTAN/graphics/pgf/base/doc/pgfmanual.pdf">manual</a>) pueden realizar todo el contenido libremente. Existe mucha información en la red sobre TikZ que se puede aprovechar para adaptar contenidos encontrados en la web en el póster.


## Índice
<!-- MarkdownTOC -->

- [Carácteristicas](#car%C3%A1cteristicas)
- [Uso](#uso)
	- [Columnas y bloques](#columnas-y-bloques)
	- [Selección de colores y estilos](#selecci%C3%B3n-de-colores-y-estilos)
	- [Elementos gráficos](#elementos-gr%C3%A1ficos)
	- [Archivos include](#archivos-include)
- [Ejemplos de conjuntos de estilos](#ejemplos-de-conjuntos-de-estilos)

<!-- /MarkdownTOC -->

## Carácteristicas

## Uso

### Columnas y bloques

### Selección de colores y estilos

### Elementos gráficos
Se han añadido algunos comandos para añadir elementos gráficos para mostrar ejemplos de lo que se puede hacer, es posible que en un futuro se añadan más para facilitar más el trabajo.

#### Flecha de caja

#### Flecha superpuesta

### Archivos include

## Ejemplos de conjuntos de estilos

A continuación se muestra el resultado para diferentes estilos elegidos:

| Tipo | Estilos           | Resultado |
|------|-------------------|-----------|
| `1`  | `\estilobloque{Envelope}`<br>`\useinnerblockstyle{Default}`<br>`\usenotestyle{Default}`<br>`\usebackgroundstyle{GradienteInferior}`<br>`\usecolorstyle{Elena}` | <p align="center"><img src="http://jmrplens.com/GitHub_TFGTemplate/Poster1.png" width="50%"></img></p>|
| `2`  | `\estilobloque{TFGTFM}`<br>`\useinnerblockstyle{Basic}`<br>`\usenotestyle{Sticky}`<br>`\usebackgroundstyle{TFGTFM}`<br>`\usecolorstyle{Britain}` | <p align="center"><img src="http://jmrplens.com/GitHub_TFGTemplate/Poster2.png" width="50%"></img></p>|
| `3`  | `\estilobloque{Barra}`<br>`\useinnerblockstyle{Envelope}`<br>`\usenotestyle{Gradiente}`<br>`\usebackgroundstyle{Vacio}`<br>`\usecolorstyle{Qacolor}` | <p align="center"><img src="http://jmrplens.com/GitHub_TFGTemplate/Poster3.png" width="50%"></img></p>|
| `4`  | `\estilobloque{TornOut}`<br>`\useinnerblockstyle{TFGTFM}`<br>`\usenotestyle{Gradiente}`<br>`\usebackgroundstyle{Rayos}`<br>`\usecolorstyle{Germany}` | <p align="center"><img src="http://jmrplens.com/GitHub_TFGTemplate/Poster4.png" width="50%"></img></p>|