picadito_app/
│
├── backend/                     # Lógica del servidor (API, WebSocket, BD, etc.)
│   ├── src/                     # Código fuente principal
│   │   ├── main/                # Código de aplicación
│   │   │   ├── java/            # Código Java (controladores, servicios, repositorios, modelos)
│   │   │   └── resources/       # Configuración, application.yml, plantillas, etc.
│   │   └── test/                # Tests unitarios y de integración
│   ├── build.gradle / pom.xml   # Configuración del proyecto (Gradle o Maven)
│   ├── Dockerfile               # Imagen de backend
│   └── README.md                # Documentación específica del backend
│
├── frontend/                    # Interfaz de usuario (React, Angular, Vue, etc.)
│   ├── public/                  # Archivos estáticos
│   ├── src/                     # Código fuente (componentes, hooks, pages, utils)
│   │   ├── assets/              # Imágenes, íconos, estilos
│   │   ├── components/          # Componentes reutilizables
│   │   ├── pages/               # Vistas/páginas principales
│   │   ├── services/            # Conexión con API/backend
│   │   └── hooks/               # Hooks personalizados
│   ├── package.json             # Dependencias del frontend
│   ├── vite.config.js / next.config.js  # Configuración según framework
│   ├── Dockerfile               # Imagen del frontend
│   └── README.md                # Documentación específica del frontend
│
├── docs/                        # Documentación técnica y funcional
│   ├── architecture.md          # Explicación de la arquitectura
│   ├── api_spec.md              # Especificación de endpoints API
│   ├── db_schema.md             # Esquema de base de datos
│   └── roadmap.md               # Roadmap del proyecto
│
├── scripts/                     # Scripts útiles (deploy, setup, etc.)
│   ├── setup.sh                 # Script inicial de instalación
│   └── deploy.sh                # Automatización de despliegue
│
├── .github/                     # Configuración de GitHub (CI/CD, templates)
│   ├── workflows/               # GitHub Actions (CI/CD pipelines)
│   └── ISSUE_TEMPLATE.md        # Template de issues
│
├── .gitignore                   # Ignorar archivos innecesarios
├── docker-compose.yml           # Orquestación frontend + backend + DB
├── LICENSE                      # Licencia del proyecto
└── README.md                    # Documentación principal (visión general)