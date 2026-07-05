# Lang4All — Documentación de Producto

> **Producto:** Plataforma de intercambio de idiomas (Web)
> **Inspiración:** Tandem
> **Versión del documento:** 1.0
> **Fecha:** Julio 2026
> **Autor:** Product Manager / Agile Coach

---

## Paso 1: Delimitación del MVP

### 1.1 Propuesta de Valor Central

> **Lang4All conecta a estudiantes de idiomas con hablantes nativos para mantener conversaciones reales y bidireccionales a través de herramientas de chat, videollamada y apoyo lingüístico integrado — todo desde el navegador, sin necesidad de descargar una app.**

**Frase de posicionamiento:**

> _"Aprende idiomas hablando con personas reales. Tu profesor es un nativo; su profesor eres tú."_

### 1.2 Funcionalidades Core (MVP)

| #   | Funcionalidad                        | Descripción breve                                                                                |
| --- | ------------------------------------ | ------------------------------------------------------------------------------------------------ |
| F1  | Registro y onboarding                | Creación de cuenta con email/Google, selección de idioma nativo e idioma(s) a aprender.          |
| F2  | Perfil de usuario                    | Foto, nombre, idiomas, nivel, intereses y breve descripción personal.                            |
| F3  | Búsqueda y filtros de compañeros     | Buscar usuarios por idioma a aprender, idioma nativo e intereses.                                |
| F4  | Match y solicitud de conexión        | Enviar / recibir solicitudes de conexión para iniciar conversación.                              |
| F5  | Chat de texto en tiempo real         | Mensajería instantánea uno a uno con delivery y read receipts.                                   |
| F6  | Traducción integrada                 | Botón "Traducir" en cada mensaje para ver su significado en el idioma del usuario.               |
| F7  | Corrección de mensajes               | El compañero puede marcar y corregir un mensaje; la corrección queda visible en la conversación. |
| F8  | Videollamada / Audiollamada (WebRTC) | Llamadas uno a uno desde el navegador, sin plugins.                                              |
| F9  | Notificaciones en tiempo real        | Notificaciones de nuevos mensajes, solicitudes de conexión y llamadas entrantes.                 |
| F10 | Reporte y bloqueo de usuarios        | Moderación básica: reportar y bloquear a un usuario.                                             |

### 1.3 Out of Scope para el MVP

| Funcionalidad                                   | Motivo de exclusión                                                   |
| ----------------------------------------------- | --------------------------------------------------------------------- |
| Language Parties (salas de audio grupales)      | Complejidad de desarrollo alta; no necesaria para validar el core 1:1 |
| Plan premium / suscripciones (Pro)              | El MVP debe ser gratuito para maximizar adopción temprana             |
| Verificación de identidad avanzada (documentos) | Se puede suplir con revisión manual básica                            |
| Gamificación (rachas, logros, puntos)           | No aporta valor en etapa de validación                                |
| Modo viajero / geolocalización                  | Depende de funcionalidad de mapas; se aplaza                          |
| Clases con tutores pagados                      | Se aleja del core de intercambio entre pares                          |
| App móvil nativa                                | El MVP es web responsive; app nativa se evalúa post-validación        |
| Traducción automática de toda la conversación   | Solo se traduce mensaje a mensaje bajo petición                       |
| Feed social / publicaciones                     | Aumenta complejidad y moderación                                      |

---

## Paso 2: PRD (Product Requirements Document) Global del MVP

### 2.1 Resumen Ejecutivo

Lang4All es una plataforma web de intercambio lingüístico que permite a estudiantes de todo el mundo conectarse con hablantes nativos para practicar idiomas de forma bidireccional y gratuita. A diferencia de apps como Duolingo o Babbel, el aprendizaje ocurre mediante conversaciones reales con herramientas de apoyo (traducción y corrección) que eliminan la fricción de no entender o no saber expresarse.

El mercado del **language learning** está valorado en más de $12B USD. Tandem cuenta con 35M+ usuarios, lo que demuestra que existe demanda comprobada por este tipo de solución. Lang4All apuesta por un enfoque **web-first** (sin app) para reducir la barrera de entrada y llegar a usuarios que no quieren descargar otra aplicación en su móvil.

### 2.2 Objetivos del Producto y KPIs Principales

**Objetivos Smart:**

| Objetivo                                                                | Métrica                                             | Timeline                 |
| ----------------------------------------------------------------------- | --------------------------------------------------- | ------------------------ |
| Validar el interés real en una plataforma web de intercambio de idiomas | 5,000 usuarios registrados                          | 3 meses post-lanzamiento |
| Demostrar retención semanal significativa                               | ≥ 40% de Week-1 Retention                           | Continuo                 |
| Asegurar engagement conversacional mínimo                               | ≥ 5 mensajes enviados por usuario activo por semana | Continuo                 |

**KPIs principales (medidos desde el lanzamiento):**

| KPI                                  | Definición                                                                                   | Target (3 meses) |
| ------------------------------------ | -------------------------------------------------------------------------------------------- | ---------------- |
| **MAU** (Usuarios Activos Mensuales) | Usuarios únicos que realizan ≥ 1 acción core (enviar mensaje, llamar) en los últimos 30 días | ≥ 1,500          |
| **Week-1 Retention**                 | % de usuarios registrados que vuelven al menos 1 vez en los 7 días posteriores al registro   | ≥ 40%            |
| **Tasa de matching exitoso**         | % de usuarios que envían al menos 1 mensaje después de tener su primera conexión aceptada    | ≥ 60%            |

### 2.3 Casos de Uso Principales

