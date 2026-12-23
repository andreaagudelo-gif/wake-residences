# SEO · Wake Residencial (prototipo solo Wake BioHotel) · 15 dic 2026

Prototipo: /workspace/wake_residencial_v2/index.html. No se publica nada desde aquí: el sitio en vivo lo implementa Contravía a partir de este documento.

## 1. Palabras clave (evidencia: autocompletado de Google, gl=co, 15 dic 2026; sin volúmenes)
Consultas que Google sugiere (existen búsquedas reales):
- apartamentos amoblados el poblado medellin · apartamentos amoblados en el poblado medellín por meses · apartamentos amoblados poblado medellin para arrendar
- apartamentos amoblados medellín por meses · arriendo apartamentos amoblados medellín por meses · apartamentos amoblados medellin arriendo
- arriendo apartamento amoblado en poblado medellin · apartamento amoblado el poblado medellin
- hotel apartamentos medellin · hotel apartamentos con piscina medellin · aparta hotel medellin
- EN: furnished apartments medellin colombia · rent furnished apartment medellin · serviced apartments medellin · hotel apartments medellin · medellin monthly rentals · long term stay medellin · extended stay medellin colombia
Sin sugerencias (señal de bajo volumen): "arriendo amoblado por meses medellin", "arriendo corporativo medellin", "apartamento amoblado 2 habitaciones medellin", "furnished apartments medellin monthly", "apartments with gym medellin".

Objetivo de la página (ES): principal "apartamentos amoblados El Poblado por meses"; secundarias "arriendo apartamentos amoblados Medellín por meses", "hotel apartamentos con piscina Medellín", "apartamento amoblado El Poblado". Diferenciador semántico: amenidades (cold plunge, sauna, piscina, gimnasio), longevidad, Wake BioHotel.
Objetivo EN (página aparte, P-22): "furnished apartments Medellín", "serviced apartments Medellín", "long term stay Medellín".
Para volúmenes reales: Google Ads Keyword Planner (cuenta Wake BioHotel 415-601-6994, solo lectura) o el tablero de Contravía.

## 2. Hallazgos del prototipo anterior (v2) y correcciones aplicadas en v3
| Tema | v2 | v3 (aplicado) |
|---|---|---|
| Title | 71 caracteres, palabra clave al final y sin "Wake BioHotel" | "Apartamentos amoblados El Poblado por meses \| Wake BioHotel" (59) |
| Meta description | No tenía | v5: "Arriendo de apartamentos amoblados de 2 habitaciones en El Poblado, de 1 a 6 meses y sin IVA. Con las amenidades de Wake BioHotel." (sin aseo, que no está incluido) |
| Canonical / hreflang | No tenía | canonical a la URL propuesta; hreflang es-CO, en (pendiente P-22) y x-default |
| Robots / OG / Twitter | No tenía | index,follow, max-image-preview:large; Open Graph y twitter:card |
| H1/H2 | H1 sin palabra clave ni lugar | v4: H1 "Apartamentos amoblados por meses en El Poblado" (palabra clave exacta; Wake BioHotel en la etiqueta, la línea de apoyo, el title y la meta); 1 solo H1; 8 H2 |
| Schema | No tenía | v5: JSON-LD @graph: Organization (STAY S.A.S.), Hotel (dirección, geo, amenityFeature: cold plunge, sauna de infrarrojos, jacuzzi de contraste, piscina y gimnasio), Apartment (2 habitaciones, amoblado), Offer (LeaseOut, 1–6 meses, SIN precio), WebPage + BreadcrumbList y FAQPage (solo respuestas confirmadas). Sin aseo, Sastra ni Silo |
| Imágenes | 13 JPG (2,3 MB en total, todos en la carga inicial), sin width/height, sin lazy | WebP 800/1600 px con srcset y sizes; width/height (evita CLS); loading="lazy" bajo el pliegue; hero con preload + fetchpriority="high" |
| Alt | Genéricos o vacíos | Descriptivos por foto (ej. "Sauna de infrarrojos de Wake BioHotel con iluminación roja y bancas de madera"); decorativos con alt vacío |
| Fuentes | Sin font-display | font-display:swap + preload de Lora 400 y PP Neue Montreal Book (v4: tipografías de Wake BioHotel, ver BRAND_TIPOGRAFIA.md) |
| Peso medido | — | Carga inicial móvil: 9 archivos, 266 KB. WebP: 868 KB (800 px) y 2 MB (1600 px) en total, cargados bajo demanda |
| Mapa | JPG genérico de El Poblado | mapa WebP con pin en la dirección de Wake BioHotel, lazy |
| Formulario | <div> | <form> con campo oculto propiedad=Wake BioHotel |

