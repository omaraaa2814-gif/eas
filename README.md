# Lector de Códigos

PWA móvil inspirada en iOS, creada para leer códigos QR y códigos de barras desde la cámara o desde una imagen, guardar un historial local y funcionar como aplicación instalada.

## Funciones
- Cámara trasera con lector QR/códigos de barras.
- Lectura desde imagen.
- Entrada manual.
- Historial local, búsqueda y favoritos.
- Abrir enlaces, copiar y compartir.
- Temas Sistema / Claro / Oscuro.
- Exportar e importar backup JSON.
- PWA instalable y App Shell offline.
- Diseño mobile-first con safe areas para iPhone.

## Privacidad
El historial se almacena localmente en el navegador mediante LocalStorage. No existe cuenta ni backend. La cámara se procesa en el dispositivo.

## Compatibilidad y lector
La app usa `html5-qrcode` para maximizar compatibilidad en Safari/iOS y otros navegadores. El archivo se obtiene desde un CDN en el primer uso y el Service Worker intenta almacenarlo para reutilización posterior. Por ello, la primera apertura debe hacerse con Internet.

## GitHub Pages
1. Crea un repositorio, por ejemplo `Lector-de-Codigos`.
2. Sube **el contenido de esta carpeta** a la raíz del repositorio.
3. GitHub → Settings → Pages.
4. Source: `Deploy from a branch`.
5. Branch: `main` y carpeta `/ (root)`.
6. Abre `https://TU-USUARIO.github.io/Lector-de-Codigos/`.

Todas las rutas son relativas y están preparadas para un subdirectorio de GitHub Pages.

## iPhone
Abre la URL en Safari → Compartir → **Añadir a pantalla de inicio** → Añadir. Para usar la cámara, acepta el permiso cuando Safari lo solicite.

## Desarrollo local
Sirve la carpeta mediante un servidor HTTP local. Los Service Workers no funcionan correctamente abriendo `index.html` directamente con `file://`.

Ejemplo con Python:
```bash
python -m http.server 8080
```

## Estructura
```text
Lector-de-Codigos/
├── index.html
├── manifest.webmanifest
├── service-worker.js
├── README.md
├── css/app.css
├── js/app.js
└── assets/icons/
```

## Notas
- La cámara web requiere HTTPS; GitHub Pages ya lo proporciona.
- Safari/iOS no habilita por defecto la API `BarcodeDetector`, por eso esta app no depende de ella.
- Los datos pueden perderse si se borran los datos del sitio o el sistema elimina almacenamiento; usa Exportar backup para información importante.
