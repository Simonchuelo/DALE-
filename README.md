¿Qué es DALE+?
DALE+ es una aplicación móvil gratuita que crea un espacio digital donde los comercios de barrio publican ofertas, descuentos, promociones y novedades, y los vecinos las descubren fácilmente cerca de sus hogares.

"DALE+ nace para que los pequeños comercios tengan más visibilidad, los vecinos encuentren mejores oportunidades y los barrios crezcan a través del comercio local."

Roadmap de publicación y lanzamiento
Fecha límite / lanzamiento oficial: 22 de marzo de 2027
Supuesto: hoy es 1 de diciembre de 2026 y el 22-mar-2027 es el día de lanzamiento oficial. Si la fecha límite fuera “app publicada en tiendas”, adelanta todo 1 semana.

1. Hitos clave
Fecha	Hito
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
2. Roadmap por fases
Fase	Fechas	Foco	Entregables	Criterio de cierre
0. Cierre de alcance	1–13 dic 2026	Definir zona de cobertura inicial y congelar alcance MVP	Documento de alcance v1.0, mapa/polígono, lista de barrios/ciudades/códigos postales, exclusiones, criterios de expansión, mensajes de cobertura	PO y negocio aprueban alcance; app/web muestran “Disponible en X” y waitlist fuera de cobertura
1. Web final	1 dic 2026–15 ene 2027	Terminar web pública/landing	Web en producción: home, funcionalidades, cobertura, legal, soporte, descarga/waitlist, analytics, cookies, SEO básico, responsive	0 bugs P1; legal publicado; formularios y analytics funcionando
2. Validación técnica crítica	15 dic 2026–31 ene 2027	BD + login Google + datos de ubicación	Matriz de pruebas, informe de validación, backups/restore probados, OAuth configurado, permisos de ubicación probados iOS/Android/web	0 P1; login Google >99% en pruebas; backup restore exitoso; permisos y privacidad documentados
3. QA integral y beta cerrada	1–28 feb 2027	Release Candidate y beta con usuarios reales	Build RC, beta cerrada 20–50 usuarios en zona piloto, corrección de bugs, analytics/crash reporting	0 P1; P2 con workaround; beta validada; feedback crítico incorporado
4. Publicación y anuncios previos	1 feb–14 mar 2027	Tiendas + campaña pre-lanzamiento	Fichas de tienda, iconos, screenshots, privacy policy, data safety, content rating, envío a revisión, calendario de anuncios	Apps enviadas antes del 1-mar; campaña teaser ejecutada; assets aprobados
5. Lanzamiento y post-lanzamiento	15–31 mar 2027	Soft launch, lanzamiento oficial y monitoreo	Soft launch 15-mar, lanzamiento 22-mar, war room 72 h, soporte, métricas, informe post-lanzamiento	Lanzamiento estable; crashes y tickets bajo control; plan de rollback probado
3. Checklist detallado de puntos faltantes
A. Definir alcance: zona de cobertura inicial
Definir 1 ciudad o 3–5 barrios/zonas piloto, no cobertura nacional.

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
