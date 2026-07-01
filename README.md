# Heroes App — Backend 🦸

API REST para una aplicación de superhéroes construida con NestJS y TypeScript.
Proyecto enfocado en arquitectura modular, DTOs, validaciones e inyección de dependencias.

## Tecnologías

- **NestJS** + **TypeScript**
- **Node.js** + **npm**
- **class-validator** + **class-transformer**
- **ESLint** + **Prettier**

## Características

- CRUD completo de héroes
- Arquitectura modular con NestJS
- Validación de datos con DTOs y class-validator
- Inyección de dependencias
- Configuración de proyecto con ESLint y Prettier
- Tipado estricto con TypeScript

## Endpoints principales

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/heroes` | Listar todos los héroes |
| GET | `/heroes/:id` | Obtener un héroe por id |
| POST | `/heroes` | Crear un héroe |
| PATCH | `/heroes/:id` | Actualizar un héroe |
| DELETE | `/heroes/:id` | Eliminar un héroe |

## Instalación y uso

### Requisitos
- Node.js 18+

### Pasos

1. Clonar el repositorio
```bash
git clone https://github.com/SamiVijarra/05-heroes-app-backend.git
cd 05-heroes-app-backend
```

2. Instalar dependencias
```bash
npm install
```

3. Iniciar en desarrollo
```bash
npm run start:dev
```

## Estructura del proyecto
src/
├── heroes/      # Módulo de héroes (controller, service, DTOs)
└── main.ts      # Punto de entrada con ValidationPipe global

## Proyecto relacionado

Este backend está conectado al frontend:
[Heroes App — Frontend](https://github.com/SamiVijarra/05-Heroes-App)

## Autor

**Samanta Vijarra** — [github.com/SamiVijarra](https://github.com/SamiVijarra)