| ID    | Caso de uso                  | Actor               | Flujo resumido                                                                                                          |
| ----- | ---------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| CU-01 | Registrarse en Lang4All      | Visitante           | Completa formulario (email + contraseña o Google OAuth), selecciona idioma nativo y target, y accede al dashboard vacío |
| CU-02 | Completar perfil             | Usuario nuevo       | Sube foto, escribe biografía, selecciona intereses y nivel de idioma                                                    |
| CU-03 | Buscar compañeros            | Usuario autenticado | Aplica filtros (idioma, intereses), navega resultados, visualiza perfiles                                               |
| CU-04 | Enviar solicitud de conexión | Usuario autenticado | Desde un perfil, pulsa "Conectar", se envía notificación al destinatario                                                |
| CU-05 | Aceptar / rechazar solicitud | Usuario autenticado | Recibe notificación, revisa perfil del solicitante, acepta o rechaza                                                    |
| CU-06 | Enviar mensaje de texto      | Usuario conectado   | Abre chat con compañero aceptado, escribe y envía mensaje en tiempo real                                                |
| CU-07 | Traducir un mensaje          | Usuario conectado   | Pulsa "Traducir" sobre un mensaje entrante o saliente; el sistema muestra su significado                                |
| CU-08 | Corregir un mensaje          | Usuario conectado   | Selecciona un mensaje de su compañero, pulsa "Corregir", escribe la versión corregida y opcionalmente añade nota        |
| CU-09 | Iniciar videollamada         | Usuario conectado   | Pulsa "Videollamada" en el chat, el compañero recibe notificación y acepta; se establece conexión WebRTC                |
| CU-10 | Reportar / bloquear usuario  | Usuario autenticado | Desde perfil o chat, pulsa "Reportar" o "Bloquear" y confirma la acción                                                 |

### 2.4 Requisitos No Funcionales

| Dimensión          | Requisito                                                                                                                                                                                                |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Rendimiento**    | Los mensajes de chat deben entregarse en < 500 ms (percentil 95). Las videollamadas deben mantener latencia < 200 ms en condiciones de red normales.                                                     |
| **Disponibilidad** | El sistema debe alcanzar un 99.5% de uptime durante los primeros 6 meses. Ventana de mantenimiento programado: domingo 03:00–05:00 UTC.                                                                  |
| **Seguridad**      | Autenticación mediante JWT con expiración. HTTPS obligatorio. Protección CSRF en todas las rutas. Hash de contraseñas con bcrypt (cost factor ≥ 10). Sanitización de entrada contra XSS e inyección SQL. |
| **Escalabilidad**  | La arquitectura debe soportar un crecimiento vertical (y horizontal donde aplique) para alcanzar 10,000 usuarios concurrentes en el primer año. Base de datos con replicación lectura/escritura.         |
| **Compatibilidad** | La plataforma debe funcionar correctamente en las 2 versiones más recientes de Chrome, Firefox, Safari y Edge. Diseño responsive para tablets y escritorio.                                              |
| **Privacidad**     | Cumplimiento GDPR y LOPDGDD. El usuario debe poder descargar sus datos y eliminar su cuenta en cualquier momento.                                                                                        |
| **WebRTC**         | Las videollamadas deben usar STUN/TURN servers. Caer gracefulmente a solo audio si el ancho de banda es insuficiente.                                                                                    |

---

## Paso 3: Product Roadmap

### Now → Next → Later

| Horizonte            | Timeline            | Enfoque                                                                                   |
| -------------------- | ------------------- | ----------------------------------------------------------------------------------------- |
| **NOW** (MVP)        | Q3 2026 — Q4 2026   | Validar el core: registro, perfiles, matching, chat, traducción, corrección, videollamada |
| **NEXT** (Post-MVP)  | Q1 2027 — Q2 2027   | Retención, monetización y funcionalidades sociales avanzadas                              |
| **LATER** (Escalado) | Q3 2027 en adelante | Ecosistema, internacionalización real, comunidad y plataforma                             |

---

#### NOW — MVP (Q3 2026 – Q4 2026)

| Funcionalidad                                                     | Prioridad | Estado estimado |
| ----------------------------------------------------------------- | --------- | --------------- |
| Registro con email y Google OAuth                                 | P0        | ✅ MVP          |
| Perfil de usuario (foto, bio, idiomas, intereses)                 | P0        | ✅ MVP          |
| Búsqueda de compañeros por idioma e intereses                     | P0        | ✅ MVP          |
| Solicitudes de conexión (enviar / aceptar / rechazar)             | P0        | ✅ MVP          |
| Chat de texto en tiempo real                                      | P0        | ✅ MVP          |
| Traducción de mensajes (botón por mensaje)                        | P0        | ✅ MVP          |
| Corrección de mensajes entre pares                                | P0        | ✅ MVP          |
| Videollamada / Audiollamada 1:1 (WebRTC)                          | P0        | ✅ MVP          |
| Notificaciones en tiempo real (nuevo mensaje, solicitud, llamada) | P0        | ✅ MVP          |
| Reporte y bloqueo de usuarios                                     | P0        | ✅ MVP          |
| Dashboard de conversaciones activas                               | P1        | ✅ MVP          |

#### NEXT — Post-MVP (Q1 2027 – Q2 2027)

| Funcionalidad                                                        | Objetivo              |
| -------------------------------------------------------------------- | --------------------- |
| Plan Pro / Suscripción premium (más traducciones, filtros avanzados) | Monetización temprana |
| Verificación de identidad (documento + selfie)                       | Seguridad y confianza |
| Lista de "amigos" / favoritos                                        | Retención             |
| Búsqueda por ubicación (ciudad / país)                               | Mejora de matching    |
| Indicador "Ahora disponible" / estado online                         | Mejora de experiencia |
| Historial de correcciones guardadas                                  | Valor educativo       |
| Temas de conversación sugeridos ("Conversation starters")            | Engagement            |
| Modo oscuro                                                          | UX                    |

#### LATER — Escalado (Q3 2027 en adelante)

| Funcionalidad                                         | Objetivo                |
| ----------------------------------------------------- | ----------------------- |
| Language Parties (salas de audio grupales por idioma) | Comunidad y retención   |
| Gamificación (rachas, niveles, insignias)             | Engagement              |
| Feed social tipo "publicaciones" de la comunidad      | Comunidad               |
| App móvil nativa (iOS + Android)                      | Expansión de canales    |
| Mercado de tutores (pago por sesión)                  | Nueva línea de ingresos |
| Traducción automática de toda la conversación (AI)    | Diferenciación          |
| Tests de nivel integrados                             | Valor educativo         |
| API pública para integraciones                        | Ecosistema              |

---

## Paso 4: Definición de Épicas

### Épicas del MVP (ordenadas por valor de negocio)

