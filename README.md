# Horarios-Front

**Descripción:**
- Proyecto frontend en Vite (Vue) para la aplicación "Horarios".
- Interfaz para gestión y programación de exámenes.

**Roles Autorizados:**

    Servicios Escolares - Acceso completo a todos los exámenes de todas las carreras
    Jefe de Carrera - Acceso limitado a exámenes y materias de su carrera asignada

**Usuarios de Demostración:**

Rol 	Email 	Contraseña
Servicios Escolares 	servicios@unsis.edu 	pass123
Jefe (Informática) 	jefe.informatica@unsis.edu 	pass123
Jefe (Medicina) 	jefe.medicina@unsis.edu 	pass123
**Estructura del proyecto:**

```
.
├── .editorconfig
├── .gitignore
├── .vscode/
├── index.html
├── package.json
├── package-lock.json
├── public/
├── README.md
├── src/
│   ├── App.vue
│   ├── main.js
│   ├── components/
│   │   └── Modal.vue
│   ├── config/
│   │   └── database.ts
│   ├── database/
│   │   └── schema.sql
│   ├── router/
│   │   └── index.js
│   ├── services/
│   │   ├── apiService.ts
│   │   ├── dataService.ts
│   │   └── examService.ts
│   ├── views/
│   │   ├── DashboardAdmin.vue
│   │   ├── Dashboard/
│   │   │   ├── Dashboard.vue
│   │   │   └── Dashboard.css
│   │   ├── ExamProgress/
│   │   │   ├── ExamProgress.vue
│   │   │   └── ExamProgress.css
│   │   ├── Login/
│   │   │   ├── Login.vue
│   │   │   └── Login.css
│   │   ├── NewExam/
│   │   │   ├── NewExam.vue
│   │   │   └── NewExam.css
│   │   ├── ScheduleExams/
│   │   │   ├── ScheduleExams.vue
│   │   │   └── SheduleExams.css
│   │   └── Signup/
│   │       ├── Signup.vue
│   │       └── Signup.css
│   └── __tests__/
│       └── App.spec.ts
├── tsconfig.json
├── vite.config.ts
└── vitest.config.ts
```

**Instalación (desarrollo):**
- Instalar dependencias:

```powershell
npm install
```

**Comandos útiles:**
- Iniciar servidor de desarrollo:

```powershell
npm run dev
```

- Ejecutar tests (Vitest):

```powershell
npm run test
```

- Construir para producción:

```powershell
npm run build
```

**Notas de desarrollo:**
- El proyecto usa Vite con Vue. Revisa `vite.config.ts` y `package.json` para scripts y configuraciones.
- Archivos principales de entrada: `index.html` y `src/main.js`.
- Rutas de la aplicación están en `src/router/index.js`.
- Servicios para llamadas a API en `src/services/`.

**Contribuciones:**
- Crear ramas por feature/bugfix y enviar PR a `main`.
