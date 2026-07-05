# Instalación local de Moodle con Docker

Este repositorio contiene una configuración básica para levantar Moodle en un entorno local usando Docker. La instalación se hizo de esta forma para no instalar PHP, Apache ni MariaDB directamente en Arch Linux.

El entorno queda dividido en dos contenedores:

```txt
moodle-app  -> Apache + PHP + Moodle
moodle-db   -> MariaDB, base de datos de Moodle
```

Moodle queda disponible en:

```txt
http://localhost:8080
```

---

## 1. Levantar los contenedores

Desde la carpeta donde están `compose.yml` y `Dockerfile.moodle`, ejecutar:

```bash
docker compose up -d --build
```

Qué hace este comando:

- `docker compose`: lee el archivo `compose.yml`.
- `up`: crea y levanta los servicios definidos.
- `-d`: ejecuta los contenedores en segundo plano.
- `--build`: construye la imagen de Moodle usando `Dockerfile.moodle`.

Después de terminar, verificar que los contenedores estén activos:

```bash
docker compose ps
```

Deben aparecer los servicios `moodle-app` y `moodle-db` en estado `running` o `Up`.

---

## 2. Abrir Moodle en el navegador

Entrar a:

```txt
http://localhost:8080
```

Moodle mostrará el instalador inicial.

---

## 3. Confirmar rutas de Moodle

En la pantalla **Confirme las rutas**, usar estos valores:

```txt
Dirección Web:        http://localhost:8080
Directorio Moodle:   /var/www/html
Directorio de Datos: /var/moodledata
```

Explicación:

- `/var/www/html` es donde está el código de Moodle dentro del contenedor.
- `/var/moodledata` es donde Moodle guarda archivos internos, caché y datos subidos.
- `http://localhost:8080` es la URL local desde el navegador.

---

## 4. Seleccionar motor de base de datos

En la pantalla de base de datos, seleccionar:

```txt
MySQL mejorado (native/mysqli)
```

Aunque se usa MariaDB, Moodle la configura inicialmente con el driver MySQL mejorado. Luego se ajusta el tipo real a `mariadb` en `config.php`.

---

## 5. Configurar conexión a la base de datos

En la pantalla **Ajustes de base de datos**, colocar:

```txt
host de la Base de Datos:       moodle-db
Nombre de la base de datos:     moodle
Usuario de la base de datos:    moodleuser
Contraseña de la base de datos: moodlepass
Prefijo de tablas:              mdl_
Puerto de BaseDatos:            vacío
Socket Unix:                    vacío
```

Importante: el host debe ser `moodle-db`, no `localhost`.

Dentro de Docker, `localhost` apuntaría al mismo contenedor de Moodle, pero la base de datos está en otro contenedor llamado `moodle-db`.

---

## 6. Aceptar licencia

Después de validar la base de datos, Moodle mostrará la licencia.

Presionar:

```txt
Continuar
```

---

## 7. Corregir validaciones del servidor

Durante las comprobaciones del servidor aparecieron dos ajustes necesarios:

1. Cambiar el tipo de base de datos de `mysqli` a `mariadb`.
2. Verificar/instalar dependencias de Composer.

Entrar al contenedor de Moodle:

```bash
docker exec -it moodle-app bash
```

Este comando abre una terminal dentro del contenedor `moodle-app`.

### 7.1 Cambiar `mysqli` por `mariadb`

Dentro del contenedor ejecutar:

```bash
sed -i "s/'mysqli'/'mariadb'/" /var/www/html/config.php
```

Qué hace:

- Busca el valor `'mysqli'` en `config.php`.
- Lo reemplaza por `'mariadb'`.
- Esto permite que Moodle reconozca correctamente la base de datos MariaDB.

Verificar el cambio:

```bash
grep dbtype /var/www/html/config.php
```

Debe mostrar:

```php
$CFG->dbtype    = 'mariadb';
```

### 7.2 Instalar Composer dentro del contenedor

Ir al directorio de Moodle:

```bash
cd /var/www/html
```