| ID  | Épica                                  | Descripción                                                                                                                                    | Valor de Negocio                                                                                                                                              |
| --- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E1  | **Conexión entre usuarios (Matching)** | Permitir a los usuarios registrarse, crear su perfil, buscar compañeros por idioma e intereses, y gestionar solicitudes de conexión.           | **Es la puerta de entrada.** Sin matching no hay intercambio. Resuelve el problema principal de "no sé con quién practicar".                                  |
| E2  | **Comunicación 1:1 (Chat + Llamadas)** | Proveer chat de texto en tiempo real, videollamada y audiollamada uno a uno con herramientas lingüísticas integradas (traducción, corrección). | **Es el motor del producto.** Sin comunicación no hay aprendizaje. Traducción y corrección eliminan la fricción y diferencian Lang4All de un chat cualquiera. |
| E3  | **Onboarding y Registro**              | Flujo de registro con email/Google, selección de idiomas y primer recorrido guiado por la plataforma.                                          | **Primera impresión.** Un onboarding fluido reduce el abandono temprano y maximiza la conversión de visitante a usuario activo.                               |
| E4  | **Experiencia base (UI/UX global)**    | Dashboard de conversaciones, navegación global, diseño responsive, gestión de cuenta y configuración de perfil.                                | **Higiene del producto.** Sin una base sólida, el usuario no confía ni vuelve. Impacta directamente en retención.                                             |
| E5  | **Moderación y Seguridad**             | Reporte de usuarios, bloqueo, panel de administración para revisar reportes.                                                                   | **Confianza y sostenibilidad.** Una comunidad sin moderación se deteriora rápidamente. Es crítica para la propuesta de valor.                                 |
| E6  | **Notificaciones**                     | Sistema de notificaciones en tiempo real para eventos clave: nuevo mensaje, solicitud de conexión, llamada entrante.                           | **Re-engagement.** Sin notificaciones, los usuarios olvidan la plataforma. Impacta directamente en Week-1 Retention y MAU.                                    |

### Mapa de Funcionalidades → Épicas

| Funcionalidad                 | Épica                 |
| ----------------------------- | --------------------- |
| Registro email / Google       | E3 (Onboarding)       |
| Selección de idiomas          | E3 (Onboarding)       |
| Perfil de usuario             | E1 (Matching)         |
| Búsqueda y filtros            | E1 (Matching)         |
| Solicitudes de conexión       | E1 (Matching)         |
| Chat de texto en tiempo real  | E2 (Comunicación)     |
| Traducción integrada          | E2 (Comunicación)     |
| Corrección de mensajes        | E2 (Comunicación)     |
| Videollamada / Audiollamada   | E2 (Comunicación)     |
| Dashboard de conversaciones   | E4 (Experiencia base) |
| Configuración de cuenta       | E4 (Experiencia base) |
| Reporte y bloqueo             | E5 (Moderación)       |
| Notificaciones en tiempo real | E6 (Notificaciones)   |

---

## Paso 5: Desglose en Historias de Usuario

A continuación se desglosan las **2 Épicas de mayor valor** del MVP:

- **E1 — Conexión entre usuarios (Matching)**
- **E2 — Comunicación 1:1 (Chat + Llamadas)**

---

### Épica E1: Conexión entre usuarios (Matching)

#### HU-01: Registro con selección de idiomas

> **Como** visitante,
> **quiero** registrarme indicando mi idioma nativo y el idioma que quiero aprender,
> **para que** la plataforma pueda mostrarme compañeros compatibles desde el primer momento.

**Criterios de Aceptación:**

1. **Registro exitoso con email**
   - **Given** un visitante en la página de registro
   - **When** completa todos los campos (nombre, email, contraseña), selecciona su idioma nativo y al menos un idioma a aprender, y pulsa "Crear cuenta"
   - **Then** el sistema crea su cuenta, envía un email de verificación y redirige al dashboard con un mensaje de bienvenida

2. **Registro con Google OAuth**
   - **Given** un visitante en la página de registro
   - **When** pulsa "Continuar con Google" y autoriza los permisos
   - **Then** el sistema crea su cuenta con los datos de Google, le solicita seleccionar idioma nativo y target (modal), y al completar redirige al dashboard

3. **Validación de campos obligatorios**
   - **Given** un visitante en la página de registro
   - **When** intenta enviar el formulario sin completar el campo de idioma a aprender
   - **Then** el sistema muestra un mensaje de error "Debes seleccionar al menos un idioma que quieras aprender" y no crea la cuenta

4. **Email ya registrado**
   - **Given** un visitante con un email que ya existe en el sistema
   - **When** intenta registrarse con ese email
   - **Then** el sistema muestra un error "Este email ya está registrado. ¿Quieres iniciar sesión?" y no crea la cuenta

5. **Contraseña mínima de seguridad**
   - **Given** un visitante en la página de registro
   - **When** introduce una contraseña de menos de 8 caracteres
   - **Then** el botón "Crear cuenta" permanece deshabilitado y se muestra la indicación "Mínimo 8 caracteres"

6. **Email de verificación no enviado**
   - **Given** un usuario que acaba de completar el registro con email
   - **When** el servicio de email (MailJet) no responde o falla
   - **Then** el sistema muestra un aviso "No pudimos enviarte el email de verificación. Puedes reenviarlo desde tu perfil" y permite el acceso a la plataforma

7. **Selector de idiomas disponibles**
   - **Given** un visitante en la página de registro
   - **When** abre el selector de idioma nativo o idioma a aprender
   - **Then** solo puede elegir de la lista predefinida de idiomas soportados por la plataforma

---

#### HU-02: Completar perfil

> **Como** usuario recién registrado,
> **quiero** completar mi perfil con foto, intereses y una breve descripción,
> **para que** otros usuarios puedan conocerme antes de aceptar mi solicitud de conexión.

**Criterios de Aceptación:**

1. **Subida de foto de perfil**
   - **Given** un usuario autenticado en la página de edición de perfil
   - **When** selecciona una imagen JPG o PNG de menos de 5 MB y pulsa "Guardar"
   - **Then** el sistema procesa la imagen, la redimensiona a 400×400 px, la almacena y la muestra en la vista previa del perfil

2. **Campos opcionales e intereses**
   - **Given** un usuario autenticado en la página de edición de perfil
   - **When** escribe una biografía de hasta 500 caracteres, selecciona entre 1 y 5 intereses (ej. "Música, Viajes, Tecnología") y pulsa "Guardar"
   - **Then** el sistema persiste los cambios y muestra el perfil actualizado públicamente

3. **Perfil incompleto permitido**
   - **Given** un usuario recién registrado que aún no ha completado su perfil
   - **When** navega por la plataforma sin haber subido foto ni escrito biografía
   - **Then** el sistema le permite usar todas las funcionalidades, mostrando un recordatorio suave "Completa tu perfil para atraer más compañeros"

