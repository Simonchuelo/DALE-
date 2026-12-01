¿Qué es DALE+?
DALE+ es una aplicación móvil gratuita que crea un espacio digital donde los comercios de barrio publican ofertas, descuentos, promociones y novedades, y los vecinos las descubren fácilmente cerca de sus hogares.

"DALE+ nace para que los pequeños comercios tengan más visibilidad, los vecinos encuentren mejores oportunidades y los barrios crezcan a través del comercio local."

Roadmap de publicación y lanzamiento
Fecha límite / lanzamiento oficial: 22 de marzo de 2027
Supuesto: hoy es 1 de diciembre de 2026 y el 22-mar-2027 es el día de lanzamiento oficial. Si la fecha límite fuera “app publicada en tiendas”, adelanta todo 1 semana.

1. Hitos clave
12-dic-2026	Alcance de cobertura inicial aprobado
15-ene-2027	Web final en producción
31-ene-2027	Validación técnica cerrada: BD + login Google + ubicación
15-feb-2027	Release Candidate + assets de tiendas listos
26-feb-2027	Go/No-Go técnico y de producto
1-mar-2027	Envío a revisión de App Store y Google Play
8-mar-2027	Confirmación de aprobación o corrección de rechazos
15-mar-2027	Soft launch en zona de cobertura inicial
19-mar-2027	Go/No-Go final
22-mar-2027	Lanzamiento oficial
31-mar-2027	Informe post-lanzamiento

Documentar:

Mapa/polígono y lista de códigos postales/barrios.

Horarios, idioma, soporte y limitaciones.

Criterios de expansión: demanda, densidad, operación, aliados, soporte.

Implementar mensaje claro en app y web: “Disponible inicialmente en [zona]”.

Fuera de cobertura: waitlist y comunicación de expansión.

Criterio de aceptación: documento aprobado + mapa visible + mensajes en producto.

B. Finalizar web
Páginas mínimas: inicio, funcionalidades, cobertura, legal, soporte, descarga/waitlist.

Revisar responsive, velocidad, SEO básico, analytics, cookies y formularios.

Publicar política de privacidad y términos.

Criterio de aceptación: web en producción sin P1 y con legal publicado.

C. Chequear BD + login Google + datos de ubicación
Base de datos

Migraciones, índices, permisos, integridad, backups y restore.

Datos sensibles y retención; logs sin datos personales innecesarios.

Login con Google

OAuth consent screen, scopes mínimos, test users, refresh tokens.

Vinculación de cuentas, eliminación de cuenta, manejo de errores.

Ubicación

Permisos iOS/Android/web, precisión, fallback GPS/red.

Geocoding/reverse geocoding, límites de proveedor, privacidad.

No usar ubicación en segundo plano si no es imprescindible.

Criterio de aceptación: matriz de pruebas aprobada en Android/iOS/web, backup restore exitoso y 0 P1.

D. Anuncios previos
Calendario sugerido:

8-feb: landing con waitlist + teaser.

22-feb: anuncio de fecha y zona de cobertura inicial.

8-mar: countdown, demo, testimonios, alianzas locales.

15-mar: soft launch: “Ya disponible en [zona]”.

22-mar: lanzamiento oficial: prensa, redes, email, ads segmentados.

No anunciar cobertura fuera de la zona piloto.

E. Lanzamiento oficial
Enviar a tiendas antes del 1-mar-2027 para tener buffer ante rechazos.

Android: rollout escalonado 10–20%.

War room 72 h: crashes, login, ubicación, BD, soporte.

Plan de rollback y status page.

Métricas: crash rate, login success, permisos de ubicación, conversión, tickets.

4. Go/No-Go antes del lanzamiento
Web y legal publicados.

0 bugs P1; login Google y ubicación estables.

Zona de cobertura comunicada correctamente.

Apps aprobadas o en revisión con buffer.

Soporte, monitoreo y rollback listos.

Campaña de anuncios ejecutada.