## 3. Riesgos que quedan (Core Web Vitals e indexación)
- LCP: el hero (1600 px, ~150–250 KB WebP) es el LCP; en WordPress conviene servirlo sin lazy y con preload. Riesgo si el tema añade sliders o scripts antes del hero.
- CLS: las fuentes woff (no woff2) se pueden convertir a woff2 (~30 % menos). Fijar alturas de la barra fija móvil.
- INP: los acordeones son <details> nativos (sin JS pesado). Evitar widgets de chat que bloqueen.
- FAQPage: Google limita los resultados enriquecidos de FAQ a sitios de gobierno y salud desde 2023; el marcado sigue siendo válido y ayuda a IA/LLMs, pero no esperar rich snippet.
- Offer sin precio: válido en schema.org, pero no genera resultado enriquecido. Añadir priceSpecification (COP, por mes) cuando se apruebe P-01.
- Contenido duplicado: no copiar textos de /residences/ (estadías hoteleras). Esta página es arriendo; enlazarlas entre sí con anclas distintas.
- El prototipo es un HTML aislado; la indexación real depende de que la página viva en wake.com.co y entre en el sitemap.

## 4. Entrega para Contravía (implementación en wake.com.co)
1. Crear la página en WordPress (Bricks) con la URL wake.com.co/biohotel/es/residencial/ (EN: /biohotel/residential/). URL confirmada por Andre el 17 dic 2026 (P-19 resuelto). Sin enlaces al motor de reservas.
2. Rank Math: title y meta description de este documento; canonical propio; index,follow; incluir en el sitemap.
3. JSON-LD: pegar el @graph del prototipo (ver <script type="application/ld+json"> en index.html). Ajustar URLs de imagen a las de la mediateca. No añadir precio hasta P-01.
4. hreflang es-CO / en / x-default cuando exista la versión EN (P-22). Mientras tanto, solo es-CO.
5. Imágenes: subir las WebP de assets/webp (800 y 1600 px), con los alt del prototipo; lazy-load excepto el hero; preload del hero.
6. Fuentes: usar las de Wake BioHotel (PP Neue Montreal del sitio y Lora/Athelas para títulos; no Charter ni Copperplate, que son de Sastra). Convertir a woff2, font-display:swap, preload de las dos que se usan arriba del pliegue.
7. Enlazado interno: ítem de menú "Residencial" (fuera de Accommodations y lejos de BOOK NOW); enlaces desde /biohotel/residences/, /biohotel/ (sección "Stay longer"), /biohotel/longevity/ y desde las páginas o secciones de amenidades (cold plunge, sauna de infrarrojos, jacuzzi de contraste, piscina, gimnasio, Studio) con ancla tipo "Vivir en Wake BioHotel por meses".
8. Formulario: enviar a HighLevel (pipeline independiente de Wake Residencial) con campos ocultos propiedad, UTMs, URL e idioma; eventos GA4 view_landing, form_start, form_submit, agenda_visita.
9. Google Business Profile: no crear ficha nueva; añadir la página como enlace/servicio en la ficha de Wake BioHotel cuando Andre lo apruebe.
10. Validar con Rich Results Test y PageSpeed Insights (móvil) después de publicar; meta: LCP < 2,5 s, CLS < 0,1.
11. Medición del KPI SEO: sigue en el tablero de Contravía (seowake.contravia.co).

## 5. v5: catálogo de unidades (17 dic 2026)
- La página pasó de landing a portal: index.html es el catálogo (buscador, tarjetas de unidades, amenidades, ubicación, preguntas) y unidad.html es la ficha de una unidad.
- Marca centralizada en v5_src/brand.json (MARCA, PRODUCTO, HOTEL). Title, meta, Open Graph, schema, textos y alt salen de ahí: se cambia 'activa' y se corre python3 v5_src/build.py.
- Catálogo: mantiene H1, title, meta, canonical, hreflang y schema. Cuando existan unidades reales (P-05), agregar un ItemList con cada unidad y una URL por unidad (/residencial/unidad/[código]/).
- Ficha de unidad: queda con noindex y canonical de ejemplo hasta tener datos reales; al publicar, quitar noindex y agregar Apartment propio con área, baños y piso, y Offer con priceSpecification (COP por mes) solo con el canon aprobado (P-01).
- Contenido retirado: aseo (no está incluido), Sastra Longevity Club, Silo, Studio y agenda diaria (no confirmados). Schema y FAQ ya no los mencionan.
- Los filtros del buscador (tipo, alcobas, duración, canon, código) son del prototipo. En producción, que cada filtro genere URL con parámetros y canonical al catálogo para no crear páginas duplicadas.