4. **Error en subida de imagen**
   - **Given** un usuario en la página de edición de perfil
   - **When** intenta subir una imagen que supera los 5 MB o no es formato JPG/PNG
   - **Then** el sistema muestra un toast de error "Formato no válido o archivo demasiado grande. Usa JPG o PNG de menos de 5 MB"

5. **Límite de intereses**
   - **Given** un usuario en la página de edición de perfil
   - **When** intenta seleccionar más de 5 intereses
   - **Then** el sistema muestra un aviso "Puedes seleccionar un máximo de 5 intereses" y no permite añadir más hasta que deseleccione alguno

6. **Visibilidad del perfil**
   - **Given** un usuario con perfil completado
   - **When** otro usuario autenticado busca compañeros o visualiza perfiles
   - **Then** puede ver el nombre, foto, idiomas, nivel, intereses y biografía del usuario (correo electrónico NO visible)

---

#### HU-03: Buscar compañeros por idioma

> **Como** usuario autenticado,
> **quiero** buscar usuarios que hablen el idioma que estoy aprendiendo y quieran aprender mi idioma nativo,
> **para que** pueda encontrar compañeros compatibles y enviarles una solicitud de conexión.

**Criterios de Aceptación:**

1. **Búsqueda con filtros combinados**
   - **Given** un usuario autenticado en la página de "Descubrir"
   - **When** selecciona "Yo aprendo: Alemán" y "Mi idioma nativo: Español"
   - **Then** el sistema muestra una lista paginada de usuarios que hablan alemán nativo y quieren aprender español, ordenados por relevancia (intereses comunes primero)

2. **Resultado vacío**
   - **Given** un usuario autenticado en la página de "Descubrir"
   - **When** selecciona una combinación de idiomas sin resultados (ej. "Yo aprendo: Islandés" y "Mi idioma nativo: Swahili")
   - **Then** el sistema muestra un mensaje amigable "No encontramos compañeros con esa combinación. ¿Quieres probar con otro idioma?" y sugiere combinaciones populares

3. **Búsqueda con un solo idioma target**
   - **Given** un usuario que aprende múltiples idiomas (ej. francés y alemán)
   - **When** realiza una búsqueda de compañeros
   - **Then** debe seleccionar un único idioma a aprender por búsqueda (puede repetir la búsqueda para cada idioma)

4. **Paginación de resultados**
   - **Given** un usuario autenticado en la página de "Descubrir"
   - **When** la búsqueda devuelve más de 20 resultados
   - **Then** se muestran los primeros 20 y el usuario puede cargar más con scroll infinito

5. **Usuarios bloqueados excluidos**
   - **Given** un usuario que ha bloqueado a otro usuario
   - **When** realiza una búsqueda de compañeros
   - **Then** el usuario bloqueado NO aparece en los resultados de búsqueda

6. **Usuarios offline visibles**
   - **Given** un usuario autenticado en la página de "Descubrir"
   - **When** busca compañeros
   - **Then** se muestran todos los usuarios que coinciden con los filtros, independientemente de si están conectados o no (sin indicador de estado online en MVP)

---

#### HU-04: Enviar y gestionar solicitudes de conexión

> **Como** usuario autenticado,
> **quiero** enviar solicitudes de conexión a otros usuarios y aceptar o rechazar las que recibo,
> **para que** podamos empezar a conversar solo cuando ambas partes estén de acuerdo.

**Criterios de Aceptación:**

1. **Envío de solicitud**
   - **Given** un usuario autenticado visualizando el perfil de otro usuario con quien no tiene conexión activa ni solicitud pendiente
   - **When** pulsa "Conectar" y opcionalmente escribe un mensaje de presentación
   - **Then** el sistema crea una solicitud pendiente, notifica al destinatario y muestra "Solicitud enviada" en el perfil

2. **Aceptación y creación del chat**
   - **Given** un usuario autenticado con una solicitud de conexión pendiente
   - **When** pulsa "Aceptar" en la notificación o en la lista de solicitudes
   - **Then** el sistema crea un chat entre ambos usuarios, notifica al remitente y redirige a la conversación recién creada

3. **Rechazo de solicitud**
   - **Given** un usuario autenticado con una solicitud de conexión pendiente
   - **When** pulsa "Rechazar"
   - **Then** el sistema elimina la solicitud, no notifica al remitente, y el perfil vuelve a estar disponible para una futura conexión

4. **Solicitud duplicada bloqueada**
   - **Given** un usuario A que ya envió una solicitud al usuario B (en cualquier estado: pendiente, aceptada o rechazada)
   - **When** el usuario A intenta enviar otra solicitud al usuario B
   - **Then** el sistema muestra un aviso "Ya existe una solicitud o conexión con este usuario" y no crea una nueva solicitud

5. **Solicitud a usuario que te bloqueó**
   - **Given** un usuario A que ha sido bloqueado por el usuario B
   - **When** el usuario A intenta enviar una solicitud de conexión al usuario B
   - **Then** el sistema muestra "No se puede enviar la solicitud a este usuario"

6. **Sin límite de solicitudes pendientes**
   - **Given** un usuario autenticado con múltiples solicitudes pendientes
   - **When** envía una nueva solicitud de conexión a otro usuario
   - **Then** el sistema permite el envío sin restricción de cantidad (el límite se evaluará en iteraciones futuras)

7. **Solicitud entre usuarios ya conectados**
   - **Given** dos usuarios que ya tienen una conexión aceptada
   - **When** uno de ellos intenta enviar una nueva solicitud de conexión al otro
   - **Then** el sistema muestra "Ya son compañeros. Puedes iniciar una conversación desde vuestro chat"

---

### Épica E2: Comunicación 1:1 (Chat + Llamadas)

#### HU-05: Enviar y recibir mensajes de texto en tiempo real

> **Como** usuario conectado con un compañero,
> **quiero** enviar y recibir mensajes de texto en tiempo real,
> **para que** podamos mantener una conversación fluida y natural.

**Criterios de Aceptación:**

1. **Envío y recepción instantánea**
   - **Given** dos usuarios con una conexión activa y el chat abierto
   - **When** el Usuario A escribe un mensaje y pulsa "Enviar"
   - **Then** el mensaje aparece inmediatamente en la conversación del Usuario A con estado "✓" (enviado), y en menos de 500 ms aparece en la pantalla del Usuario B con estado "✓✓" (recibido)

