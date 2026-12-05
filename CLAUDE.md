# SGM Fichajes · forma de trabajar (KREAVANCE)

- Cliente: Construcciones SGM (Sergio García Molina). Repo público: nunca claves ni datos personales de Sergio o de sus trabajadores.
- Hoy es una **demostración**: no tiene servidor y todo se guarda en el navegador (`localStorage`). Publicada en GitHub Pages (`sgm-fichajes.kreadigitalstudio.es`).
- Código en `app.src.html`; después de editarlo, `PYTHONUTF8=1 python build.py` para regenerar `index.html`.
- La app de presupuestos de SGM está en `krea-sgm`.
- Ficha del proyecto y estado de alta: `FUNCIONES.md`. Letras en `fonts/`: nunca volver a cargar nada de Google ni de CDN.

## Legal (revisión con la skill `krea-legal-apps`, 02-12-2026)

Resumen para empezar: la demostración no recoge nada en un servidor; los fichajes de prueba, la ubicación al fichar (dato de localización de trabajadores en la versión real) y los ajustes quedan en el navegador. Uso profesional, en España, sin cobro. Proveedores: GitHub Pages (EE. UU., alojamiento). Letras servidas desde `fonts/` (desde el 05-12-2026). Sin cookies. En la versión real, SGM será responsable (registro de jornada por obligación legal, art. 34.9 del Estatuto de los Trabajadores) y KREAVANCE, encargado.

Estado: ✅ hecho · ❌ falta (trabajo técnico) · ➖ no aplica · ❓ decide Kike o Sergio

| Punto | Estado | Detalle |
|---|---|---|
| Aviso legal | ❓ | Desde el 02-12 hay «Información legal» en el pie con KREAVANCE como creación y desarrollo y su contacto. Propuesta: titular Construcciones SGM con su NIF y domicilio (los da Sergio) cuando haya versión real; mientras sea demo, decidir si el titular es KREAVANCE. |
| Política de privacidad | ✅ | Texto de la demo: qué se guarda y dónde, ubicación, GitHub Pages, letras propias, contacto y AEPD (versión 2 · 05-12-2026). |
| Condiciones de uso | ✅ | Dice que es una demostración y que aún no sirve como registro oficial. |
| Cookies | ✅ | No usa cookies; solo almacenamiento local técnico. |
| Desistimiento y reembolsos | ➖ | No se vende nada. |
| Información sobre la IA | ➖ | No usa IA. |
| Versión y fecha de cada documento | ✅ | «Versión 2 · 05-12-2026» en `LEGAL_TXT`. |
| Casillas separadas y sin marcar | ➖ | Demo sin cuentas. En la versión real el registro de jornada es obligación legal: se informa a los trabajadores, no se les pide consentimiento. |
| Registro trazable de aceptaciones | ➖ | Igual que el punto anterior. |
| Minimización | ✅ | La ubicación se pide una sola vez al fichar y solo para comprobar la zona. |
| Derechos desde la app | ✅ | Demo: «Reiniciar demo» lo borra todo; CSV y copia cifrada para descargar. |
| Proveedores, contratos y datos en la UE | ❓ | Demo en GitHub Pages (EE. UU.). Propuesta para la versión real: servidor en OVH (UE), como `krea-sgm`, y contrato de encargado KREAVANCE↔SGM. |
| Imágenes y fuentes con licencia | ✅ | Logo de SGM (del cliente); letras con licencia OFL (en el README y en `fonts/`). |
| Edad mínima | ➖ | Trabajadores (16 años como mínimo por ley laboral); no hay menores de 14. |
| Accesibilidad | ✅ | Revisión básica: campos con etiqueta, imágenes con `alt`, botones con texto o `aria-label`, modo claro y oscuro. Sin auditoría completa de contraste. |
| Auditoría de seguridad | ➖ | Demo estática sin servidor. Pasar `krea-auditoria-seguridad` antes de la versión real. |
| Registro de actividades / EIPD | ❓ | Versión real: la geolocalización de trabajadores al fichar es control sistemático de empleados. Propuesta: hacer la EIPD (con abogado) y el registro de actividades de SGM antes de usarla con trabajadores reales. |
| Geolocalización de trabajadores (LOPDGDD art. 90) | ❓ | La demo avisa al fichar. Propuesta para la versión real: SGM informa por escrito, antes de empezar, a cada trabajador y a sus representantes de que la app comprueba la ubicación solo al fichar y para qué. |
| Baja de correos de marketing | ➖ | No manda correos. |
| Registro de jornada: conservación y acceso | ❌ | La ley fija 4 años y que esté a disposición de cada trabajador, sus representantes y la Inspección (art. 34.9 ET). La demo no puede cumplirlo (solo navegador); el 02-12 se quitó el texto que decía «Se conserva cuatro años». Versión real: guardarlo en servidor 4 años y borrarlo después de forma programada. |
| Datos de usuarios que van a la IA | ➖ | No usa IA. |
| Lista pública de servicios | ✅ | GitHub Pages, con país, en «Información legal». |
| SDK y recursos de terceros | ✅ | Desde el 05-12-2026 las letras (Archivo, Public Sans, JetBrains Mono) se sirven desde `fonts/`: al cargar no sale ninguna petición fuera de la página. Google Maps solo se abre al pulsar su botón. |
| Menores | ➖ | No aplica (ver edad mínima). |
| Brechas de seguridad | ✅ | Plan escrito abajo (para la versión real; la demo no guarda nada fuera del navegador). |
| Cancelar / botón de desistimiento | ➖ | No hay contratación ni suscripción. |
| Renovación automática | ➖ | No hay suscripción. |
| Política de reembolsos | ➖ | No se cobra. |
| Temporizadores u ofertas falsas | ✅ | No hay. |
| «Aceptar» y «Rechazar» igual de visibles, sin premarcadas | ✅ | No hay casillas premarcadas ni avisos engañosos. |
| Reseñas | ➖ | No hay. |
| Promesas que se cumplen | ✅ | Arreglado el «Se conserva cuatro años»; «copias cifradas AES-256» es cierto (PBKDF2 + AES-GCM). |
| Logos de otras marcas | ✅ | Solo el de SGM, que es del cliente. |
| Licencias de código de terceros | ✅ | No usa librerías de JavaScript; letras OFL apuntadas en el README. |
| Marcar contenido generado con IA | ➖ | No usa IA. |
| Contenido que suben los usuarios | ➖ | Los justificantes y notas quedan en el propio navegador; no se publican. |

### Plan si se filtran datos (versión real)
1. Quien lo detecte avisa en el momento a Kike (KREAVANCE, contacto@kreavance.es), que avisa sin demora a Sergio (SGM, responsable de los datos).
2. Cortar el acceso: cambiar las claves del servidor y cerrar las sesiones.
3. Apuntar qué ha pasado, qué datos (fichajes, ubicaciones) y de cuántos trabajadores, y qué se ha hecho.
4. SGM avisa a la AEPD en 72 horas (sede.aepd.gob.es) si hay riesgo para las personas, y a los trabajadores afectados si el riesgo es alto. KREAVANCE le prepara el texto.
