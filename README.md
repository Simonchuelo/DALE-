<img width="1344" height="756" alt="roadmap" src="https://github.com/user-attachments/assets/acef6615-1737-40cd-8d37-fc541c13f68b" />
¿Qué es DALE+?
DALE+ es una aplicación móvil gratuita que crea un espacio digital donde los comercios de barrio publican ofertas, descuentos, promociones y novedades, y los vecinos las descubren fácilmente cerca de sus hogares.

"DALE+ nace para que los pequeños comercios tengan más visibilidad, los vecinos encuentren mejores oportunidades y los barrios crezcan a través del comercio local."

**Lanzamiento oficial:** 22 de marzo de 2027 *(Si la fecha límite es solo publicación en tiendas, adelantar todo 1 semana)*.

---

### 1. Cronograma de Hitos Clave

| Fecha | Hito | Entregable / Criterio de Cierre |
| --- | --- | --- |
| **12-dic-2026** | **Alcance de cobertura** | Zona inicial aprobada y visible en mapa; mensajes en producto activos. |
| **15-ene-2027** | **Web en producción** | Sitio activo, responsive, con legal publicado y 0 bugs P1. |
| **31-ene-2027** | **Validación técnica** | Matriz de pruebas aprobada (Android/iOS/Web), restore de BD probado y 0 P1. |
| **08-feb-2027** | **Inicio de comunicación** | Landing con waitlist + teaser publicados. |
| **15-feb-2027** | **Release Candidate (RC)** | Build final + assets de App Store y Google Play listos. |
| **22-feb-2027** | **Anuncio público** | Comunicación oficial de fecha y zona de cobertura. |
| **26-feb-2027** | **Go / No-Go Técnico** | Validación previa al envío a tiendas. |
| **01-mar-2027** | **Envío a tiendas** | Apps enviadas a revisión (con buffer de tiempo ante rechazos). |
| **08-mar-2027** | **Aprobación y Pre-lanzamiento** | Resolución de rechazos de tiendas + arranque de countdown y demos. |
| **15-mar-2027** | **Soft Launch** | Apertura en zona piloto (*"Ya disponible en [zona]"*). |
| **19-mar-2027** | **Go / No-Go Final** | Luz verde definitiva para apertura masiva. |
| **22-mar-2027** | **Lanzamiento Oficial** | Despliegue total, prensa, ads y activación de *War Room* (72 h). |
| **31-mar-2027** | **Cierre post-lanzamiento** | Informe de métricas, estabilidad y resultados iniciales. |

---

### 2. Frentes de Trabajo (Entregables y Criterios)

#### A. Alcance de Cobertura (12-dic)

* **Definición:** Mapa/polígono, listado de barrios/códigos postales, horarios, idioma, soporte y criterios de expansión (demanda, densidad, operación y aliados).
* **UX en producto:** Mensaje *"Disponible inicialmente en [zona]"* y flujo de *waitlist* para usuarios fuera de cobertura.
* **Criterio de aceptación:** Documento aprobado + mapa visible + mensajes activos en app y web.

#### B. Web y Legal (15-ene)

* **Estructura mínima:** Inicio, funcionalidades, cobertura, soporte, descarga/waitlist y legales (términos y política de privacidad).
* **Calidad:** Validación de responsive, velocidad de carga, SEO básico, analytics, cookies y formularios.
* **Criterio de aceptación:** Web en producción sin bugs P1 y con textos legales publicados.

#### C. Validación Técnica (31-ene)

* **Base de datos:** Migraciones, índices, permisos, backups/restore probados y logs libres de datos personales innecesarios.
* **Login con Google:** Pantalla de consentimiento OAuth, scopes mínimos, usuarios de prueba, refresh tokens, vinculación/eliminación de cuenta y manejo de errores.
* **Ubicación:** Permisos (iOS/Android/Web), fallback GPS/red, límites de geocoding y privacidad (sin ubicación en segundo plano salvo que sea imprescindible).
* **Criterio de aceptación:** Matriz de pruebas aprobada en todas las plataformas, restore exitoso y 0 bugs P1.

#### D. Plan de Comunicación (08-feb al 22-mar)

* **08-feb:** Teaser + apertura de waitlist.
* **22-feb:** Anuncio de fecha y zona piloto.
* **08-mar:** Countdown, demos, testimonios y alianzas locales.
* **15-mar:** Comunicación de Soft Launch.
* **22-mar:** Campaña oficial (prensa, redes, email y ads segmentados).
* **Regla:** No promocionar disponibilidad fuera de la zona piloto.

#### E. Operación de Lanzamiento (01-mar al 31-mar)

* **Despliegue:** Envío a tiendas el 01-mar; rollout escalonado en Android (10–20%).
* **Monitoreo:** *War Room* durante las primeras 72 h, plan de rollback activo y status page operativa.
* **KPIs críticos:** Crash rate, éxito de login, concesión de permisos de ubicación, conversión y volumen de tickets.

---

### 3. Checklist Go / No-Go (Previo al 22-mar)

* [ ] Web y documentos legales publicados.
* [ ] 0 bugs P1; login con Google y geolocalización estables.
* [ ] Zona de cobertura configurada y comunicada sin ambigüedades.
* [ ] Apps aprobadas en tiendas.
* [ ] Equipo de soporte, monitoreo y plan de rollback listos.
* [ ] Campaña de anuncios ejecutada según calendario.