2. **Indicador "escribiendo..."**
   - **Given** dos usuarios con una conexión activa y el chat abierto
   - **When** el Usuario A comienza a escribir en el campo de texto
   - **Then** el Usuario B ve un indicador "escribiendo..." en la conversación, que desaparece cuando el Usuario A deja de escribir por más de 3 segundos o envía el mensaje

3. **Mensaje vacío no permitido**
   - **Given** un usuario autenticado con el chat abierto
   - **When** intenta enviar un mensaje con solo espacios en blanco
   - **Then** el botón "Enviar" permanece deshabilitado y no se envía ningún mensaje

4. **Longitud máxima del mensaje**
   - **Given** un usuario escribiendo un mensaje en el chat
   - **When** el texto supera los 2,000 caracteres
   - **Then** el campo de texto no permite escribir más y se muestra un contador "X/2000"

5. **Caracteres especiales y emoji**
   - **Given** un usuario escribiendo un mensaje en el chat
   - **When** incluye emoji, acentos o caracteres especiales (UTF-8 completo)
   - **Then** el sistema los envía y muestra correctamente en ambos lados de la conversación

6. **Historial de mensajes con scroll**
   - **Given** dos usuarios con una conexión activa y una conversación con más de 50 mensajes
   - **When** uno de ellos abre el chat
   - **Then** se muestran los últimos 50 mensajes; al hacer scroll hacia arriba se cargan los 50 siguientes de forma progresiva

7. **Error de red al enviar mensaje**
   - **Given** un usuario enviando un mensaje
   - **When** la conexión de red falla durante el envío
   - **Then** el sistema muestra un icono de error junto al mensaje y un botón "Reintentar"; reintenta automáticamente una vez al recuperar la conexión

8. **Mensaje offline en cola**
   - **Given** un usuario sin conexión a internet
   - **When** escribe y pulsa "Enviar"
   - **Then** el mensaje se guarda localmente con estado "Pendiente" y se envía automáticamente cuando se recupere la conexión

---

#### HU-06: Traducir un mensaje al instante

> **Como** usuario que recibe un mensaje en un idioma que no domina por completo,
> **quiero** pulsar un botón "Traducir" sobre ese mensaje,
> **para que** pueda entender su significado sin salir de la conversación.

**Criterios de Aceptación:**

1. **Traducción de mensaje entrante**
   - **Given** un usuario autenticado en una conversación
   - **When** recibe un mensaje en un idioma diferente al suyo y pulsa "Traducir" sobre ese mensaje
   - **Then** el sistema muestra debajo del mensaje original el texto traducido al idioma nativo del usuario, con una etiqueta "Traducido automáticamente"

2. **Traducción de mensaje saliente**
   - **Given** un usuario autenticado en una conversación
   - **When** escribe un mensaje en su idioma nativo y pulsa "Traducir antes de enviar"
   - **Then** el sistema muestra una previsualización de la traducción al idioma del compañero; el usuario puede elegir enviar el original, la traducción, o ambos

3. **Servicio de traducción no disponible**
   - **Given** un usuario que pulsa "Traducir" sobre un mensaje
   - **When** DeepL API no responde o está caído
   - **Then** el sistema muestra un aviso "Traducción no disponible temporalmente. Inténtalo de nuevo más tarde"

4. **Límite de caracteres para traducción**
   - **Given** un usuario que solicita traducir un mensaje
   - **When** el texto supera los 5,000 caracteres
   - **Then** el sistema muestra un aviso "El texto es demasiado largo para traducir (máximo 5,000 caracteres)"

5. **Idioma no soportado por DeepL**
   - **Given** un usuario que solicita traducir un mensaje
   - **When** la combinación de idioma origen → destino no está soportada por DeepL
   - **Then** el sistema muestra "Traducción no disponible para esta combinación de idiomas"

6. **Uso ilimitado de traducciones**
   - **Given** un usuario autenticado en cualquier momento
   - **When** solicita traducir un mensaje
   - **Then** el sistema procesa la petición sin restricción de número de traducciones por día o por usuario (se evaluará en iteraciones futuras)

---

#### HU-07: Corregir un mensaje del compañero

> **Como** usuario que ve un error en el mensaje de su compañero,
> **quiero** marcar y corregir ese mensaje,
> **para que** mi compañero aprenda la forma correcta y la conversación tenga valor educativo.

**Criterios de Aceptación:**

1. **Corrección con resaltado**
   - **Given** un usuario autenticado en una conversación con un mensaje visible de su compañero
   - **When** selecciona el mensaje, pulsa "Corregir", escribe la versión corregida, y opcionalmente añade una nota explicativa, y pulsa "Enviar corrección"
   - **Then** el mensaje original aparece tachado o resaltado con la corrección debajo en un color distintivo (ej. fondo verde), visible para ambos usuarios

2. **Notificación de corrección recibida**
   - **Given** un usuario autenticado que ha recibido una corrección en uno de sus mensajes
   - **When** la corrección se entrega
   - **Then** el sistema muestra una notificación sutil "Tu compañero corrigió tu mensaje" y resalta visualmente la corrección en la conversación

3. **Edición o eliminación de corrección**
   - **Given** un usuario que ha enviado una corrección
   - **When** pulsa "Editar" o "Eliminar" sobre su propia corrección (dentro de los primeros 5 minutos)
   - **Then** el sistema actualiza o elimina la corrección y ambos usuarios ven el cambio reflejado en la conversación

4. **Una sola corrección por mensaje**
   - **Given** un mensaje que ya tiene una corrección del compañero
   - **When** el compañero intenta corregir el mismo mensaje otra vez
   - **Then** el sistema sobreescribe la corrección anterior con la nueva (solo se muestra la última)

5. **No se pueden corregir mensajes propios**
   - **Given** un usuario en una conversación
   - **When** selecciona uno de sus propios mensajes y busca la opción "Corregir"
   - **Then** la opción "Corregir" no aparece (solo está disponible para los mensajes del compañero)

6. **Longitud máxima de la corrección**
   - **Given** un usuario escribiendo una corrección
   - **When** el texto corregido supera los 1,000 caracteres
   - **Then** el campo no permite escribir más y se muestra un contador "X/1000"

7. **Solo el compañero puede corregir**
   - **Given** una conversación entre el usuario A y el usuario B
   - **When** un usuario C (que no es el compañero de conversación) intenta acceder a la función de corrección
   - **Then** la función no está disponible para usuarios que no sean el compañero de conexión aceptada

