# Grupo 11 — Iteración 4: Zonas de Riesgo

Esta carpeta contiene la implementación de Gestión de Zonas de Riesgo y el entorno de la aplicación integrado que requiere para ejecutarse: interfaz React, autenticación compartida, API Flask, PostgreSQL y migración.

## Incluye

- Pantalla y estilos del módulo en `frontend/src/pages/zonas/`.
- Cliente del módulo en `frontend/src/services/zonasService.js`.
- Backend Flask y la migración `backend/migrations/005_zonas_riesgo.sql`.
- Componentes compartidos de sesión, navegación y API que utiliza la pantalla.
- Documentación de alcance y revisión de casos de uso en `docs/iteraciones/`.

La aplicación original integra varias iteraciones y algunas piezas compartidas conectan zonas con el inicio de sesión y la navegación. Por eso se conserva el código fuente compartido necesario; no se copiaron `node_modules`, entornos virtuales ni archivos `.env` con credenciales.

## Puesta en marcha

1. Configura `backend/.env` con una base PostgreSQL y una `SECRET_KEY` propia. Usa `backend/.env.example` como plantilla.
2. Ejecuta `backend/migrations/005_zonas_riesgo.sql` sobre la base del sistema. La migración presupone las tablas base de personas/usuarios que usa la autenticación.
3. En una terminal, instala dependencias y levanta el backend:

   ```powershell
   cd backend
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   python run.py
   ```

4. En otra terminal, levanta el frontend:

   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

5. Abre `http://127.0.0.1:5173` e inicia sesión con una cuenta de la base configurada.

La base de datos no se incluye: debes proporcionar una instancia PostgreSQL con el esquema base del sistema y aplicar la migración de zonas.
