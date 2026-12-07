# Capital Humano

Sistema web de gestión de capital humano: colaboradores, cargos firmados digitalmente, vacaciones, reportes, estadísticas y una API REST para la Contraloría General.

**Universidad Tecnológica de Panamá** · Facultad de Ingeniería en Sistemas Computacionales
**Asignatura:** Desarrollo de Software Web (código 1269) · **Grupo:** 1S3122 · **Período:** II Semestre 2026

---

## Integrantes

| N.º | Nombre | Cédula |
|---|---|---|
| 1 | Gabriel Chifundo | 3-760-1894 |
| 2 | Jorge Sánchez | 8-1034-569 |
| 3 | Ricardo Caballero | 8-997-369 |
| 4 | Erick Elizondro | 8-1046-1786 |

## Enlaces

| Recurso | URL |
|---|---|
| **Video explicativo del proyecto** | https://__URL_DEL_VIDEO__ *(completar)* |
| **Backup de la base de datos** | https://__URL_DEL_BACKUP__/capital_humano.sql *(completar)* |
| **Repositorio** | https://github.com/__USUARIO__/capital_humano *(completar)* |
| **Documentación del sistema (Word)** | [`docs/Documentacion_Capital_Humano.docx`](docs/Documentacion_Capital_Humano.docx) |
| **Documentación con diagramas UML (Markdown)** | [`docs/DOCUMENTACION.md`](docs/DOCUMENTACION.md) |

---

## Tecnologías

- **PHP 8.1 o superior** (probado con 8.3.28), arquitectura **MVC** y programación orientada a objetos.
- **MySQL 8.4 / MariaDB** con **PDO** y consultas preparadas.
- **OpenSSL**: llaves RSA-2048, firma digital SHA-256 y contraseñas con hash seguro.
- HTML5 y CSS3 responsivo, sin librerías externas (el Excel y el PDF se generan con código propio).
- Probado en **WampServer 3.4.0** (Apache 2.4.65). También funciona en XAMPP.

## Funcionalidades

| Módulo | Qué hace |
|---|---|
| **Login** | Mensaje genérico ante error, bloqueo de 5 minutos tras 5 intentos fallidos, sesión segura |
| **Usuarios** | Alta y consulta; no se eliminan, se activan o desactivan; cada usuario recibe un par de llaves RSA |
| **Roles** | Un usuario puede tener varios roles; cada rol define a qué módulos tiene acceso |
| **Colaboradores** | Datos personales, foto redimensionada a 400×400 con miniatura, y estatus (Activo, Vacaciones, Licencia, Incapacitado) |
| **Cargos** | Historial por colaborador con un solo cargo activo; cada cargo se firma con OpenSSL y se verifica su integridad |
| **Vacaciones** | 1 día por cada 11 trabajados, permisos de mínimo 7 días, vacaciones proporcionales y resuelto en PDF |
| **Reportes** | Buscador por nombre, apellido, sexo, provincia, edad y salario; paginación y exportación a Excel |
| **Estadísticas** | Por sexo, por rango de edad (incluido un rango personalizado) y por provincia |
| **Auditoría** | Bitácora de las acciones del sistema |
| **API REST** | Totales de colaboradores por sexo, solo para la Contraloría General |
| **Página pública** | Bondades, valor estratégico, tecnología y beneficios |

---

## Capturas de pantalla

### Acceso y control de errores

**Página pública** (sin iniciar sesión)
![Página pública](docs/capturas/01_publica.png)

**Inicio de sesión**
![Login](docs/capturas/02_login.png)

**Mensaje genérico ante credenciales incorrectas**
![Login con error](docs/capturas/03_login_error.png)

**Página de error controlada** (el sistema no expone detalles técnicos)
![Error controlado](docs/capturas/04_error_controlado.png)

### Usuarios, roles y permisos

**HOME del administrador con menú horizontal**
![HOME](docs/capturas/05_home_admin.png)

**Usuarios** (se desactivan, no se eliminan)
![Usuarios](docs/capturas/06_usuarios.png)