---

#### HU-08: Iniciar y recibir videollamada / audiollamada

> **Como** usuario que quiere practicar su pronunciación,
> **quiero** iniciar una videollamada o audiollamada con mi compañero,
> **para que** pueda tener una conversación oral en tiempo real directamente desde el navegador.

**Criterios de Aceptación:**

1. **Inicio de videollamada**
   - **Given** dos usuarios con una conexión activa y el chat abierto
   - **When** el Usuario A pulsa el icono de "Videollamada"
   - **Then** el sistema solicita permiso de cámara y micrófono al Usuario A, envía una notificación de llamada entrante al Usuario B, y cuando el Usuario B acepta, se establece la conexión WebRTC con video bidireccional

2. **Degradación a solo audio**
   - **Given** una videollamada activa entre dos usuarios
   - **When** la conexión detecta un ancho de banda insuficiente (tasa de frames < 10 FPS durante 5 segundos)
   - **Then** el sistema desactiva automáticamente el video de ambos lados y muestra el mensaje "Se desactivó el video por calidad de conexión" con la opción de reactivar manualmente

3. **Finalización de llamada**
   - **Given** una videollamada o audiollamada activa
   - **When** cualquiera de los dos usuarios pulsa "Colgar"
   - **Then** la llamada termina para ambos, la UI vuelve al chat y se muestra un mensaje del sistema "Llamada finalizada — duración: XX:XX"

4. **Permiso de cámara/micrófono denegado**
   - **Given** un usuario que intenta iniciar una videollamada
   - **When** declina o bloquea el permiso de cámara o micrófono en el navegador
   - **Then** el sistema muestra un modal con instrucciones "Para usar videollamadas, habilita el acceso a cámara y micrófono en la configuración de tu navegador" y ofrece iniciar llamada de solo audio

5. **Usuario en otra llamada**
   - **Given** un usuario A que intenta iniciar una videollamada con el usuario B
   - **When** el usuario B ya está en una llamada con otro usuario
   - **Then** el sistema muestra un aviso "Este usuario está en otra llamada. Inténtalo más tarde"

6. **Duración sin límite**
   - **Given** dos usuarios en una videollamada activa
   - **When** la llamada supera cualquier duración
   - **Then** la llamada continúa sin interrupción (no hay límite de duración en MVP)

7. **Opción de llamada de solo audio**
   - **Given** un usuario que inicia una llamada con su compañero
   - **When** antes de unirse a la videollamada, elige la opción "Solo audio"
   - **Then** se establece una llamada de solo audio (sin video) entre ambos usuarios

8. **Servicio de videollamadas no disponible**
   - **Given** un usuario que intenta iniciar una videollamada
   - **When** LiveKit Cloud no responde o está caído
   - **Then** el sistema muestra "Servicio de videollamadas no disponible temporalmente. Inténtalo más tarde"

---

## Paso 6: Diagrama de Arquitectura (C4)

### 6.1 Nivel 1 — Contexto del Sistema

> Muestra Lang4All como una caja negra y su relación con actores y servicios externos.

```mermaid
C4Context
    title Lang4All — Contexto del Sistema (Nivel 1)

    Person(user, "Usuario", "Estudiante de idiomas o hablante nativo que quiere practicar conversación real")

    System(lang4all, "Lang4All", "Plataforma web de intercambio de idiomas. Conecta estudiantes con hablantes nativos para práctica conversacional bidireccional.")

    System_Ext(deepl, "DeepL API", "Servicio de traducción de alta calidad")
    System_Ext(livekit, "LiveKit Cloud", "Plataforma de videollamadas WebRTC gestionada")
    System_Ext(imagekit, "ImageKit", "CDN y procesamiento de imágenes")
    System_Ext(mailjet, "MailJet", "Envío de emails transaccionales")
    System_Ext(supabase, "Supabase", "Backend-as-a-Service: PostgreSQL, Auth, Realtime")
    System_Ext(google, "Google OAuth", "Proveedor de autenticación social")

    Rel(user, lang4all, "Usa la plataforma diariamente")
    Rel(lang4all, supabase, "Almacena datos, autentica usuarios, realtime")
    Rel(lang4all, deepl, "Traduce mensajes bajo demanda")
    Rel(lang4all, livekit, "Gestiona videollamadas 1:1")
    Rel(lang4all, imagekit, "Almacena y procesa fotos de perfil")
    Rel(lang4all, mailjet, "Envía emails de verificación y notificaciones")
    Rel(lang4all, google, "Autentica usuarios vía OAuth")
```

### 6.2 Nivel 2 — Contenedores

> Descompone Lang4All en sus contenedores principales: Frontend, Backend, Datos y Servicios Externos.

```mermaid
C4Container
    title Lang4All — Contenedores (Nivel 2)

    Person(user, "Usuario", "Estudiante de idiomas")

    Container_Boundary(frontend, "Frontend — React") {
        Container(react_app, "React App", "React + Vite + TypeScript", "SPA que renderiza la interfaz: chat, perfiles, videollamada y búsqueda")
    }

    Container_Boundary(backend, "Backend — Node.js") {
        Container(express_api, "Express API", "Node.js + Express + TypeScript", "API REST que gestiona la lógica de negocio: usuarios, conexiones, mensajes, traducciones y llamadas")
    }

    Container_Boundary(data, "Capa de Datos — Supabase") {
        ContainerDb(postgres, "PostgreSQL", "Supabase Database", "Almacena usuarios, mensajes, conexiones, idiomas, intereses y caché de traducciones")
        Container(supabase_auth, "Supabase Auth", "GoTrue", "Gestiona registro, login, JWT y OAuth (Google)")
        Container(supabase_realtime, "Supabase Realtime", "WebSocket", "Mensajes en tiempo real y notificaciones del chat")
    }

    Container_Boundary(external, "Servicios Externos") {
        Container(livekit_cloud, "LiveKit Cloud", "WebRTC", "Servidor de videollamadas 1:1 con STUN/TURN gestionado")
        Container(deepl_api, "DeepL API", "REST", "Traducción de mensajes bajo demanda")
        Container(imagekit_cdn, "ImageKit", "CDN + Transform", "Almacenamiento, redimensionado y CDN de fotos de perfil")
        Container(mailjet_svc, "Mailjet", "SMTP + API", "Envío de correos de verificación y recuperación de contraseña")
    }

    Rel(user, react_app, "Interactúa vía navegador")

    Rel(react_app, express_api, "HTTP/JSON (REST)")
    Rel(react_app, supabase_auth, "SDK JS (Auth)")
    Rel(react_app, supabase_realtime, "WebSocket")

    Rel(express_api, postgres, "Prisma ORM")
    Rel(express_api, deepl_api, "HTTP REST")
    Rel(express_api, livekit_cloud, "LiveKit Server SDK")
    Rel(express_api, imagekit_cdn, "Upload API")
    Rel(express_api, mailjet_svc, "HTTP API")

    Rel(supabase_auth, postgres, "Datos de autenticación")
    Rel(supabase_realtime, postgres, "CDC / Realtime Subscriptions")
```