### 5.1 Marca Wake Residences (17 dic 2026)
- Title: "Apartamentos amoblados El Poblado por meses | Wake Residences" (catálogo) y "Apartamento amoblado de 2 habitaciones en El Poblado, arriendo por meses | Wake Residences" (ficha). Antes terminaban en "| Wake BioHotel".
- Meta description: "Arriendo de apartamentos amoblados de 2 habitaciones en El Poblado, de 1 a 6 meses y sin IVA. Con las amenidades de Wake Residences."
- Open Graph: og:site_name y og:title con Wake Residences.
- Schema: WebPage y Offer con Wake Residences. El nodo Hotel se sigue llamando Wake BioHotel porque lleva la dirección (Calle 2 Sur #25-115), geo y amenidades, y el Apartment queda containedInPlace Wake BioHotel. Así Google entiende la marca (Wake Residences) y el lugar (Wake BioHotel, El Poblado). Organization sigue como Wake / STAY S.A.S.
- Breadcrumb: Wake BioHotel (/biohotel/) › Wake Residences.
- P-19 resuelto (17 dic 2026): la URL definitiva es wake.com.co/biohotel/es/residencial/. No hay ruta propia para Wake Residences ni redirecciones que planear; canonical, hreflang y breadcrumb ya usan esa URL.
- La ficha de unidad aún no lleva JSON-LD (noindex hasta tener datos reales, ver arriba).
- Keyword: "Wake Residences" es una marca nueva (demanda sin medir); el posicionamiento sigue dependiendo de "apartamentos amoblados El Poblado por meses" y de la asociación con Wake BioHotel.
- Logo: SVG en línea (assets/wake_residences_lockup.svg) con aria-label "Wake Residences"; el schema Organization sigue usando el logo oficial de Wake hasta que exista el definitivo.

## 6. v6: una sola tipología, Standard Residence (17 dic 2026)
- La página pasa de catálogo + ficha a una sola página (index.html). Desaparece unidad.html y con ella el noindex y el canonical de ejemplo; ya no hay ItemList ni URLs por unidad que planear.
- URL: wake.com.co/biohotel/es/residencial/ (P-19 resuelto). Canonical, hreflang y breadcrumb sin cambio.
- Title: "Apartamento amoblado de 2 habitaciones en El Poblado, por meses | Wake Residences". Meta: "Apartamento amoblado de 92 m² con 2 habitaciones y 3 baños en El Poblado, para arriendo de 1 a 6 meses y sin IVA. Con las amenidades de Wake Residences." og:title y og:description acordes; og:image ahora es la foto de sala de referencia.
- H1: "Standard Residence" con subtítulo "apartamento de 2 habitaciones en El Poblado". El H1 pierde "apartamentos amoblados por meses"; esa frase queda en title, meta, subtítulo y FAQ 1. Si Andre prefiere más keyword en el H1, se puede invertir el orden.
- Schema: Apartment ahora con numberOfRooms 2, numberOfBedrooms 2, numberOfBathroomsTotal 3, floorSize 92 m² (MTK), occupancy máx. 4 y amenidades (amoblado, aire acondicionado, cocina equipada, balcón, vestier), todo tomado de la hoja. Sin Offer con precio hasta tener canon (P-01). Hotel (Wake BioHotel) sigue con dirección, geo y amenidades. FAQPage con 7 respuestas confirmadas (se agregó la de capacidad).
- No se marcan como amenidades de la unidad jacuzzi, sauna ni cold plunge: son del edificio y la hoja dice que la unidad no los tiene.
- Keyword: la intención "apartamento amoblado El Poblado por meses" se mantiene; "Standard Residence" no tiene demanda medida y es el nombre interno de la tipología (la hoja dice "Standar Residence"; pendiente que Andre confirme el nombre comercial).
- Fotos: solo interiores y fachada como referencia, con alt que dice Wake BioHotel (P-16).
- Marca: sin cambios (Wake Residences en título y textos; Wake BioHotel solo en ubicación, mapa, alt de fotos y FAQ 2).

## 7. v7: respuestas de Caro y Carlos Mario (21 dic 2026)
- Title, meta, H1, canonical y URL sin cambio.
- Schema Offer: se agrega priceSpecification de 12.000.000 COP por mes (MON), sin IVA (valueAddedTaxIncluded false). El canon sale del correo de Carlos Mario del 15 dic; gerencia puede bajar hasta 10 M, así que no se publica un rango. Si Andre decide no mostrar precio, quitarlo también del schema.
- Schema Apartment: se agregan "Lavadora y secadora" y "Parqueadero" (confirmados por correo). El área sigue en 92 m² hasta resolver 90 vs 92.
- FAQPage: la respuesta "¿Qué se necesita para firmar?" ya es confirmada y entra al FAQPage; las respuestas de canon y amenidades se actualizan (servicios incluidos, aseo opcional, solo personas del contrato).
- Los botones de WhatsApp enlazan a wa.me/573102529150.

