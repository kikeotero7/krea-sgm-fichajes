# SGM Fichajes · ficha

- **Qué es y para quién:** app de control de obra y fichajes para Construcciones SGM (Sergio García Molina) y sus trabajadores. Hoy es una **demostración**: sin servidor, todo se guarda en el navegador (`localStorage`). Titular de la demo: KREAVANCE (creación y desarrollo); en la versión real, Construcciones SGM (NIF y dirección solo en los textos legales).
- **Dirección pública:** https://sgm-fichajes.kreadigitalstudio.es · GitHub Pages (rama `main`, carpeta raíz). DNS en OVH. Pendiente migrar a `kreavance.es`.
- **Código:** `app.src.html` → `PYTHONUTF8=1 python build.py` genera `index.html`.

## Funciones

| Función | Estado |
|---|---|
| Fichar con PIN de 4 dígitos (entrada, salida, pausas) | hecha |
| Comprobar zona GPS de la obra y horario al fichar | hecha |
| Incidencias con motivo, justificante y corrección de fichajes | hecha |
| Modo tablet de obra | hecha |
| Gestión: resumen en directo, obras con zona en el mapa, equipo | hecha |
| Historial con exportación CSV y asistencia mensual | hecha |
| Ajustes: horarios de verano e invierno, festivos, avisos | hecha |
| Copia cifrada (PBKDF2 + AES-GCM) para descargar y restaurar | hecha |
| «Reiniciar demo» (lo borra todo) | hecha |
| Servidor con conservación de 4 años y acceso de trabajador, representantes e Inspección | pendiente (versión real) |

## Usuarios y roles

- **Trabajador:** ficha con su PIN y ve su estado.
- **Gestión (Sergio):** ve y corrige fichajes, obras, equipo, informes y ajustes.
- Demo: PIN de prueba en el README; no hay cuentas reales.

## Datos que recoge

Fichajes de prueba, ubicación en el momento de fichar (solo para comprobar la zona), notas y justificantes, ajustes. Todo en el navegador del dispositivo. Detalle y tabla legal en la sección «Legal» del `CLAUDE.md`.

## Servicios de fuera

| Servicio | Para qué | País | Cuándo |
|---|---|---|---|
| GitHub Pages | Alojamiento | EE. UU. | Siempre (recibe la IP) |
| Google Maps | Ver el punto o buscar la dirección de una obra | EE. UU. | Solo al pulsar el botón (abre otra pestaña) |

Tipos de letra (Archivo, Public Sans, JetBrains Mono) servidos desde `fonts/`, con su licencia OFL. Sin analítica, píxeles, CDN, mapas incrustados ni vídeos.

## Cobros

No cobra (demo). La versión real irá en el presupuesto de SGM.

## Estado de alta (skill `krea-alta-proyecto`)

| Paso | Estado | Detalle |
|---|---|---|
| 0. Ficha `FUNCIONES.md` | ✅ | Esta ficha (05-12-2026). |
| 1. Sección «Legal» en `CLAUDE.md` | ✅ | Revisión del 02-12-2026, actualizada el 05-12-2026. |
| 1. Nada de fuera desde el navegador | ✅ | Letras en `fonts/` desde el 05-12-2026; sin CDN ni analítica. Comprobado: 0 peticiones fuera al cargar. |
| 2. Entrada y cuentas | no aplica | Demo con PIN, sin cuentas. |
| 2. Borrar datos / descargar mis datos | ✅ | «Reiniciar demo», CSV y copia cifrada. |
| 2. Casillas y registro de aceptaciones | no aplica | Registro de jornada por obligación legal: se informa, no se pide consentimiento. |
| 2. Formularios con información básica | no aplica | No hay formularios que envíen datos. |
| 2. IA | no aplica | No usa IA. |
| 2. Correos | no aplica | No manda correos. |
| 2. Copias de seguridad | no aplica | Demo sin servidor; hay copia cifrada manual. |
| 3. Aviso legal con titular y NIF | ❌ | «Información legal» en el pie con KREAVANCE y contacto, sin NIF. Decidir titular (ver Pendiente de Kike). |
| 3. Privacidad con proveedores y país | ✅ | Versión 2 · 05-12-2026. |
| 3. Condiciones de uso | ✅ | Dice que es una demostración. |
| 3. Cookies | ✅ | Sin cookies; solo almacenamiento local técnico. |
| 3. Ninguna petición a Google, CDN o analítica | ✅ | `grep "fonts.googleapis\|fonts.gstatic"` vacío; probado en el navegador. |
| 3. Desistimiento | no aplica | No se vende. |
| 3. Licencias apuntadas | ✅ | README (letras OFL, logo de SGM); OFL en `fonts/`. |
| 3. Sin promesas falsas ni logos ajenos | ✅ | Solo el logo del cliente. |
| 3. Edad mínima | no aplica | Trabajadores (16 años mínimo por ley laboral). |
| 3. Seguridad: RLS, claves en servidor | no aplica | Sin servidor. |
| 3. HTTPS y cabeceras de seguridad | ❌ | GitHub Pages no deja poner cabeceras (HSTS, CSP, marcos). Comprobar «Enforce HTTPS» en Pages. En la versión real, OVH con cabeceras, como `krea-sgm`. |
| 3. Límite de intentos en la entrada | ❌ | El PIN no limita intentos (demo). Necesario en la versión real. |
| 3. Chequeo de seguridad de KREAVANCE Clients | ❌ | Sin pasar todavía. |
| 3. Móvil, tableta, ordenador y modo oscuro | ✅ | Probado. |
| 3. Accesibilidad | ✅ | Revisión básica (etiquetas, `alt`, `aria-label`); sin auditoría de contraste completa. |
| 3. Velocidad | ❌ | Sin medir con Lighthouse. |
| 3. SEO | no aplica | App interna, no busca visitas. |
| 3. Revisión de Codex en cada PR | ✅ | Ver cada PR. |
| 4. Tiendas | no aplica | Web instalable, no va a Google Play ni App Store. |
| 5. Contrato o presupuesto firmado | ❌ | Pendiente para la versión real. |
| 5. Contrato de encargado KREAVANCE↔SGM | ❌ | Necesario antes de usarla con trabajadores reales. |
| 5. Textos legales con datos de SGM | ❌ | Cuando haya versión real. |
| 5. Dominio | ❌ | Hoy en subdominio de KREAVANCE (`kreadigitalstudio.es`). |
| 5. EIPD y aviso a trabajadores (geolocalización, LOPDGDD art. 90) | ❌ | Antes de la versión real (con abogado). |
| 6. Camino del usuario | ✅ | Demo: entra sin cargar nada de fuera, ficha, ve legal a un clic, borra con «Reiniciar demo». |

## Pendiente de Kike

- Decidir el titular de la demo para el aviso legal (KREAVANCE con su NIF) y pedir a Sergio NIF y domicilio de SGM para la versión real.
- Comprobar en GitHub → Settings → Pages que «Enforce HTTPS» está marcado.
- Para la versión real: presupuesto firmado, contrato de encargado con SGM, EIPD con abogado y aviso escrito a los trabajadores sobre la ubicación.
- Migrar la dirección a `kreavance.es` cuando toque.