### 6.3 Nivel 3 — Componentes del Backend (Express API)

> Desglosa los componentes internos del servidor Express.

```mermaid
C4Component
title Lang4All — Componentes del Backend (Nivel 3)

Container_Ext(react_app, "React App", "Frontend")
ContainerDb_Ext(postgres, "PostgreSQL", "Base de datos")
Container_Ext(deepl_api, "DeepL API", "Traducción")
Container_Ext(livekit_cloud, "LiveKit Cloud", "Videollamadas")
Container_Ext(supabase_auth, "Supabase Auth", "Autenticación")

Boundary(api_boundary, "Express API Server", "container") {

    Component(auth_middleware, "Auth Middleware", "JWT Verification", "Valida tokens de Supabase Auth y extrae el usuario del request")
    Component(auth_routes, "Auth Routes", "REST API", "Registro, login y OAuth")
    Component(user_routes, "User Routes", "REST API", "Gestión de perfiles y búsqueda")
    Component(connection_routes, "Connection Routes", "REST API", "Solicitudes de conexión")
    Component(message_routes, "Message Routes", "REST API", "Mensajería")
    Component(translation_routes, "Translation Routes", "REST API", "Proxy hacia DeepL con caché")
    Component(call_routes, "Call Routes", "REST API", "Generación de tokens LiveKit")
    Component(report_routes, "Report Routes", "REST API", "Moderación")
    Component(ws_emitter, "Realtime Emitter", "Supabase Realtime Client", "Eventos en tiempo real")

}

Rel(react_app, auth_routes, "HTTP")
Rel(react_app, user_routes, "HTTP")
Rel(react_app, connection_routes, "HTTP")
Rel(react_app, message_routes, "HTTP")
Rel(react_app, translation_routes, "HTTP")
Rel(react_app, call_routes, "HTTP")
Rel(react_app, report_routes, "HTTP")

Rel(auth_routes, auth_middleware, "Valida JWT")
Rel(auth_routes, supabase_auth, "SDK Auth")

Rel(user_routes, postgres, "Prisma ORM")
Rel(connection_routes, postgres, "Prisma ORM")
Rel(message_routes, postgres, "Prisma ORM")
Rel(message_routes, ws_emitter, "Emite new_message")

Rel(translation_routes, deepl_api, "REST")
Rel(translation_routes, postgres, "Consulta caché")

Rel(call_routes, livekit_cloud, "Server SDK")

Rel(report_routes, postgres, "Prisma ORM")
```

### 6.4 Stack Tecnológico — Resumen

| Capa            | Tecnología                     | Proveedor / Hosting  |
| --------------- | ------------------------------ | -------------------- |
| Frontend        | React + Vite + TypeScript      | Railway (Dockerfile) |
| Backend         | Node.js + Express + TypeScript | Railway (Dockerfile) |
| ORM             | Prisma                         | —                    |
| Base de datos   | PostgreSQL                     | Supabase (free tier) |
| Auth            | Supabase Auth (GoTrue)         | Supabase             |
| Realtime (chat) | Supabase Realtime              | Supabase             |
| Videollamadas   | LiveKit Cloud                  | LiveKit              |
| Traducción      | DeepL API                      | DeepL                |
| Imágenes        | ImageKit                       | ImageKit             |
| Email           | MailJet                        | MailJet              |
| Deploy          | Docker en Railway              | Railway              |
| Auth social     | Google OAuth                   | Google Cloud         |

---

## Paso 7: Diagrama de Modelo de Datos (ER)

### 7.1 Diagrama Entidad-Relación

