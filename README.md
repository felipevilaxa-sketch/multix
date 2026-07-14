# Multi X — Prototipo de propuesta visual (Home · Contacto · Inversionistas)

Prototipo estático de **dirección de arte y estructura** para 3 páginas del sitio de Multi X, construido para presentar y vender el proyecto de rediseño. No es el sitio final ni tiene backend: es HTML/CSS/JS puro, pensado para abrirse en el navegador o publicarse en GitHub Pages en minutos.

## Qué resolvimos y por qué

- **Fidelidad:** alta en Home (la página que "vende" la dirección visual), más simple en Contacto e Inversionistas (foco en estructura y jerarquía de información).
- **Paleta:** evolución de la identidad azul institucional actual de Multi X, sumando el coral/salmón como acento vivo — es, literalmente, el color del producto — y un tono champagne/oro reservado para Inversionistas (señal de "compañía listada").
  > Los hex exactos (`css/tokens.css`) son una aproximación premium sobre la marca actual. Deben ajustarse al manual de marca real de Multi X antes de cualquier entrega final.
- **Contenido:** texto real de Multi X (historia, cifras, marcas Arka y Latitude 45, estructura de Inversionistas, contacto comercial) reorganizado y reescrito con foco editorial, no contenido de relleno.
- **Hilo visual:** un sistema de coordenadas geográficas (latitud/longitud) conecta las 3 páginas — coherente con que la marca ya tiene un producto llamado *Latitude 45* y con que la ventaja real de la empresa es, literalmente, dónde está ubicada (Región de Los Lagos a Magallanes).
- **Fotografía:** se usan *photo-slots* (marcadores de posición estilizados con etiqueta) en vez de imágenes reales, para no usar fotografía de terceros sin licencia. En el proyecto final estos espacios se reemplazan por el banco de imágenes del cliente.
- **Certificaciones:** se muestran como badges tipográficos (ASC, BAP 4★, DJSI, ABF), no como logos de terceros.
- **Formulario de contacto:** es visual/no funcional (`onsubmit="return false"`), para representar el flujo sin comprometerse a una integración real en esta etapa.

## Estructura

```
multix-prototype/
├── index.html            → Home
├── contacto.html         → Contacto
├── inversionistas.html   → Inversionistas (Relación con Inversionistas)
├── css/
│   ├── tokens.css        → paleta, tipografía, escala (design tokens)
│   ├── base.css          → reset + tipografía base + fuentes (Google Fonts)
│   ├── layout.css        → nav, footer, utility bar
│   └── components.css    → hero, cards, forms, badges, etc.
└── js/
    └── main.js           → menú móvil + tabs del formulario de contacto
```

Sin dependencias ni build step: es HTML plano. Las fuentes (Fraunces, Manrope, IBM Plex Mono) se cargan desde Google Fonts vía CDN.

## Cómo verlo

Abrir `index.html` directamente en el navegador, o servirlo con cualquier servidor estático:

```bash
npx serve .
```

## Cómo publicarlo en GitHub Pages

```bash
git init
git add .
git commit -m "Prototipo visual Multi X"
git branch -M main
git remote add origin <URL_DE_TU_REPO>
git push -u origin main
```

Luego, en el repo de GitHub: **Settings → Pages → Deploy from branch → main → / (root)**. En un par de minutos queda disponible en `https://<usuario>.github.io/<repo>/`.

## Siguiente paso si el cliente aprueba

Este prototipo es la propuesta de *look & feel*. El proyecto real de UX/UI incluiría: research y validación con usuarios, arquitectura de información completa del sitio, fotografía profesional real, sistema de diseño documentado y componentes de producción (React u otro stack), y pruebas de usabilidad — no solo estas 3 páginas.
