# CRUD Clientes (Node + Flask + MySQL)

Proyecto ejemplo que proporciona un CRUD de clientes con login.

Estructura:

- `frontend/` - Servidor Node.js + vistas EJS + archivos estáticos
- `api/` - API en Python (Flask) que conecta con MySQL

Requisitos:

- MySQL con la base de datos existente y la tabla `clientes` creada.
- Python 3.8+ (instalar dependencias en `api/requirements.txt`)
- Node.js (instalar dependencias con `npm install` en `frontend`)

Instalación y ejecución:

1. Configura las variables de entorno (opcional):

```
setx MYSQL_HOST "localhost"
setx MYSQL_USER "root"
setx MYSQL_PASSWORD "tu_password"
setx MYSQL_DB "nombre_base"
```

2. Backend (Flask):

```
cd api
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Esto ejecuta la API en `http://localhost:5000`.

3. Frontend (Node.js):

```
cd frontend
npm install
node app.js
```

Frontend disponible en `http://localhost:3000`.

Descripción de archivos clave:

- `api/models.py`: manejo de conexión a MySQL y utilidad para asegurar la tabla `usuarios`. Usa `pymysql` y variables de entorno para la configuración.
- `api/app.py`: endpoints JSON:
  - `POST /api/login` - valida usuario contra tabla `usuarios` y devuelve `ok:true` o error.
  - `GET /api/clientes` - lista todos los clientes.
  - `POST /api/clientes` - crea un cliente.
  - `PUT /api/clientes/<id>` - actualiza cliente.
  - `DELETE /api/clientes/<id>` - elimina cliente.

- `frontend/app.js`: servidor Express que maneja sesiones con `express-session`. Rutea páginas y actúa como proxy autenticado hacia la API Flask para las operaciones CRUD.
- `frontend/views/*.ejs`: vistas EJS (`login` y `clientes`).
- `frontend/public/crud.js`: lógica de frontend — carga clientes, envía requests, animaciones simples y validaciones (email, campos obligatorios).
- `frontend/public/estilos.css`: estilos básicos.

Seguridad y sesiones:

- Las sesiones se manejan en el servidor Node.js con `express-session`. Tras un login exitoso (proveyendo credenciales al endpoint `/api/login` del backend), Node guarda `req.session.user`. Las rutas `/clientes` y las APIs locales `/api/*` requieren sesión activa.
- Nota: para simplicidad de ejemplo las contraseñas en la tabla `usuarios` son texto plano y no están hasheadas. Para producción, usar `werkzeug.security` (Flask) o `bcrypt` y TLS.

Notas finales:

- Se crea automáticamente un usuario demo `admin` con contraseña `password` en la tabla `usuarios` si no existe.
- Asegúrate de que la tabla `clientes` exista y tenga los campos esperados: `id, dni_ruc, nombre, telefono, correo, direccion, estado`.

Si quieres, puedo:
- Añadir scripts SQL para crear `clientes` y `usuarios`.
- Habilitar hashing de contraseñas.
- Añadir pruebas o Dockerfiles para correr todo en contenedores.
