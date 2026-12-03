# Autenticación local: implementación candidata

## Implementado

- La interfaz presenta correo y contraseña para iniciar sesión; el alta exige completar el flujo del aviso, las decisiones aplicables y la aceptación de términos antes de enviar credenciales.
- El frontend reenvía únicamente cookies de sesión y aceptación legal necesarias; no almacena tokens en el navegador ni reenvía IP o agente de usuario al backend.
- El backend usa Better Auth con cookies HTTP-only, una contraseña mínima de 12 caracteres, límites de solicitudes y sesiones de 12 horas. El backend valida la aceptación firmada y el prerregistro antes de crear la identidad.
- La cuenta y la contraseña se almacenan en PostgreSQL. La aceptación se relaciona con la presentación del aviso y el titular. La IP temporal se minimiza al vincular el registro.
- Las identidades nuevas quedan pendientes. Una persona con permiso administrativo debe activar la cuenta; sin proveedor de correo no se confirma propiedad del correo ni se activa automáticamente.
- Se quitó Auth0 de dependencias y rutas activas. La migración v2.2 y la activación local son cambios candidatos separados; no modifican baselines ni historial SQL.

## Validaciones ejecutadas

- Backend: 44 pruebas pasaron; 20 se omitieron por requerir otras bases configuradas. Tres pruebas de autenticación consultaron PostgreSQL 18 temporal con rol técnico sin privilegios elevados.
- Frontend: 36 pruebas unitarias pasaron; se probó la interfaz del registro con respuestas simuladas. `typecheck`, `lint` y build de Next.js terminaron correctamente. En E2E, 10 casos informaron aprobación y tres quedaron omitidos; Playwright no cerró limpiamente, por lo que esa ejecución completa no se da por aprobada. La prueba enfocada que garantiza separación entre rutas reales y demo pasó.
- Migración: baselines, migración v2.1, vertical académico, migración v2.2 y propuesta de activación se aplicaron a una base PostgreSQL temporal vacía.
- npm audit: cero vulnerabilidades conocidas en las dependencias instaladas de backend y frontend.

## Pendiente antes de usar datos reales

- Publicar en la base autorizada un Aviso de Privacidad institucional aprobado; el aviso `0-lab` es sintético y el flujo local bloquea el alta sin aviso vigente.
- Configurar y revisar roles, pools y URL de una base real con credenciales gestionadas fuera del repositorio; la migración candidata no se ha aplicado a esa base.
- Definir la verificación de correo y el proceso operativo de activación. Hoy la cuenta puede registrarse, pero permanece pendiente y sin permisos académicos hasta activación autorizada.
- Probar un recorrido de alta, cierre de sesión, ingreso, activación y acceso académico completo sobre una copia autorizada con contenido aprobado.
- Revisar el cambio, el texto legal y la configuración de despliegue antes de producción. No hay aprobación legal, auditoría de seguridad externa, ni despliegue a Render o Vercel.

## Verificación posterior

Se comparó la rama frontend con la base anterior a Auth0: la landing, el caso interactivo, el catálogo y las vistas de aprendizaje, dilemas y administración permanecen. Se quitó el formulario simulado de las rutas reales de acceso; las páginas `/demo` siguen separadas. En el espacio actual, la ruta de registro devuelve 503 porque el backend y PostgreSQL no están activos.
