# Diagrama de Pantallas y Navegación (App)

Este documento describe todas las pantallas visibles para el usuario final dentro de la aplicación web **App** (excluyendo el módulo interno de Simulador), detallando sus funcionalidades principales y las conexiones de navegación entre ellas.

> **Control de acceso:** Todas las pantallas autenticadas (`Monitor`, `Historial`, `Alertas`, `Reportes`, `Configuración` y `Acerca de`) comparten el menú lateral/superior de navegación (`Sidebar` / `Navbar`) y redirigen automáticamente a `PantallaLogin` si el usuario no tiene una sesión iniciada.

```mermaid
classDiagram
    direction LR

    class PantallaLogin {
        <<Pantalla /login/>>
        - Solicitar usuario y contraseña
        - Alternar entre Iniciar Sesión y Registrar Operador
        - Mostrar u ocultar contraseña
        - Mostrar mensajes de error de autenticación
        - Acceso inicial de referencia para operador
    }

    class MenuLateral {
        <<Navegación Compartida: Sidebar / Navbar>>
        - Presente en todas las pantallas autenticadas
        - Enlace a Monitor
        - Enlace a Historial
        - Enlace a Alertas
        - Enlace a Reportes
        - Enlace a Configuración
        - Enlace a Acerca de
        - Mostrar usuario en sesión
        - Cerrar sesión hacia PantallaLogin
    }

    class Monitor {
        <<Pantalla Principal />>
        - Cambiar estado de automatización: Automático o Manual
        - Visualizar fecha, hora y estado de conexión
        - Visualizar banner superior de alertas del sistema
        - Visualizar estado de sensores: Radiación, Temperatura, Viento actual y pronosticado
        - Ver indicadores de Clima, Cultivo, Modo y Último evento
        - Ver gráficos históricos de Radiación, Temperatura y Viento por Hoy, 24 h o 7 días
        - Activar y desactivar mecanismos en modo Manual: Turbinas, Media sombra y Cortinas laterales
        - Ver estado y temporizadores de persistencia en modo Automático
        - Filtrar notificaciones por Todas, Alertas, Sugerencias o Eventos, ver detalle y marcar leídas
    }

    class Historial {
        <<Pantalla /historial/>>
        - Seleccionar fecha de referencia
        - Elegir resolución: Diario 7 días, Por hora 24 h o Cada 10 minutos
        - Ver pronóstico extendido con temperaturas máx/mín, lluvia y predicción de viento
        - Ver gráficos detallados de Temperatura, Radiación solar y Velocidad del viento con umbrales
        - Explorar gráfico arrastrable de activaciones diarias de Media sombra y Cortinas
    }

    class Alertas {
        <<Pantalla /alertas/>>
        - Buscar notificaciones por texto, variable o descripción
        - Filtrar por rango de fecha y hora Desde y Hasta
        - Filtrar por categoría: Todas, Alertas, Recomendaciones y Activaciones
        - Restablecer filtros de búsqueda
        - Ver severidad: Crítico, Advertencia o Informativo y desplegar descripción completa
    }

    class Reportes {
        <<Pantalla /reportes/>>
        - Seleccionar rango de fechas Desde y Hasta
        - Elegir tipo de informe: Histórico Diario Consolidado o Detalle Cronológico de Eventos
        - Generar nuevo reporte CSV
        - Listar reportes generados con período, fecha y cantidad de filas
        - Descargar archivo CSV
        - Eliminar reporte con confirmación en línea: Confirmar o Cancelar
    }

    class Configuracion {
        <<Pantalla /configuracion/>>
        - Seleccionar cultivo activo
        - Agregar nuevo cultivo al sistema
        - Configurar umbrales de Temperatura mínima y máxima
        - Configurar umbrales de Radiación solar mínima y máxima
        - Configurar velocidad máxima de Viento
        - Configurar tiempo de persistencia y modo predeterminado
        - Guardar cambios en base de datos
    }

    class AcercaDe {
        <<Pantalla /acerca-de/>>
        - Visualizar descripción institucional y módulos del sistema
        - Consultar invernadero activo y cultivo actual
        - Consultar modo de operación y hora del sistema
    }

    PantallaLogin --> Monitor : Autenticación o registro exitoso
    Monitor <--> MenuLateral : Navegación compartida
    MenuLateral <--> Historial : Ir a Historial / Volver
    MenuLateral <--> Alertas : Ir a Alertas / Volver
    MenuLateral <--> Reportes : Ir a Reportes / Volver
    MenuLateral <--> Configuracion : Ir a Configuración / Volver
    MenuLateral <--> AcercaDe : Ir a Acerca de / Volver
    MenuLateral --> PantallaLogin : Cerrar sesión
```