**Nuevo usuario con asignación de varios roles**
![Nuevo usuario](docs/capturas/07_usuario_nuevo.png)

**Roles y su alcance por módulos**
![Roles](docs/capturas/08_roles.png)

**Menú de un usuario con rol Consulta** (solo Reportes y Estadísticas)
![Menú Consulta](docs/capturas/09_menu_rol_consulta.png)

**Menú de un usuario con rol RRHH**
![Menú RRHH](docs/capturas/10_menu_rol_rrhh.png)

### Colaboradores y cargos

**Colaboradores con selector de estatus**
![Colaboradores](docs/capturas/11_colaboradores.png)

**Formulario de colaborador con foto de perfil**
![Formulario de colaborador](docs/capturas/12_colaborador_form.png)

**Cargos: selección del colaborador**
![Cargos](docs/capturas/13_cargos_seleccion.png)

**Cargo firmado digitalmente: ✔ Íntegro**
![Cargo íntegro](docs/capturas/14_cargo_integro.png)

**Alteración manual del sueldo en phpMyAdmin** (`datos_firmados` conserva el valor firmado)
![Alteración en la base de datos](docs/capturas/15_cargo_alteracion_bd.png)

**El sistema detecta la alteración: ✖ ALTERADO**
![Cargo alterado](docs/capturas/16_cargo_alterado.png)

### Vacaciones

**Vacaciones completas y proporcionales**
![Vacaciones](docs/capturas/17_vacaciones.png)

**Un permiso de menos de 7 días es rechazado**
![Permiso inválido](docs/capturas/18_permiso_error.png)

**Resuelto de vacaciones en PDF**
![Resuelto PDF](docs/capturas/19_resuelto_pdf.png)

### Reportes y estadísticas

**Reporte de colaboradores y sueldos con buscador**
![Reporte](docs/capturas/20_reporte.png)

**Informe exportado a Excel**
![Excel](docs/capturas/21_excel.png)

**Estadísticas por sexo, edad y provincia**
![Estadísticas](docs/capturas/22_estadisticas.png)

### API, auditoría y base de datos

**API REST: respuesta 200 con la clave de la Contraloría**
![API correcta](docs/capturas/23_api_ok.png)

**API REST: respuesta 403 con una clave incorrecta**
![API denegada](docs/capturas/24_api_denegada.png)

**Auditoría del sistema**
![Auditoría](docs/capturas/25_auditoria.png)

**Base de datos `capital_humano` en phpMyAdmin**
![Base de datos](docs/capturas/26_bd_tablas.png)

---

## Instalación

### 1. Entorno
- Instale **WampServer** (o XAMPP) e inicie Apache y MySQL. En WAMP el ícono debe estar en verde.
- Active las extensiones PHP `gd`, `zip`, `openssl`, `mbstring`, `fileinfo` y `pdo_mysql` (WAMP: menú *PHP → PHP extensions*).
- Se requiere **PHP 8.1 o superior** (WAMP: *PHP → Version*).

### 2. Copiar el proyecto
Copie la carpeta `capital_humano` en `C:\wamp64\www\` (XAMPP: `C:\xampp\htdocs\`).

### 3. Crear la base de datos
En phpMyAdmin (`http://localhost/phpmyadmin`) abra la pestaña **Importar** y cargue `sql/schema.sql`.
Se recomienda importar el archivo en lugar de pegar el texto, para evitar que se corte.

### 4. Configurar
Edite `config/config.php`:

```php
define('DB_USER', 'root');
define('DB_PASS', '');
define('BASE_URL', '/capital_humano');
// WAMP: ruta del openssl.cnf de su Apache (ajuste la versión)
define('OPENSSL_CNF', 'C:/wamp64/bin/apache/apache2.4.65/conf/openssl.cnf');
```

### 5. Crear el administrador
Abra **http://localhost/capital_humano/setup.php** una sola vez. Crea el usuario administrador con su hash y sus llaves RSA. **Después elimine `setup.php`.**

