# Impact Lab · CDMX 01 — dashboard

Sitio estático con el dashboard del **Impact Lab CDMX 01** (18 de abril, 2026): ranking de 10 oportunidades sobre datos abiertos de la Ciudad de México, scoring en 5 dimensiones (impacto · datos · factibilidad · accesibilidad · frescura), timeline animado y diagrama de arquitectura del MCP.

🌐 Live: <https://csar-dev.github.io/impact-lab-cdmx-site/>
_(ajusta la URL a tu usuario/org de GitHub después de publicar)_

## Contenido

| Ruta | Qué es |
|---|---|
| [`index.html`](./index.html) | Dashboard principal — ranking, KPIs, tabla comparativa, modales de *score* y *uso del MCP*. |
| [`timeline.html`](./timeline.html) | Timeline interactivo con reproductor (28 frames, ene 2024 → abr 2026). Muestra cómo cambia el ranking a medida que llegan o envejecen los datos. |
| [`arquitectura.html`](./arquitectura.html) | Diagrama del MCP `cdmx-mcp`: arquitectura, flujo de consumo de tokens (Anthropic vs. AWS AgentCore) y tabla de costos por componente. |

Todo es **HTML+JS+CSS puro** — ni build step, ni backend. Las librerías (ECharts, Chart.js, Mermaid) se cargan desde CDN. Las fuentes (Fraunces + Inter Tight) vienen de Google Fonts.

## Publicar en GitHub Pages

### Opción 1 — automática (recomendada)

El repo trae listo `.github/workflows/pages.yml` que publica el sitio en cada push a `main`.

```bash
# 1. Crear el repo en GitHub (vacío, sin README)
# 2. Desde esta carpeta:
git init -b main
git add .
git commit -m "Initial commit — Impact Lab CDMX dashboard"
git remote add origin https://github.com/<tu-usuario>/impact-lab-cdmx-site.git
git push -u origin main
```

Luego, en `Settings → Pages` del repo en GitHub:
- **Source**: `GitHub Actions`
- _(no hace falta elegir branch — el workflow lo hace solo)_

Una vez pushees a `main`, el workflow corre en ~40 s y el sitio aparece en `https://<tu-usuario>.github.io/impact-lab-cdmx-site/`.

### Opción 2 — servido desde branch

Si prefieres saltarte Actions:

- `Settings → Pages → Source: Deploy from a branch`
- Branch: `main`, Folder: `/ (root)`

GitHub Pages detecta `index.html` y publica directo. El archivo `.nojekyll` asegura que no intente procesar nada con Jekyll.

### Dominio personalizado (opcional)

Para usar `rohan.mx` o un subdominio propio:

1. Crea un archivo `CNAME` en la raíz con tu dominio: `echo "mi-dominio.com" > CNAME`
2. En tu DNS, apunta un CNAME a `<tu-usuario>.github.io`
3. `Settings → Pages → Custom domain`: pega el dominio, activa HTTPS.

## Desarrollo local

```bash
# Cualquier servidor estático sirve. Ejemplos:
python -m http.server 8000          # Python ≥3
npx serve .                         # Node
# Luego abre http://localhost:8000
```

No abras los HTML con `file://` — algunos navegadores bloquean `fetch` de las fuentes/CDNs bajo ese esquema.

## Créditos

- **Datos y análisis**: Impact Lab CDMX 01
- **MCP que alimenta los ejemplos**: [`cdmx-mcp`](../cdmx-mcp) — servidor Model Context Protocol con 9 tools sobre FGJ, 911, SIMAT, ECOBICI y DENUE. CKAN 2.10 + GBFS.
- Built by [rohan.mx](https://rohan.mx) · [csar.dev](https://csar.dev)

## Licencia

MIT.
