# Sistema Integral de Salud Comunitaria y Censo Familiar

Plataforma web institucional para el levantamiento de censos familiares en campo, control de visitas domiciliarias, monitoreo epidemiológico y cumplimiento normativo de datos sensibles de salud (**LFPDPPP**), desarrollada para el Departamento de Enfermería de la **Universidad Autónoma de Aguascalientes (UAA)**.

---

## Arquitectura del Sistema (MVC + Nube)

El proyecto está estructurado bajo el patrón **Modelo-Vista-Controlador (MVC)**, empaquetado en un contenedor **Docker multi-stage** listo para plataformas **PaaS** (Google Cloud Run, Render o Azure Container Apps) y conectado a **MySQL 8** en la nube.

```text
sistema_salud_comunitaria/
├── .github/workflows/
│   └── backup-db.yml           # Respaldo diario cifrado (mysqldump + SSL + AES-256-CBC)
├── client/                     # VISTA: SPA en React 19 + Vite + Tailwind CSS + Chart.js
│   └── src/
│       ├── components/         # Navbar, AvisoPrivacidadModal, notificaciones
│       ├── context/            # AuthContext (JWT y roles)
│       ├── pages/
│       │   ├── Home.jsx
│       │   ├── Login.jsx       # Acceso y registro público restringido a rol Alumno
│       │   ├── Perfil.jsx      # Edición de nombre y cambio de contraseña
│       │   ├── UsuariosAdmin.jsx
│       │   ├── ControlVisitas.jsx # Seguimiento por folio de hogar (AES-256-GCM + Excel/PDF)
│       │   ├── forms/          # CensoWizard (8 secciones + IMC + Consentimiento LFPDPPP)
│       │   └── consultas/      # 8 módulos analíticos y exportación Excel (8 hojas) / PDF
│       └── utils/              # authFetch, chartConfig, exportUtils
├── docs/
│   ├── AVISO_DE_PRIVACIDAD.md
│   ├── AVISO_DE_PRIVACIDAD_INTEGRAL_LFPDPPP.docx
│   └── RESPALDO_Y_RECUPERACION.md  # Runbook de respaldo automático y DRP
├── server/                     # BACKEND: Node.js + Express 4
│   ├── config/                 # db.js (TLS), initSchema.js (12 tablas), encryptionMigration.js
│   ├── controllers/            # authController, censoController, consultasController, visitasController
│   ├── middlewares/            # authMiddleware.js (verifyToken, requireRole)
│   ├── models/                 # 11 modelos SQL parametrizados
│   ├── routes/                 # authRoutes, censoRoutes, consultasRoutes, visitasRoutes
│   ├── sql/
│   │   ├── schema.sql          # DDL completo de las 12 tablas
│   │   └── looker_views.sql    # 5 vistas anonimizadas (vw_bi_*) + usuario bi_reader
│   └── utils/crypto.js         # Cifrado autenticado AES-256-GCM por campo
├── Dockerfile                  # Build multi-stage (React + Node 20 Alpine, USER node, HEALTHCHECK)
├── .dockerignore
├── .env.example                # Plantilla de variables de entorno (sin secretos)
└── index.js                    # Punto de entrada
```

---

## Seguridad, Cifrado y Cumplimiento Legal

* **Autenticación y RBAC:** Tokens **JWT** y contraseñas con **bcrypt** (`salt = 10`). Roles: `alumno`, `profesor` y `admin`.
* **Cifrado en reposo (AES-256-GCM):** Campos sensibles (`responsable`, `calle`, `exterior`, `manzana`, `religion`, `nombre`, `ocupacion`, `causaFallecido`, `hallazgos`, `acciones_realizadas`, etc.) cifrados por campo con IV aleatorio y `authTag`.
* **Cifrado en tránsito:** Soporte TLS 1.2+ hacia MySQL (`DB_SSL=true`) y cabeceras HSTS / redirección HTTPS (`FORCE_HTTPS=true`).
* **Mínimo privilegio:** Contenedor ejecutado como usuario no-root (`USER node`), usuario BI de solo lectura sobre vistas anonimizadas (`bi_reader`) y usuario operativo `app_censo` recomendado.
* **LFPDPPP / NOM-004-SSA3-2012:** Aviso de Privacidad Integral y consentimiento informado obligatorio antes de registrar un censo.

---

## Respaldo Automático y Tablero BI

* **Respaldos diarios:** Configurados en `.github/workflows/backup-db.yml` (retención de 30 días en artefactos cifrados `.sql.gz.enc`). Procedimiento de restauración en [`docs/RESPALDO_Y_RECUPERACION.md`](docs/RESPALDO_Y_RECUPERACION.md).
* **Looker Studio / Power BI:** Ejecutar `server/sql/looker_views.sql` en MySQL y conectar el tablero usando el usuario `bi_reader` sobre las 5 vistas anonimizadas `vw_bi_*`.

---

## Puesta en Marcha Local o Docker

```bash
# 1. Instalar dependencias y compilar frontend
npm install && npm --prefix client install && npm run build

# 2. Configurar .env a partir de .env.example y arrancar
npm start
```

Con Docker:
```bash
docker build -t salud-comunitaria .
docker run -p 5000:5000 --env-file .env salud-comunitaria
```
