# PetCare MVP

Prototipo funcional para explorar servicios de cuidado de mascotas, consultar detalles, registrar una solicitud y revisar solicitudes guardadas en este navegador.

## Abrir

1. Instala/usa Python 3.
2. Abre una terminal dentro de esta carpeta.
3. Ejecuta `python -m http.server 8000`.
4. Abre `http://localhost:8000` en el navegador.

El servidor sólo sirve archivos estáticos localmente. No hay backend, autenticación ni base de datos compartida. Las solicitudes se almacenan en localStorage del navegador y no se sincronizan entre dispositivos. Los perfiles y precios son datos ficticios para demostración. Usa datos de prueba, no datos personales reales.

## Archivos

- `index.html`: estructura y textos de la interfaz.
- `styles.css`: UIKit, colores, tipografía y adaptación a pantalla.
- `app.js`: filtros, fichas, formulario y persistencia local.

## Publicar en GitHub

Crea un repositorio vacío y, desde esta carpeta, ejecuta:

```sh
git init
git add .
git commit -m "Implementa MVP inicial de PetCare"
git branch -M main
git remote add origin URL_REAL_DEL_REPOSITORIO
git push -u origin main
```

Reemplaza `URL_REAL_DEL_REPOSITORIO` por la dirección HTTPS o SSH que GitHub te muestre. Luego pega la URL real en la documentación de Actividad 3. Si lo publicas con GitHub Pages, el almacenamiento local seguirá siendo distinto para cada navegador/dispositivo.
