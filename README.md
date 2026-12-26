# Porta tarjeta modular

Funda rígida para una tarjeta de acceso, con accesorios intercambiables que entran en un riel trasero, y una funda aparte que abraza la correa de una mochila. Diseño de Newton Labs, gratis para descargar, imprimir y modificar.

![Render del modelo](img/modelo.png)

> **Estado:** las piezas 1 a 5 están impresas y validadas por Newton Labs. **Las piezas 6 a 8 son prototipos, aún sin validar en una impresión real.** Las resistencias son estimaciones de cálculo, no ensayos de carga.

## Piezas

| Archivo | Función | Estado | Paredes | Relleno | Capa |
|---|---|---|---|---|---|
| `1_Funda` | Vertical y cerrada; ranura trasera para sacar la tarjeta con el pulgar | Validada | 3 | 40 % | 0,16 mm |
| `2_Mosqueton` | Gancho con gatillo flexible | Validada | 5 | 80 % | 0,16 mm |
| `3_Clip_cinturon` | Clip para cinturón o bolsillo | Validada | 4 | 60 % | 0,16 mm |
| `4_Ojal_cordon` | Ojal para cinta, cordón o yoyo retráctil | Validada | 4 | 60 % | 0,16 mm |
| `5_Gancho_pared` | Gancho para dejarla junto a la puerta | Validada | 4 | 40 % | 0,20 mm |
| `6_Mosqueton_chico` | Mosquetón de 55 mm, para trabillas y argollas de hasta unos 5 mm | Prototipo | 5 | 80 % | 0,16 mm |
| `7_Soporte_boton` | Soporte para correa de mochila; la funda entra de lado y se suelta con un botón | Prototipo | 4 | 60 % | 0,16 mm |
| `8_Funda_mochila` | Funda independiente de doble capa que abraza la correa, con pestillo corredizo | Prototipo | 3 | 40 % | 0,16 mm |

Tarjeta: 85,6 × 54 × 1 mm. El espesor es un parámetro del código fuente.

Las piezas 2, 3, 4, 6 y 7 usan el riel de `1_Funda`. La pieza 8 no lleva riel ni accesorios.

## Para mochila

Las piezas 7 y 8 están dimensionadas para una correa de **26,8 mm de ancho y 1 mm de espesor**, en vertical. En ambas la correa entra por el costado, sin enhebrar la punta.

### Soporte con botón (`7_Soporte_boton`)

Una sola pieza que queda fija en la correa. Conviene si quieres sacar la funda seguido.

1. Hunde el brazo y aparta el pestillo a la vez; luego levanta el brazo.
2. Desliza la correa por el costado y cierra hasta el clic.
3. Mete la funda de lado. Para sacarla, aprieta el botón hacia la correa.

![Soporte con botón](img/soporte_boton.png)

[Ver el corte del mecanismo](img/soporte_boton_corte.png)

### Funda para mochila (`8_Funda_mochila`)

La correa pasa entre la funda y una segunda capa del mismo tamaño. Conviene si la tarjeta se queda siempre en la mochila y solo la acercas al lector.

1. Sube el pestillo y abre la segunda capa.
2. Pasa la correa por el costado y cierra hasta el clic.
3. Baja el pestillo para bloquear.

![Funda para mochila](img/funda_mochila.png)

[Ver los pasos](img/funda_mochila_uso.png) · [Ver el corte del cierre](img/funda_mochila_corte.png)

## Impresión

- Diseñado para PETG, boquilla de 0,4 mm y cama de 180 × 180 mm (Bambu Lab A1 mini).
- Usa la orientación de los archivos. Las piezas 1 a 5 suman unos 62 g; la 6, unos 6 g; la 7, unos 12 g; y la 8, unos 38 g.
- Sin soportes, salvo `7_Soporte_boton`: los necesita en el canal del riel y su 3MF ya los activa. Retíralos por completo.
- Agrega un borde (brim) de 5 mm a las piezas 1, 5 y 8.
- `7_Soporte_boton` y `8_Funda_mochila` salen con sus partes móviles ya montadas. Muévelas con suavidad la primera vez.
- Imprime primero la funda y el mosquetón para comprobar el ajuste. La holgura del riel es de 0,25 mm (`fit`).

## Carpetas

- `3mf/`: listos para laminar, por pieza. `Placa_completa.3mf` reúne solo las piezas 1 a 5.
- `stl/` y `step/`: para otros laminadores y programas CAD.
- `fuente/`: código paramétrico en Partdown. La funda para mochila está en `fuente/funda_mochila/`.
- `img/`: renders y cortes.

## Límites y advertencias

- Todas las piezas son solo para la tarjeta. No sirven para cargar peso ni como elemento de seguridad.
- Las piezas para mochila no se sueltan al tirar.
- No lleves nada de esto colgando cerca de equipos rotativos. Al cuello, usa solo un cordón que se suelte al tirar.
- Prueba la lectura de la tarjeta dentro de la funda antes de depender de ella.
- Ningún profesional calificado ha revisado el diseño.

## Créditos

Diseño de Newton Labs, modelado con asistencia de IA (Claude).

## Licencia

[Creative Commons Atribución 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es).
