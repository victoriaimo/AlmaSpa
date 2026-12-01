# AlmaSpa

## Segundo Parcial – Programación Web II

Sistema web desarrollado con Django para la gestión de solicitudes de tratamientos de un centro de bienestar y relajación.

## Funcionalidades

- Sitio web de presentación de AlmaSpa.
- Formulario de solicitud de turnos.
- Persistencia de datos mediante PostgreSQL y Django ORM.
- Clasificación automática de consultas.
- Panel administrativo con operaciones CRUD.
- Resumen de solicitudes por categoría.
- Registro de usuarios autorizados.
- Validación de cuentas mediante correo electrónico.
- Inicio y cierre de sesión.
- API propia de consultas mediante Django REST Framework.
- Integración con la API externa Open Beauty Facts.
- Envío de correos electrónicos mediante SMTP.

## Tecnologías utilizadas

- Python
- Django
- PostgreSQL
- Django REST Framework
- HTML, CSS y JavaScript
- Git y GitHub
- Render

## Repositorio GitHub

https://github.com/victoriaimo/AlmaSpa

## Sitio publicado

https://almaspa.onrender.com

## API externa

https://world.openbeautyfacts.org/

## Endpoints

- /api/consultas/
- /api/productos/

## Observaciones

El envío de correos electrónicos se probó en el entorno local. Se verificó la recepción del correo de validación de cuenta y la aceptación SMTP del correo de solicitud, aunque no se confirmó la recepción de este último.

El envío SMTP en Render queda sujeto a las restricciones de la plataforma.

## Observaciones – Recuperatorio

Se incorporó una migración para cargar automáticamente el correo del cliente en la tabla de usuarios autorizados.

Luego de descargar o actualizar el proyecto, es necesario ejecutar el siguiente comando para aplicar las migraciones correspondientes:

```bash
python manage.py migrate
```

Se modificó el acceso a la API propia (`/api/consultas/`) para permitir la consulta de los registros en formato JSON sin necesidad de iniciar sesión.

Se corrigió el manejo de errores en el envío de correos electrónicos en producción, permitiendo que las solicitudes se almacenen correctamente en PostgreSQL aunque no se pueda enviar el correo de confirmación.

Se realizaron nuevamente las pruebas de registro, validación de cuentas, inicio y cierre de sesión, operaciones CRUD, resumen estadístico, clasificación automática de consultas y consumo de APIs.

El envío de correos electrónicos funciona correctamente en el entorno local. Debido a las limitaciones del plan gratuito de Render para las conexiones SMTP, no es posible completar el registro de nuevas cuentas en producción.

Por este motivo, se habilitó una cuenta de prueba para verificar el funcionamiento del panel administrativo en Render.

### Datos de acceso en producción

- URL: https://almaspa.onrender.com/login/
- Usuario: cliente@almaspa.example
- Contraseña: Recuperatorio

El acceso mediante esta cuenta permite verificar el funcionamiento del panel administrativo y las operaciones CRUD en producción.