### 6. Datos de ejemplo (opcional)
Importe `sql/datos_demo.sql`: 8 colaboradores con distintas antigüedades, edades y provincias.

### 7. Entrar
`http://localhost/capital_humano/` → **Iniciar sesión**.

| Usuario | Contraseña |
|---|---|
| `admin` | `Admin2026*` |

> Cambie la contraseña del administrador y la clave de la API antes de usar el sistema fuera de pruebas.

---

## API REST para la Contraloría General

`GET /capital_humano/api/v1/colaboradores_por_sexo.php` con la cabecera `X-API-KEY`.

```
curl.exe -i -H "X-API-KEY: CGR-DEMO-KEY-2026-CAMBIAR" http://localhost/capital_humano/api/v1/colaboradores_por_sexo.php
```

```json
{
    "fuente": "Capital Humano - Universidad Tecnológica de Panamá",
    "solicitante": "Contraloría General de la República",
    "generado": "2026-12-06T16:22:22-05:00",
    "total": 8,
    "colaboradores_por_sexo": { "masculino": 4, "femenino": 4 }
}
```

| Respuesta | Cuándo |
|---|---|
| `200` | Clave válida |
| `401` | Falta la cabecera `X-API-KEY` |
| `403` | Clave inválida (queda registrada en la auditoría) |
| `405` | Método distinto de GET |

Solo devuelve cifras agregadas, nunca datos personales. La clave se guarda como hash SHA-256 en la tabla `api_clientes`.

---

## Estructura del proyecto

```
capital_humano/
├─ index.php                 Front Controller: toda petición entra por aquí
├─ setup.php                 Instalador de una sola vez (eliminar después)
├─ config/config.php         Conexión a la BD y rutas
├─ core/                     Núcleo: bootstrap, Conexion, Sanitizador, Auth, Controlador, Paginador, ManejadorErrores
├─ contratos/                ServicioCriptograficoInterface
├─ servicios/                HashPasswordService, FirmaDigitalService, ImagenService, ExcelWriter, PdfSimple
├─ models/                   Modelos: acceso a datos
├─ controllers/              Controladores de cada módulo
├─ views/                    Vistas HTML + PHP
├─ css/estilos.css           Estilos y menú horizontal
├─ api/v1/                   API REST
├─ sql/                      schema.sql y datos_demo.sql
├─ uploads/fotos/            Fotos subidas
└─ docs/                     Documentación y capturas
```

## Cómo funciona

**Flujo de una petición (MVC).** `index.php?m=MODULO&a=ACCION` ejecuta `MóduloController::accionAccion()`. Solo se permiten módulos de una lista blanca y métodos que empiezan por `accion`. El constructor del controlador base exige sesión y permiso sobre el módulo. El controlador usa un modelo y dibuja una vista con el menú horizontal.

**Conexión mediante clase.** `Conexion::obtener()` entrega siempre la misma conexión PDO (Singleton) con consultas preparadas reales. Ningún otro archivo crea conexiones.

**Sanitizar y validar.** `Sanitizador` limpia y valida todo dato de entrada antes de llegar a un modelo; `e()` escapa la salida en las vistas.

**Control de errores.** `ManejadorErrores` registra el detalle técnico en el log y muestra al usuario un mensaje seguro. `AppException` representa los errores esperados, cuyo mensaje sí se muestra.

**Programación por interfaces.** `ServicioCriptograficoInterface` define `transformar()` y `verificar()`. La implementan `HashPasswordService` (contraseñas con bcrypt) y `FirmaDigitalService` (firma RSA con SHA-256). Cambiar de algoritmo solo requiere crear otra clase.

**Llaves RSA y no repudio.** Al crear un usuario se genera un par RSA-2048. La llave pública se guarda en claro y la **privada se guarda cifrada con la contraseña del usuario**; sin ella nadie puede firmar en su nombre.