Descargar el instalador de Composer:

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```

Instalar Composer:

```bash
php composer-setup.php
```

Ejecutar la instalación de dependencias:

```bash
COMPOSER_ALLOW_SUPERUSER=1 php composer.phar install --no-dev --classmap-authoritative
```

Qué hace:

- Usa el archivo `composer.lock` de Moodle.
- Genera el directorio `vendor/`.
- Crea el autoload optimizado para producción.
- `--no-dev` evita instalar dependencias de desarrollo.
- `--classmap-authoritative` optimiza la carga de clases.

Si aparece un aviso de Git sobre `dubious ownership`, ejecutar:

```bash
git config --global --add safe.directory /var/www/html
```

Qué hace:

- Le indica a Git que confíe en `/var/www/html`.
- Evita advertencias porque el repositorio puede pertenecer a otro usuario dentro del contenedor.

Verificar que Composer quedó instalado:

```bash
ls -la /var/www/html/vendor/autoload.php
```

Debe existir el archivo `vendor/autoload.php`.

---

## 8. Corregir recomendación de PHP

Moodle recomendó activar `zend.exception_ignore_args`.

Dentro del contenedor ejecutar:

```bash
echo "zend.exception_ignore_args=On" >> /usr/local/etc/php/conf.d/moodle.ini
```

Qué hace:

- Agrega una configuración de seguridad a PHP.
- Evita mostrar argumentos sensibles en excepciones.

Salir del contenedor:

```bash
exit
```

Reiniciar Moodle:

```bash
docker compose restart moodle
```

Qué hace:

- Reinicia solo el servicio Moodle.
- Permite que Apache/PHP carguen la nueva configuración.

---

## 9. Continuar instalación desde el navegador

Volver a Moodle y presionar:

```txt
Recargar
```

Cuando las comprobaciones estén correctas, Moodle mostrará:

```txt
Su entorno de servidor cumple todos los requisitos mínimos.
```

El aviso de HTTPS puede ignorarse en local porque se está usando `http://localhost:8080`.

Luego presionar:

```txt
Continuar
```

Moodle creará sus tablas internas. Este proceso puede tardar unos minutos.

---

## 10. Crear usuario administrador

Cuando Moodle pida la cuenta de administrador, se puede usar una configuración local como esta:

```txt
Usuario:       admin
Contraseña:   Admin123*
Nombre:       Administrador
Apellido(s):  Usuario
Email:        admin@example.com
Ciudad:       LIMA
País:         Perú
Zona horaria: America/Lima
```

La contraseña debe tener:

- mínimo 8 caracteres,
- al menos 1 número,
- al menos 1 minúscula,
- al menos 1 mayúscula,
- al menos 1 carácter especial.

No marcar:

```txt
Forzar cambio de contraseña
```

Luego presionar:

```txt
Actualizar información personal
```

---

## 11. Configurar página inicial del sitio

En la pantalla de ajustes iniciales del sitio:

```txt
Nombre completo del sitio: Moodle Local
Nombre corto del sitio:    Moodle
Resumen:                   vacío
Zona horaria por defecto:  America/Lima
Registrarse a sí mismo:   Deshabilitar
No-reply:                  noreply@example.com
Email de soporte:          admin@example.com
```

Luego presionar:

```txt
Guardar cambios
```

---

## 12. Resultado final

Si todo salió correctamente, Moodle redirige al tablero del administrador:

```txt
http://localhost:8080/my/
```

La instalación local queda lista para configurar plugins, servicios web o integraciones posteriores.

---

## Comandos útiles

Ver estado de los contenedores:

```bash
docker compose ps
```

Ver logs de Moodle:

```bash
docker compose logs -f moodle
```

Ver logs de la base de datos:

```bash
docker compose logs -f moodle-db
```

Entrar al contenedor de Moodle:

```bash
docker exec -it moodle-app bash
```

Reiniciar Moodle:

```bash
docker compose restart moodle
```

Apagar los contenedores:

```bash
docker compose down
```

Borrar contenedores y volúmenes de datos:

```bash
docker compose down -v
```

Cuidado: `docker compose down -v` elimina también la base de datos y los datos de Moodle.
