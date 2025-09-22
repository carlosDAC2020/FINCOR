
# README: Proyecto de Vigilancia Tecnológica (FINCOR)

Este documento describe la estructura de Vistas y Componentes para el frontend de la aplicación, desarrollado en Angular. La interfaz sigue un sistema de diseño basado en "Glassmorphism" para ofrecer una experiencia de usuario moderna y tecnológica.

## Vistas Principales (Rutas de la Aplicación)

Las vistas son las páginas principales que el usuario puede navegar. Cada una corresponde a una ruta en el `RouterModule` de Angular.

### 1. **AuthView** (`/auth`)
-   **Propósito:** Contenedor para las vistas de autenticación.
-   **Componentes Hijos:** `LoginComponent`, `RegisterComponent`.
-   **Flujo:** Permite a los usuarios iniciar sesión o crear una nueva cuenta.

### 2. **DashboardView** (`/dashboard`)
-   **Propósito:** Página principal después del login. Funciona como el centro de operaciones del usuario.
-   **Contenido:**
    -   Un resumen de métricas clave (ej. "Nuevas Oportunidades este mes").
    -   Una lista de los proyectos (`Project`) del usuario, representados por tarjetas (`ProjectCardComponent`).
    -   Un botón de acción principal (CTA) para "Crear Nuevo Proyecto".

### 3. **ProjectDetailView** (`/project/{id}`)
-   **Propósito:** Vista detallada de un único proyecto de investigación.
-   **Contenido:**
    -   Información del proyecto (título, descripción, palabras clave).
    -   Una lista o tabla (`DataTableComponent`) de todas las `Opportunities` encontradas para este proyecto.
    -   Una pestaña o sección para ver el historial de `Research` (investigaciones ejecutadas).
    -   Botones para editar/eliminar el proyecto o para iniciar una nueva investigación manual.

### 4. **SettingsView** (`/settings`)
-   **Propósito:** Permite al usuario gestionar su perfil y las preferencias de la aplicación.
-   **Contenido:**
    -   Formulario para cambiar datos del `User` (nombre, contraseña).
    -   Configuración de notificaciones (frecuencia de los reportes, alertas por email).

### 5. **GlobalSearchView** (`/search`)
-   **Propósito:** Una vista opcional que permitiría buscar y filtrar en toda la base de datos de `Opportunities` de la plataforma, no solo las de un proyecto específico.

## Componentes Reutilizables (Angular Components)

Estos son los bloques de construcción de la interfaz. Se diseñan para ser modulares y reutilizables a través de las diferentes vistas.

### `core/`
-   **`LayoutComponent`**: El esqueleto principal de la aplicación. Incluye el `SidebarNavComponent` y un `<router-outlet>` donde se renderizan las vistas principales.
-   **`SidebarNavComponent`**: La barra de navegación lateral. Contiene los enlaces al Dashboard, Búsqueda Global y Configuración, así como el logo y el botón de logout.

### `ui/` (Componentes de UI Genéricos)
-   **`GlassCardComponent`**: Un componente base para mostrar contenido con el efecto de vidrio. Recibe el contenido a través de `<ng-content>`.
-   **`ButtonComponent`**: Un botón personalizable con los estilos de la aplicación. Acepta `@Input()`s para el estilo (primario, secundario), el texto y el ícono.
-   **`InputComponent`**: Un campo de formulario estilizado.
-   **`ModalComponent`**: Un componente de ventana modal para mostrar formularios (como "Crear/Editar Proyecto") o mensajes de confirmación sin cambiar de página.
-   **`SpinnerComponent`**: Un indicador de carga para mostrar mientras se realizan peticiones a la API o se ejecutan tareas en segundo plano.
-   **`ToastComponent`**: Un sistema de notificaciones "toast" para alertas (ej. "Investigación iniciada correctamente").

### `features/` (Componentes Específicos de la App)
-   **`ProjectCardComponent`**:
    -   **Uso:** En `DashboardView`.
    -   **Propósito:** Muestra un resumen de un `Project`.
    -   **`@Input()`:** Recibe un objeto de tipo `Project`.
    -   **Contenido:** Muestra el título del proyecto, un resumen de la descripción y alguna métrica (ej. "15 oportunidades encontradas"). Al hacer clic, navega a `ProjectDetailView`.

-   **`OpportunityListComponent` / `DataTableComponent`**:
    -   **Uso:** En `ProjectDetailView`.
    -   **Propósito:** Muestra una lista o tabla con las `Opportunities` encontradas.
    -   **`@Input()`:** Recibe un array de objetos `Opportunity`.
    -   **Funcionalidad:** Permite ordenar y filtrar las oportunidades por fecha, tipo de financiamiento, etc.

-   **`ProjectFormComponent`**:
    -   **Uso:** Dentro de un `ModalComponent` para crear o editar un proyecto.
    -   **Propósito:** Contiene el formulario con los campos para el `Project` (título, descripción, palabras clave).
    -   **`@Output()`:** Emite un evento `(formSubmit)` con los datos del proyecto.

-   **`ReportItemComponent`**:
    -   **Uso:** En `ProjectDetailView`.
    -   **Propósito:** Muestra una entrada en el historial de `Research`, indicando la fecha de la investigación y un enlace para descargar el `Report` generado.