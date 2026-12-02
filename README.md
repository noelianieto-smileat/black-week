# Informe Black Week 2026 · Smileat

Informe visual de resultados de la campaña Black Week en **España, Portugal e Italia**
(Meta Ads, Google Ads y Google Analytics 4), con la identidad de marca de Smileat
(colores de la guía, tipografías Nunito y Montserrat, personajes).

## Qué contiene

```
├── index.html              ← el informe (ábrelo con doble clic)
├── assets/
│   ├── css/style.css       ← estilos de marca (colores y tipografías en :root)
│   └── img/                ← creatividades en miniatura y personajes
├── data/                   ← resúmenes en CSV (UTF-8, decimales con punto)
│   ├── meta_ads_resumen.csv
│   ├── google_ads_resumen.csv
│   ├── ga4_canales.csv
│   └── ga4_top_productos.csv
└── .nojekyll
```

El informe no necesita instalar nada: es HTML + CSS puros, sin librerías externas.
Solo carga las tipografías Nunito y Montserrat desde Google Fonts (si no hay conexión,
usa tipografías del sistema).

## Cómo subirlo a GitHub

1. Crea un repositorio nuevo y sube todo el contenido de esta carpeta.
2. **Verlo online (opcional):** *Settings → Pages → Deploy from a branch → `main` / `(root)`*.
   El informe quedará en `https://<usuario>.github.io/<repositorio>/`.

> ⚠️ **Datos confidenciales.** El informe incluye inversión, ventas y resultados reales.
> GitHub Pages publica la web de forma **abierta**, aunque el repositorio sea privado
> (salvo en planes Enterprise). Si no quieres que sea público, no actives Pages:
> deja el repositorio privado y abre `index.html` en local.

## Sacar un PDF

Abre `index.html` en Chrome → *Imprimir* → *Guardar como PDF* (activa «Gráficos de fondo»).
El diseño ya incluye estilos de impresión.

## Periodos y fuentes

| Fuente | España | Portugal | Italia |
|---|---|---|---|
| Meta Ads | 22–30 nov | 1–30 nov | 1–30 nov |
| Google Ads | 24–30 nov (Demand Gen y PMax «Black Week») | 22–30 nov (PMax «Black Week») | – |
| GA4 | 22–30 nov | 22–30 nov | 22–30 nov (solo Meta) |

Cada plataforma atribuye las ventas a su manera, así que **sus cifras no coinciden ni se suman**.
Consulta la sección *Notas* del informe para el detalle.

## Cómo editarlo

- **Colores y fuentes:** variables al inicio de `assets/css/style.css`.
- **Textos y cifras:** directamente en `index.html`.
