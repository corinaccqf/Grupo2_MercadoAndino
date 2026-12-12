# Mercado Andino — paquete de entrega

Práctica de modelamiento y visualización de la información.
Todos los archivos están en esta carpeta: `11_12_2026/`.

## Archivos

| Archivo                                                                                                                                          | Contenido                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| `Grupo#_MercadoAndino.ipynb`                                                                                                                     | Cuaderno de Colab ejecutado, con las tres tablas, validaciones, gráficos y fichas.            |
| [ventas_mensuales_categoria.csv](https://raw.githubusercontent.com/corinaccqf/Grupo2_MercadoAndino/main/data/ventas_mensuales_categoria.csv)     | Tabla 1 local de respaldo: ventas mensuales por categoría, 60 filas. El cuaderno no la usa.   |
| [entregas_ciudad.csv](https://raw.githubusercontent.com/corinaccqf/Grupo2_MercadoAndino/main/data/entregas_ciudad.csv)                           | Tabla 2 local de respaldo: acumulado del semestre por ciudad, 8 filas. El cuaderno no la usa. |
| [canales_adquisicion_clientes.csv](https://raw.githubusercontent.com/corinaccqf/Grupo2_MercadoAndino/main/data/canales_adquisicion_clientes.csv) | Tabla 3 local de respaldo: acumulado del semestre por canal, 5 filas. El cuaderno no la usa.  |
| `grafico_directorio.png`                                                                                                                         | Gráfico Matplotlib para el directorio, 300 dpi.                                               |
| `grafico_comite.png`                                                                                                                             | Gráfico Seaborn para el comité de calidad, 300 dpi.                                           |
| `grafico_directorio_gris.png`                                                                                                                    | Prueba del gráfico 1 en escala de grises.                                                     |
| `grafico_comite_gris.png`                                                                                                                        | Prueba del gráfico 2 en escala de grises.                                                     |
| `tablero_gerencia.html`                                                                                                                          | Tablero Plotly interactivo, con Plotly embebido para abrir sin internet.                      |
| `tablero_gerencia.png`                                                                                                                           | Captura del tablero para el informe.                                                          |
| `Grupo#_MercadoAndino_Informe.docx`                                                                                                              | Informe editable con portada, hallazgos, gráficos y fichas.                                   |
| `Grupo#_MercadoAndino_Informe.pdf`                                                                                                               | Informe final en PDF.                                                                         |
| `Grupo#_MercadoAndino.pptx`                                                                                                                      | Presentación de 7 diapositivas para la defensa.                                               |

## Placeholders

Reemplazar antes de entregar:

- `Grupo#` → número del grupo, también en los nombres de archivo.
- `GONZALO MAYTA MAMANI` → analista de datos.
- `ALFREDO MARTIN VELASQUEZ CALIZAYA` → responsable Matplotlib.
- `DENISSE MARIN AYALA` → responsable Seaborn.
- `CORINA COLQUE FLORES` → responsable Plotly.
- `ANA KAREN GUTIERREZ HURTADO` → diseño y narrativa.

Sugerencia: usar Buscar y reemplazar en el cuaderno, el DOCX y el PPTX. Si cambian el DOCX, vuelvan a exportar el PDF.

## Fuente remota de datos

El cuaderno lee las tres tablas desde GitHub raw. No hay que subir CSV.

| Tabla                  | URL                                                                                                            |
| ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| Ventas mensuales       | `https://raw.githubusercontent.com/corinaccqf/Grupo2_MercadoAndino/main/data/ventas_mensuales_categoria.csv`   |
| Entregas por ciudad    | `https://raw.githubusercontent.com/corinaccqf/Grupo2_MercadoAndino/main/data/entregas_ciudad.csv`              |
| Canales de adquisición | `https://raw.githubusercontent.com/corinaccqf/Grupo2_MercadoAndino/main/data/canales_adquisicion_clientes.csv` |

Los archivos remotos usan separador `;`, codificación Latin-1 y meses en minúscula. El cuaderno normaliza `sept-26` a `Sep-26`; sin eso, la validación del semestre falla.

## Cómo ejecutar en Colab

1. Abrir `Grupo#_MercadoAndino.ipynb` en Google Colab.
2. `Runtime` → `Run all`.
3. Verificar que las tres validaciones pasen y que se generen:
   - `grafico_directorio.png`
   - `grafico_comite.png`
   - `tablero_gerencia.html`
4. Descargar los archivos desde el panel de archivos de Colab.

El cuaderno necesita conexión a internet para leer los CSV remotos. Los CSV locales quedan como respaldo, pero el cuaderno no los consume.

## Cómo ejecutar localmente

```bash
pip install pandas numpy matplotlib seaborn plotly pillow jupyter
jupyter notebook "Grupo#_MercadoAndino.ipynb"
```

Ejecutar todas las celdas en orden. Se necesita conexión a internet para la carga desde GitHub. No es necesario abrir el cuaderno desde una carpeta específica.

## Historia y decisiones

**Historia:** el crecimiento de Mercado Andino no es sostenible: las devoluciones de Electrónica y las entregas de El Alto están deteriorando la calificación; antes de ampliar publicidad hay que corregir el servicio, y el presupuesto adicional rinde más en redes sociales.

**Decisiones 2027**

1. Reducir devoluciones en Electrónica; investigar producto, proveedor y empaque.
2. Auditar la última milla en El Alto; evaluar un centro de distribución con datos de costo.
3. Asignar el presupuesto incremental a redes sociales, con prueba de saturación.

## Datos y unidades

- `ventas` e `inversion`: miles de bolivianos.
- `visitas`: miles de visitas.
- `devoluciones`, `entregas_a_tiempo`, `conversion_pct`: porcentajes.
- `calificacion`: 1 a 5.
- `cac_bs`: bolivianos por cliente nuevo.
- `reclamos_1000`: reclamos por 1.000 pedidos.

Periodos:

- Tabla 1: diciembre 2025 a noviembre 2026.
- Tablas 2 y 3: semestre junio–noviembre 2026.
- Las tres tablas deben sumar 22.120 pedidos en el semestre; el cuaderno lo valida.

## Controles de calidad

- PNG a 300 dpi.
- Versión en escala de grises para detectar dependencia del color.
- Paleta azul/naranja/gris; sin rojo/verde.
- Títulos con conclusión, no nombres de variables.
- Hover de Plotly con pedidos, CAC, conversión y visitas.
- HTML con Plotly embebido.
- Validaciones de dimensiones, nulos, rangos y suma de pedidos.

## Límites que se deben defender

- n = 8 ciudades: correlación ecológica; no causalidad.
- Promedios por ciudad ocultan variación interna.
- Reclamos absolutos confunden volumen con calidad; se usa la tasa por 1.000.
- El CAC es promedio, no marginal; probar saturación.
- Sin datos de costo de un centro de distribución, la recomendación es evaluar o pilotear.
- Los datos son un extracto de clase; no usar datos reales de clientes.

## Nota sobre los nombres con `#`

En la terminal, escribir los nombres entre comillas:

```bash
ls "Grupo#_MercadoAndino.ipynb"
```

Al renombrar, cambiar `#` por el número del grupo.
