# Wake Residences · landing v7

Landing estática de **Wake Residences** (Wake BioHotel, Medellín). `index.html` está en la raíz y se puede servir tal cual o publicar con GitHub Pages.

El dossier comercial corregido para agencias está en `Wake_Residences_Dossier_Agencias_2027.pdf`.

## Estructura

```
.
├── index.html              # Página principal (v7)
├── assets/
│   ├── portal.css          # Estilos
│   ├── portal.js           # Comportamiento (acordeones y barra móvil)
│   ├── wake_residences_lockup.svg
│   ├── fonts2/             # Lora y PP Neue Montreal (woff)
│   ├── webp/               # Imágenes optimizadas usadas por la landing
│   ├── press/              # Logos de prensa
│   ├── raw/                # Fuentes de imagen
│   └── fonts/              # Fuentes de versiones anteriores
├── SEO.md                  # Notas de SEO
├── BRAND_TIPOGRAFIA.md     # Tipografía y color
└── README.md
```

Las rutas de la página son relativas (`assets/...`), así que el sitio funciona en la raíz del dominio o en un subdirectorio.

## Vista previa local

Desde la raíz del repositorio:

```bash
python3 -m http.server 8080
```

Abre [http://localhost:8080](http://localhost:8080).

También puedes abrir `index.html` directamente en el navegador; un servidor local reproduce mejor las rutas relativas.

## GitHub Pages

1. En GitHub, abre **Settings → Pages**.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama **`main`** y la carpeta **`/` (root)**.
4. Guarda. El sitio queda en `https://andreaagudelo-gif.github.io/wake-residences/`.

GitHub Pages sirve `index.html` de la raíz de `main`. Tras el primer despliegue, cada push a `main` actualiza el sitio.