**Cargos firmados.** Al registrar un cargo se valida, se pide de nuevo la contraseña, se firma la cadena `colaborador|departamento|ocupación|tipo|sueldo|fecha` con la llave privada, y en una transacción se desactivan los cargos anteriores y se inserta el nuevo como activo. Al mostrar los cargos se recalcula la cadena desde la base de datos y se verifica la firma: **✔ Íntegro** o **✖ ALTERADO**.

**Vacaciones.** Derecho = días trabajados ÷ 11 (parte entera), contados desde el primer cargo. Un permiso exige mínimo 7 días, no superar los días disponibles y 11 meses de antigüedad; antes de eso se muestran vacaciones proporcionales. El resuelto se genera en PDF con `PdfSimple`.

**Reportes y Excel.** `Reporte` arma el `WHERE` solo con los filtros presentes y los pasa como parámetros. `ExcelWriter` genera un `.xlsx` real con `ZipArchive`, sin Composer.

## Seguridad (OWASP, DRY y SOLID)

| Principio | Dónde se aplica |
|---|---|
| Inyección SQL | Consultas preparadas con PDO; las columnas dinámicas salen de una lista blanca |
| XSS | Escape de salida con `e()` y cabecera Content-Security-Policy |
| CSRF | Token en cada formulario y verificación con `soloPost()` |
| Autenticación | bcrypt, bloqueo por intentos fallidos, regeneración del ID de sesión, cookie `httponly` y `samesite` |
| Control de acceso | Permiso por módulo en el constructor del controlador |
| Subida de archivos | Validación del tipo real, límite de 2 MB, re-codificación con GD, nombre aleatorio y carpeta sin ejecución de código |
| Errores | `display_errors` desactivado y mensajes genéricos |
| DRY | Controlador base, `Sanitizador`, `Paginador`, parcial de paginación y una sola clase de conexión |
| SOLID | Una responsabilidad por clase; interfaz criptográfica (abierto/cerrado e inversión de dependencias) |

## Guion de pruebas

| N.º | Prueba | Resultado esperado |
|---|---|---|
| 1 | Página pública sin sesión | Bondades, tecnología y beneficios |
| 2 | Cinco contraseñas incorrectas | Mensaje genérico; al quinto intento, bloqueo de 5 minutos |
| 3 | Login correcto | HOME con los módulos del rol |
| 4 | Crear un usuario con rol Consulta e ingresar con él | Solo ve Reportes y Estadísticas |
| 5 | Desactivar un usuario e intentar entrar | Aviso de usuario desactivado |
| 6 | Crear un colaborador con una foto no cuadrada | Foto de 400×400 y miniatura en las listas |
| 7 | Registrar un cargo con la contraseña | Aparece ✔ Íntegro y el cargo anterior pasa a Histórico |
| 8 | Cambiar el sueldo del cargo en phpMyAdmin | Aparece ✖ ALTERADO |
| 9 | Pedir un permiso de 3 días | Rechazado: mínimo 7 días |
| 10 | Generar el resuelto de vacaciones | Se descarga el PDF |
| 11 | Reportes con salario ≥ 900 y exportar a Excel | El .xlsx contiene solo los filtrados |
| 12 | Estadísticas con rango 25–30 | Cuenta correcta de colaboradores |
| 13 | API con la clave correcta y con una incorrecta | 200 con JSON y 403 |
| 14 | Auditoría | Todas las acciones anteriores registradas |

## Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| `No se pudo generar el par RSA` | Configure `OPENSSL_CNF` en `config/config.php` y verifique `extension=openssl` |
| `No se pudo conectar a la base de datos` | MySQL apagado o datos de `config.php` incorrectos |
| Página en blanco o error genérico | Ponga `APP_DEBUG` en `true` temporalmente y revise `wamp64\logs\php_error.log` |
| Las fotos no suben | Falta la extensión `gd` o `fileinfo`, o `upload_max_filesize` es menor de 2M |
| El Excel no se descarga | Falta la extensión `zip` |
| "Página no encontrada" en un enlace | `BASE_URL` no coincide con el nombre de la carpeta |
| Error de funciones `mb_` | Active `extension=mbstring` |

---

*Proyecto académico — Universidad Tecnológica de Panamá.*
