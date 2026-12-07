# Historial de cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y [versionado semántico](https://semver.org/lang/es/).

## [Sin publicar]

## [1.1.1] - 2026-12-07

### Agregado
- Favicon e íconos del sitio (`favicon.ico`, `icon.png` y `apple-icon.png`) con el isotipo turquesa del manual de marca.

## [1.1.0] - 2026-12-07

### Agregado
- Convenios con Colmédica y Colsanitas Medisanitas: sus logos en la sección Convenios de Inicio.

### Cambiado
- Los logos de convenios se muestran en una cuadrícula de 2 columnas.
- Franja de beneficios de Inicio: "Convenios con cuatro entidades de salud".

## [1.0.0] - 2026-11-15

### Agregado
- Sitio informativo en Next.js 16 a partir del diseño aprobado en la fase 1 (HTML/CSS/JS).
- Páginas: Inicio, Servicios (índice y una página por cada uno de los 7 servicios), Equipo y Contacto.
- Contacto por WhatsApp (botón flotante y por servicio), mapa de Google y galería de la sede.
- SEO: metadata por página, Open Graph, datos estructurados `MedicalClinic`, `sitemap.xml` y `robots.txt`.
- Indexación controlada por `NEXT_PUBLIC_SITE_INDEXABLE` (desactivada por defecto).
- Cabeceras de seguridad (CSP, HSTS, X-Frame-Options, etc.).
- Documentación del flujo de ramas y despliegue (`CONTRIBUTING.md`).