```mermaid
erDiagram
    USERS ||--o{ USER_LANGES : "tiene idiomas"
    USERS ||--o{ USER_INTERESTS : "tiene intereses"
    USERS ||--o{ CONNECTIONS_REQ : "envía solicitud"
    USERS ||--o{ CONNECTIONS_REC : "recibe solicitud"
    USERS ||--o{ MESSAGES : "envía mensajes"
    USERS ||--o{ MSG_CORRECTIONS : "realiza correcciones"
    USERS ||--o{ REPORTS : "genera reportes"
    USERS ||--o{ BLOCKED_USERS : "bloquea usuarios"

    LANGUAGES ||--o{ USER_LANGES : "asociado a"
    INTERESTS ||--o{ USER_INTERESTS : "asociado a"

    CONNECTIONS ||--o{ MESSAGES : "contiene"
    MESSAGES ||--o{ MSG_CORRECTIONS : "tiene correcciones"

    USERS {
        uuid id PK "Supabase Auth UUID"
        string email UK "Email del usuario"
        string name "Nombre completo"
        string avatar_url "URL foto (ImageKit)"
        text bio "Biografía (max 500 chars)"
        enum proficiency_level "beginner | standard | advanced"
        boolean is_active "Cuenta activa"
        timestamp created_at "Fecha de registro"
        timestamp updated_at "Última actualización"
    }

    LANGUAGES {
        int id PK "Auto-increment"
        string code UK "ISO 639-1 (ej: es, en, de)"
        string name "Nombre en español (ej: Español)"
        string native_name "Nombre nativo (ej: Español)"
        boolean is_active "Visible en la plataforma"
    }

    USER_LANGES {
        uuid user_id FK "Referencia a users.id"
        int language_id FK "Referencia a languages.id"
        enum type "native | target"
    }

    INTERESTS {
        int id PK "Auto-increment"
        string name UK "Nombre del interés (ej: Música)"
        string icon "Emoji o class CSS"
        boolean is_active "Visible en la plataforma"
    }

    USER_INTERESTS {
        uuid user_id FK "Referencia a users.id"
        int interest_id FK "Referencia a interests.id"
    }

    CONNECTIONS {
        uuid id PK "UUID único"
        uuid requester_id FK "Usuario que envía la solicitud"
        uuid receiver_id FK "Usuario que recibe la solicitud"
        enum status "pending | accepted | rejected"
        text request_message "Mensaje opcional de presentación"
        timestamp created_at "Fecha de creación"
        timestamp updated_at "Fecha de última actualización"
    }

    MESSAGES {
        uuid id PK "UUID único"
        uuid connection_id FK "Referencia a connections.id"
        uuid sender_id FK "Usuario que envía el mensaje"
        text content "Contenido del mensaje"
        enum message_type "text | system"
        timestamp created_at "Fecha de envío"
        timestamp read_at "Fecha de lectura (NULL si no leído)"
    }

    MSG_CORRECTIONS {
        uuid id PK "UUID único"
        uuid message_id FK "Mensaje corregido"
        uuid corrector_id FK "Usuario que corrige"
        text corrected_text "Versión corregida del mensaje"
        text note "Nota explicativa opcional"
        timestamp created_at "Fecha de corrección"
        timestamp updated_at "Última actualización"
    }

    TRANSLATIONS {
        uuid id PK "UUID único"
        string source_text_hash UK "Hash SHA-256(source_text + source_lang + target_lang)"
        text source_text "Texto original"
        string source_language "Código idioma origen"
        string target_language "Código idioma destino"
        text translated_text "Texto traducido (DeepL)"
        timestamp created_at "Fecha de traducción"
        timestamp expires_at "Fecha de expiración (30 días)"
    }

    REPORTS {
        uuid id PK "UUID único"
        uuid reporter_id FK "Usuario que reporta"
        uuid reported_id FK "Usuario reportado"
        enum reason "inappropriate | spam | harassment | fake_profile | other"
        text description "Descripción del motivo"
        enum status "pending | reviewed | resolved"
        timestamp created_at "Fecha del reporte"
    }

    BLOCKED_USERS {
        uuid id PK "UUID único"
        uuid blocker_id FK "Usuario que bloquea"
        uuid blocked_id FK "Usuario bloqueado"
        timestamp created_at "Fecha del bloqueo"
    }
```

### 7.2 Descripción de Tablas Principales

| Tabla             | Propósito                                                    | Regla de negocio clave                                                                                                                 |
| ----------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `users`           | Almacena cada usuario registrado                             | `id` sincronizado con Supabase Auth. Un usuario tiene 1 idioma nativo y N idiomas target.                                              |
| `languages`       | Catálogo precargado de idiomas                               | Se insertan ~30 idiomas comunes en el seed. El usuario solo selecciona de esta lista.                                                  |
| `user_languages`  | Relación N:M entre usuarios e idiomas                        | Un usuario tiene exactamente 1 registro con `type=native` y N registros con `type=target`.                                             |
| `interests`       | Catálogo precargado de intereses                             | Se insertan ~15 intereses comunes en el seed.                                                                                          |
| `user_interests`  | Relación N:M entre usuarios e intereses                      | Un usuario selecciona entre 1 y 5 intereses.                                                                                           |
| `connections`     | Solicitudes y conexiones entre usuarios                      | `requester_id ≠ receiver_id`. No pueden existir 2 conexiones entre los mismos usuarios. Índice único en `(requester_id, receiver_id)`. |
| `messages`        | Mensajes de chat entre compañeros conectados                 | Solo se permite enviar mensajes si la conexión tiene `status=accepted`.                                                                |
| `msg_corrections` | Correcciones enviadas por el compañero                       | Un mensaje puede tener múltiples correcciones. El `corrector_id` debe ser el compañero (no el autor del mensaje original).             |
| `translations`    | Cache de traducciones para evitar llamadas repetidas a DeepL | Clave única = hash(source_text + source_lang + target_lang). Expira a los 30 días.                                                     |
| `reports`         | Reportes de usuarios para moderación                         | Un usuario puede reportar a otro una sola vez por el mismo motivo. Estado inicial: `pending`.                                          |
| `blocked_users`   | Usuarios bloqueados                                          | Un usuario bloqueado no puede enviar mensajes ni ver el perfil del bloqueador. Único por par `(blocker_id, blocked_id)`.               |

### 7.3 Índices Recomendados

| Tabla            | Índice                        | Tipo      | Motivo                                                              |
| ---------------- | ----------------------------- | --------- | ------------------------------------------------------------------- |
| `users`          | `idx_users_email`             | UNIQUE    | Búsqueda rápida por email (login)                                   |
| `user_languages` | `idx_user_lang_composite`     | COMPOSITE | Búsqueda de compañeros: `WHERE language_id = ? AND type = 'native'` |
| `connections`    | `idx_conn_requester_receiver` | UNIQUE    | Evitar conexiones duplicadas entre dos usuarios                     |
| `connections`    | `idx_conn_status`             | INDEX     | Filtrar conexiones pendientes por usuario                           |
| `messages`       | `idx_messages_connection_id`  | INDEX     | Carga de historial de chat por conexión                             |
| `messages`       | `idx_messages_created_at`     | INDEX     | Ordenación cronológica de mensajes                                  |
| `translations`   | `idx_translations_hash`       | UNIQUE    | Lookup rápido de cache por hash                                     |
| `reports`        | `idx_reports_status`          | INDEX     | Panel de moderación: filtrar reportes pendientes                    |

---

## Apéndice: Glossary de Términos

| Término                   | Definición                                                            |
| ------------------------- | --------------------------------------------------------------------- |
| **Compañero / Partner**   | Usuario con quien se tiene una conexión aceptada mutuamente           |
| **Conexión**              | Relación bidireccional aceptada entre dos usuarios                    |
| **Solicitud de conexión** | Invitación pendiente de un usuario a otro para conectar               |
| **Idioma nativo**         | Idioma que el usuario domina al nivel de hablante nativo              |
| **Idioma target / meta**  | Idioma que el usuario está aprendiendo                                |
| **Corrección**            | Acción de marcar y enmendar un mensaje ajeno con fines educativos     |
| **Match**                 | Compatibilidad encontrada entre dos usuarios por idiomas e intereses  |
| **WebRTC**                | Protocolo estándar para comunicaciones en tiempo real en el navegador |

---

_Fin del documento — Lang4All Product Documentation v1.0_
