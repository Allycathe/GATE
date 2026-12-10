# GATE

Sistema de seguridad para cadenas de supermercados: permite a los guardias reportar a sospechosos de hurto ("mecheros") con foto y ubicación, reconoce automáticamente si ese rostro ya fue reportado antes en otro local, y avisa en tiempo real a los guardias cercanos cuando se detecta un posible patrón delictual en una zona.

Proyecto semestral del ramo de Ingeniería de Software.

## ¿Qué resuelve?

Los guardias de distintos locales no tienen forma de saber si la persona que tienen enfrente ya fue reportada en otro supermercado de la misma cadena, ni de enterarse cuando hay una seguidilla de incidentes cerca de su propia sucursal. GATE centraliza esos reportes y cruza la información automáticamente:

- Cada reporte queda asociado a un rostro (vector de 128 dimensiones extraído de la foto), así que un mismo sospechoso puede ser identificado aunque cambie de local.
- Cuando se juntan varios reportes en un radio y una ventana de tiempo acotados, el sistema genera una alerta delictual y notifica por push a los guardias de los locales cercanos — sin que nadie tenga que pedirla.

## Arquitectura

```
┌──────────────────────┐        HTTPS / JWT        ┌──────────────────────────┐
│   App Flutter (gate)  │ ─────────────────────────▶│   API Node.js / Express   │
│  Android · iOS · Web  │◀───────────────────────── │        (backend/)         │
└──────────────────────┘      Firebase Cloud        └────────────┬─────────────┘
                               Messaging (push)                   │
                                                                   ▼
                                                        ┌─────────────────────┐
                                                        │   PostgreSQL (15)    │
                                                        │  LISTEN/NOTIFY para  │
                                                        │  alertas delictuales │
                                                        └─────────────────────┘
```

- **App móvil (`gate/`)** — Flutter. Login, mapa de supermercados, creación/edición de reportes con foto, listado de reportes propios y por local, búsqueda de un sospechoso por foto, gestión de guardias (solo admin) y notificaciones push.
- **Backend (`backend/`)** — Node.js + Express. Expone la API REST, corre el reconocimiento facial, evalúa las alertas delictuales y despacha las notificaciones.
- **Base de datos** — PostgreSQL, orquestada junto al backend y pgAdmin vía `docker-compose.yml`.

## Funcionalidades principales

- **Autenticación** por JWT, con recuperación de contraseña por código de 6 dígitos enviado al correo (Brevo/SMTP).
- **Reportes de sospechosos**: foto, descripción, local asociado; la imagen se comprime a WebP y se guarda junto al reporte.
- **Reconocimiento facial** (`@vladmandic/face-api` + TensorFlow.js): al crear un reporte se extrae el descriptor facial y se puede buscar reportes con un rostro similar (por distancia euclidiana, umbral configurable) — tanto a partir de un reporte existente como subiendo una foto nueva sin crear reporte.
- **Alertas delictuales automáticas**: cada reporte nuevo dispara un cálculo de distancia (fórmula de Haversine) contra el resto de los supermercados; si se acumulan suficientes reportes dentro de un radio y una ventana de tiempo, se crea una `crime_alert` en la base de datos.
- **Notificaciones push en tiempo real**: un listener separado escucha el canal `nuevo_evento` de PostgreSQL (`LISTEN/NOTIFY`, disparado por un trigger al insertar en `crime_alert`) y envía la notificación por Firebase Cloud Messaging a los guardias de los locales dentro del radio — además del aviso inmediato al crear cada reporte individual.
- **Gestión de supermercados y guardias**: cualquier usuario puede ver los locales; solo un administrador puede crear/editar/eliminar locales y guardias, restringido siempre a su propio supermercado.
- **Mapa** de supermercados con `flutter_map` + geolocalización del dispositivo.

## Stack técnico

| Capa | Tecnología |
|---|---|
| App móvil | Flutter (Dart), Firebase Core/Messaging, flutter_map, geolocator |
| Backend | Node.js, Express, JWT, bcryptjs |
| Base de datos | PostgreSQL 15, Knex |
| Reconocimiento facial | `@vladmandic/face-api`, `@tensorflow/tfjs-node`, `sharp` |
| Notificaciones | Firebase Admin SDK (Cloud Messaging) |
| Correo | Nodemailer vía Brevo SMTP |
| Infraestructura | Docker / docker-compose (API + PostgreSQL + pgAdmin) |

## Estructura del repositorio

```
GATE/
├── gate/                     # App Flutter
│   ├── lib/
│   │   ├── pages/            # Pantallas (login, reportes, mapa, usuarios, etc.)
│   │   ├── services/         # Cliente HTTP y notificaciones
│   │   ├── custom_widgets/   # Header, navbar, campana de notificaciones
│   │   └── config.dart       # URL base de la API y sesión del usuario
│   └── android/ ios/ web/ ...
├── backend/
│   ├── index.js              # Punto de entrada del servidor Express
│   ├── database/schema.sql   # Esquema de la base de datos
│   └── src/
│       ├── routes/           # auth, usuarios, super(mercados), reportes, demo
│       ├── services/         # faceService, crimeAlertService, notificationListener, emailService
│       └── middleware/       # auth (JWT), isAdmin, compressImage, faceDescriptor
└── docker-compose.yml         # Orquesta API + PostgreSQL + pgAdmin
```

## Modelo de datos

- **users** — guardias/administradores, asociados a un `supermarket` (`isadmin` distingue el rol).
- **supermarket** — locales de la cadena, con coordenadas.
- **report** — reporte de un sospechoso: imagen, descripción, descriptor facial, local y usuario que lo creó.
- **thief** — sospechosos identificados (referencia opcional desde `report`).
- **crime_alert** — alertas generadas automáticamente cuando se agrupan reportes en un radio/ventana de tiempo.
- **password_reset_tokens** — códigos de recuperación de contraseña.

## Cómo levantarlo

### Backend + base de datos

1. Crear un archivo `.env` en la raíz con, al menos:
   ```
   DB_USER=...
   DB_PASSWORD=...
   DB_NAME=...
   PORT=3000
   PGADMIN_EMAIL=...
   PGADMIN_PASSWORD=...
   JWT_SECRET=...
   BREVO_USER=...
   BREVO_SMTP_KEY=...
   BREVO_SENDER=...
   ```
2. Colocar las credenciales de Firebase en `secrets/firebase-service-account.json` (montado por `docker-compose.yml`).
3. Cargar el esquema inicial con `backend/database/schema.sql`.
4. Levantar todo con:
   ```bash
   docker compose up --build
   ```
   Esto expone la API en el puerto `${PORT}` y pgAdmin en `localhost:5050`.

### App Flutter

1. Configurar Firebase para el proyecto (`flutterfire configure`, genera `firebase_options.dart`).
2. Ajustar `baseUrl` en `gate/lib/config.dart` apuntando al backend.
3. Ejecutar:
   ```bash
   cd gate
   flutter pub get
   flutter run
   ```
