# EduLIM - Plataforma integral de gestión educativa para el Instituto ELIM.

# Tecnología del FrFramework: Angular 17

Paradigma: Standalone components (sin NgModules)

Diseño visual: PrimeNG y PrimeFlex

Arquitectura: Modular por funcionalidad + Core/Sharedontend

## Arquitectura del Frontend

Modular Standalone con Lazy Loading

Cada funcionalidad principal es un módulo independiente y autocontenible
Uso de provideRouter() para rutas, sin AppModule

```text
src/
├── app/
│   ├── core/                  
│   ├── shared/                
│   ├── auth/                  
│   ├── dashboard/             
│   ├── admin/                 
│   ├── students/              
│   ├── professors/            
│   ├── app.routes.ts         
│   └── app.config.ts         
```

# Diagramas

## Diagrama arquitectura General:

![Diagrama arquitectura general](https://github.com/DASE-DEV/demo-repository/blob/main/assets/DiagramaArquitecturaGeneral.png)

## Diagrama de flujo de navegación:

![Diagrama Navegacion](https://github.com/DASE-DEV/demo-repository/blob/main/assets/DiagramaNavegacion.png)

## Requisitos Funcionales

- RF01: Inicio de sesión con correo/contraseña o Google/Microsoft.
- RF02: Redirección automática según el rol (alumno, profesor, admin, soporte).
- RF03: Visualización del contenido según rol: planes, cursos, asignaturas, actividades.
- RF04: Subida de contenido por parte de los profesores.
- RF05: Soporte a múltiples dispositivos (responsive).
- RF06: Integración con APIs REST (autenticación + sistema académico).

## Requisitos no funcionales

- RNF01: Carga inicial < 3 segundos en conexión media.
- RNF02: Lazy loading para admin/students/professors.
- RNF03: Aplicación responsive.
- RNF04: Separación clara entre lógica, presentación y estado.
- RNF05: Uso de guards para protección de rutas según rol.

**EPICS.**

**Epic #1:** Autenticación y Autorización

Descripción:

Permitir el acceso seguro a la plataforma a través de autenticación con proveedores como Firebase y control de permisos por rol.

![Epic 1](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-1.png)

**Epic #2:** Gestión de Usuarios

Descripción:

Permitir a los superadministradores crear, importar, editar y asignar roles a usuarios del sistema (profesores, alumnos, soporte).

![Epic 2](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-2.png)

**Epic #3:** Gestión Académica

Descripción:

Permitir a los superadministradores crear y configurar programas, cursos y asignaturas, así como asignar profesores a ellas.

![Epic 3](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-3.png)

**Epic #4:** Gestión de Contenido por Profesor

Descripción:

Permitir a los profesores añadir y editar contenido dentro de las asignaturas que tienen asignadas, incluyendo actividades por periodo.

![Epic 4](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-4.png)

**Epic #5:** Visualización de Contenido por Alumnos

Descripción:

Permitir a los alumnos acceder al contenido educativo disponible en sus asignaturas y visualizar periodos, actividades y recursos.

![Epic 5](https://github.com/DASE-DEV/demo-repository/blob/main/assets/Epica-5.png)