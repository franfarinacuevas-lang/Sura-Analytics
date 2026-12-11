# Análisis de prensa · Seguros SURA vs. industria aseguradora

Dashboard estático (un solo `index.html`) elaborado por ALTA Comunicación para Seguros SURA.

## Actualizar los datos
1. En la grilla de Google Sheets, hoja "analisis": Archivo › Descargar › Valores separados por comas (.csv).
2. En `index.html`, busca `INICIO BLOQUE DE DATOS` y pega el CSV completo (con encabezados) dentro de `<script id="datos" type="text/csv">`.
3. Cambia `fechaCorte` en `<script id="config">` (formato DD-MM-AAAA).
4. Guarda y sube el cambio a la rama `main`: Vercel publica solo.

## Logos
Pon los archivos oficiales en `img/` (`logo-sura.png`, `logo-alta.png`) y reemplaza los recuadros "logo-slot" del HTML, como indica el comentario `LOGOS`.
