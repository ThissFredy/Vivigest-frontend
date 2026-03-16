# ViviGest - Frontend

Bienvenido al repositorio frontend de **ViviGest**.

Este sistema tiene como objetivo optimizar la gestión de conjuntos residenciales, facilitando la administración de residentes, visitantes, pagos y otros procesos clave. ViviGest permite a los residentes realizar gestiones de manera autónoma, reduciendo la carga operativa del personal de seguridad y administración.

Entre sus principales funciones se encuentran:

- Control de acceso de visitantes y personal autorizado.
- Notificación y gestión de correspondencia.
- Administración de pagos de cuotas de administración residencial.

## 🛠 Tecnologías Principales

- **Framework:** [Next.js](https://nextjs.org/) (App Router)
- **Lenguaje:** [TypeScript](https://www.typescriptlang.org/)
- **Estilos:** [Tailwind CSS](https://tailwindcss.com/)
- **Gestor de Estado:** [Zustand](https://zustand-demo.pmnd.rs/) _(Planeado para futuras implementaciones)_
- **Gestor de Paquetes:** [pnpm](https://pnpm.io/)

## 🏗 Arquitectura y Estructura de Carpetas

El proyecto sigue una arquitectura modular y separada por capas para garantizar escalabilidad y mantenimiento. A continuación, se detalla el propósito de cada directorio principal dentro de `src/`:

```text
src/
├── api/          # Capa de acceso a datos. Contiene las funciones puras que usan `fetch` para conectarse con los endpoints del backend.
├── app/          # Enrutador principal de Next.js (App Router).
│   ├── (protected)/  # Grupo de rutas que requieren autenticación (ej. /dashboard). No altera la URL.
│   ├── (public)/     # Grupo de rutas accesibles para cualquier usuario (ej. /login, /register).
│   ├── layout.tsx    # Root layout de la aplicación.
│   └── page.tsx      # Landing page o punto de entrada principal.
├── components/   # Componentes de UI reutilizables (botones, modales, tarjetas). Construidos con Tailwind CSS. Abiertos a integración de librerías de UI en el futuro.
├── services/     # Capa de lógica de negocio. Actúa como intermediario entre `api/` y `components/`. Implementa el Operation Pattern.
├── store/        # Configuración del estado global de la aplicación (Zustand).
├── types/        # Definiciones de tipos e interfaces globales de TypeScript.
├── utilities/    # Funciones puras de ayuda (helpers), formateadores de fechas, validadores, etc.
└── middleware.ts # Interceptor de Next.js usado principalmente para la protección de rutas y redirecciones basadas en la sesión del usuario.
```

## ⚙️ Patrón de Diseño: Operation Pattern

Para estandarizar la comunicación entre la capa de lógica de negocio (`services/`) y la interfaz de usuario (`components/`), implementamos el **Operation Pattern**. Todas las respuestas de los servicios deben retornar la siguiente estructura, lo que facilita el manejo de errores y estados de éxito en el frontend:

```typescript
export interface OperationType<T> {
    status: boolean;
    message: string;
    data: T;
}
```

- **`status`**: `true` si la operación fue exitosa, `false` si hubo un error.
- **`message`**: Mensaje descriptivo del resultado (ideal para mostrar en notificaciones o _toasts_).
- **`data`**: El payload o información resultante de la operación.

## 🚀 Inicio Rápido (Desarrollo)

Este proyecto utiliza `pnpm` como gestor de paquetes. Asegúrate de tenerlo instalado.

1.  Instala las dependencias:

    ```bash
    pnpm install
    ```

2.  Inicia el servidor de desarrollo:

    ```bash
    pnpm dev
    ```

3.  Abre [http://localhost:3000](https://www.google.com/search?q=http://localhost:3000) en tu navegador para ver la aplicación.
