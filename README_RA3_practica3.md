## RA3 · Práctica 3 · Importar y exportar contenidos en distintos formatos

**Módulo:** Implantación de Aplicaciones Web (0376) · ASIR 2º
**Criterio:** RA3 · CE e — importar y exportar contenidos en distintos formatos
**Entorno:** WordPress en Docker Compose (`ra2-ws`), con WP-CLI (`./wp`) y MariaDB 11.8 (contenedor `ra2-ws-db-1`)
**Fecha de realización:** 24/11/2026

### Objetivo

Mover contenidos y usuarios entre sitios WordPress usando cuatro formatos (WXR, CSV, JSON y SQL) y entender cuándo conviene cada uno.

### Resumen de formatos

| Formato | Qué lleva | Para qué lo he usado | Herramienta |
|---|---|---|---|
| **WXR** (XML de WordPress) | Entradas, páginas, categorías, etiquetas, comentarios, autores | Pasar contenido de un WordPress a otro | `wp export` / `wp import` |
| **CSV** | Una tabla, una fila por elemento | Importar usuarios y sacar listados a una hoja de cálculo | `wp user import-csv`, `--format=csv` |
| **JSON** | Datos estructurados | Que otra aplicación lea o escriba en el sitio (API REST) | `--format=json`, `curl` a `/wp-json/` |
| **SQL** | La base de datos completa (o una tabla) | Copias de seguridad y migraciones completas | `mariadb-dump` |

---

### Paso 1 · Preparar la carpeta de salida

```bash
mkdir -p exportaciones
```

La carpeta `exportaciones/` está en `.gitignore`, así que nada de lo que se genere en ella se sube al repositorio.

---

### Paso 2 · Exportar el sitio en WXR

```bash
sudo ./wp export --stdout > exportaciones/adamsitio.WordPress.2026-11-24.xml
grep -c '<item>' ./exportaciones/adamsitio.WordPress.2026-11-24.xml
grep -o '<wp:post_type>.*</wp:post_type>' exportaciones/adamsitio.WordPress.2026-11-24.xml | sort | uniq -c
```

`wp export` genera el mismo fichero que Herramientas → Exportar del panel. Con `--stdout` lo escribe por la salida estándar y `>` lo guarda en el equipo.

![Exportación WXR y recuento de elementos](docs/img/ra3-p3/paso2-export-wxr.png)

**Resultado:** el fichero contiene **29 elementos** (`<item>`), repartidos así:

| Tipo (`wp:post_type`) | Nº |
|---|---|
| `flamingo_contact` | 8 |
| `page` | 8 |
| `post` | 5 |
| `rcb-banner-link` | 3 |
| `flamingo_inbound` | 2 |
| `rcb-cookie` | 1 |
| `wp_global_styles` | 1 |
| `wpcf7_contact_form` | 1 |

Además de entradas y páginas aparecen los tipos de los plugins instalados en el RA anterior: formulario de contacto (`wpcf7_contact_form` y Flamingo) y aviso de cookies (`rcb-*`).

**Incidencia:** la primera vez que lancé el comando con `sudo` el proceso quedó parado (`[1]+ Stopped`) porque `sudo` pedía la contraseña mientras la salida estaba redirigida. Además, el `grep` con `sitio_*.xml` falló (`No such file or directory`) porque el fichero se llama `adamsitio.WordPress.2026-11-24.xml`. Lo resolví usando el nombre real del fichero.

---

### Paso 3 · Importar contenidos de ejemplo (WXR)

Copié `contenidos_asir.xml` (facilitado por el profesorado) en la carpeta `datos/` del repositorio y ejecuté:

```bash
./wp plugin install wordpress-importer --activate
./wp import /datos/contenidos_asir.xml --authors=create
./wp post list --post_type=post,page --fields=ID,post_type,post_title,post_author
./wp term list category --fields=name,count
```

El importador es un plugin oficial. `--authors=create` crea los autores del fichero si no existen. La ruta es `/datos/...` porque es la ruta dentro del contenedor `wpcli`.

![Importación del fichero WXR](docs/img/ra3-p3/paso3-import-wxr.png)

**Resultado:**

- Plugin *Importador de WordPress 0.9.7* instalado y activado.
- Se procesaron **8 elementos** del fichero: 6 entradas (`#101`–`#106`) y 2 páginas (`#107` «Horario del ciclo» y `#108` «Normas del aula técnica»).
- Mensaje final: `Success: Finished importing from '/datos/contenidos_asir.xml' file.`
- Las categorías quedaron así: **Eventos 3, Noticias 3, Prácticas 1, Sin categoría 4**.

El importador avisa de que hay que actualizar contraseñas y roles de los usuarios importados; es lo que se hace en el paso siguiente.

---

### Paso 4 · Importar usuarios desde CSV

Copié `usuarios.csv` en `datos/` y miré las primeras líneas. La primera fila contiene los nombres de los campos:

```bash
head -3 datos/usuarios.csv
./wp user import-csv /datos/usuarios.csv
./wp user list --fields=user_login,display_name,roles
```

![Cabecera del CSV de usuarios](docs/img/ra3-p3/paso4a-csv-usuarios.png)

Campos del CSV: `user_login, user_email, display_name, first_name, last_name, role`.

> En la captura se ven dos intentos fallidos con `./wp user import-csv ./d...` y `./datos/` mientras usaba el tabulador. Fallan porque la ruta debe ser la del contenedor (`/datos/usuarios.csv`), no la del equipo. También aparecen los ficheros `*:Zone.Identifier`, que genera Windows al descargar archivos y que no afectan a la práctica.

![Importación de usuarios desde CSV](docs/img/ra3-p3/paso4b-import-csv.png)

**Resultado:**

| Acción | Usuarios |
|---|---|
| Creados (`created`) | `profe.bd`, `alumno.fct`, `exalumno.2025` |
| Actualizados (`updated`) | `coord.web`, `profe.redes`, `profe.so`, `alumna.fct`, `familia.garcia` |

Los usuarios que ya existían se **actualizan** con los datos del CSV en lugar de duplicarse. El CSV no lleva contraseñas: WordPress genera una aleatoria para cada usuario nuevo, que es lo correcto (nunca se pasan contraseñas en un fichero de texto).

---

### Paso 5 · Exportar listados en CSV y JSON

```bash
./wp post list --post_type=post --fields=ID,post_title,post_date,post_status --format=csv > exportaciones/entradas.csv
./wp user list --fields=user_login,user_email,roles --format=json > exportaciones/usuarios.json
cat exportaciones/entradas.csv
python3 -m json.tool exportaciones/usuarios.json | head -20
```

Casi todas las órdenes `list` de WP-CLI admiten `--format=table|csv|json|yaml|count`: es el mismo dato en el formato que necesite quien lo vaya a usar.

![Exportación a CSV y JSON](docs/img/ra3-p3/paso5-export-csv-json.png)

**Resultado:**

- `entradas.csv` tiene cabecera (`ID,post_title,post_date,post_status`) y **9 entradas publicadas** (IDs 101–106, 27, 22, 20 y 18, según el listado).
- `usuarios.json` contiene un objeto por usuario con `user_login`, `user_email` y `roles` (por ejemplo `alumna.fct` y `alumno.fct` como *contributor*, `coord.web` como *editor* y `exalumno.2025` como *subscriber*).

---

### Paso 6 · JSON desde la API REST

```bash
curl -s "http://localhost:8080/wp-json/wp/v2/posts?per_page=3&_fields=id,title,link" | python3 -m json.tool
curl -s "http://localhost:8080/wp-json/wp/v2/users?_fields=id,name" | python3 -m json.tool
```

WordPress publica sus contenidos en JSON bajo `/wp-json/`. Es lo que usan las apps móviles, el editor de bloques y cualquier programa que quiera integrarse con el sitio. Leer contenido público no requiere autenticación.

![Consultas a la API REST](docs/img/ra3-p3/paso6-api-rest.png)

**Resultado:**

- Las tres últimas entradas: `27 · Entrada del profe`, `22 · Mi primera semana en practicas` y `20 · TUTORIALES`, cada una con su `id`, título y enlace.
- Usuarios que han publicado algo (públicos): ids 4, 2, 3, 7 y 1.

**Observación de seguridad:** la API muestra el nombre visible de los usuarios sin autenticarse. Es información pública, así que conviene que el `display_name` no revele datos sensibles (como el usuario de login o el correo). Además, los caracteres con tilde salen como `\u00e1`, `\u00f3`: es la codificación JSON estándar y se decodifica sola en cualquier aplicación.

---

### Paso 7 · SQL: exportar una tabla y entender el riesgo

```bash
docker compose exec -T db sh -c 'mariadb-dump --no-tablespaces -u"$WP_DB_USER" -p"$WP_DB_PASSWORD" "$WP_DB_NAME" wp_users' > exportaciones/wp_users.sql
grep -o "'\$wp\$[^']*'" exportaciones/wp_users.sql | head -3
```

Un volcado SQL puede limitarse a una tabla; aquí exporto `wp_users` para ver qué contiene.

**Incidencia:** la primera vez el comando se partió en dos líneas al pegarlo (la `\` quedó suelta) y la redirección `> exportaciones/wp_users.sql` no se aplicó, así que el volcado salió por pantalla en lugar de guardarse en el fichero:

![Volcado mostrado por pantalla (redirección fallida)](docs/img/ra3-p3/paso7a-dump-pantalla.png)

Aun así sirve para ver la estructura de la tabla `wp_users` (`ID`, `user_login`, `user_pass`, `user_email`, `display_name`…) y los 10 usuarios con sus datos. Volví a lanzar el comando **en una sola línea** y el fichero se generó correctamente:

![Hashes de contraseña dentro del volcado](docs/img/ra3-p3/paso7b-hashes.png)

**Resultado:** el volcado contiene cadenas que empiezan por `$wp$2y$10$...`, que son las **contraseñas cifradas con bcrypt**. No se pueden descifrar, pero sí atacar por fuerza bruta si alguien obtiene el fichero.

**Conclusión:** por eso `backups/` y `exportaciones/` están en `.gitignore`: un volcado SQL es información sensible y no debe subirse al repositorio ni compartirse sin control.

> Comprobación pendiente de capturar: `git status` no debe mostrar la carpeta `exportaciones/`.

---

### Paso 8 · Intercambio con mi pareja (cooperativo)

1. Crear en mi sitio una entrada en la categoría **Prácticas** que explique, en cinco líneas, para qué sirve cada formato.
2. Exportarla desde Herramientas → Exportar → Entradas → Categoría: Prácticas.
3. Pasar el fichero a mi pareja, que lo importa desde Herramientas → Importar → WordPress y lo publica en su sitio.

> **Pendiente:** añadir aquí las capturas de este paso (entrada creada, exportación filtrada por categoría e importación en el sitio de la pareja con su autor).

---

### Conclusiones: cuándo usar cada formato

- **WXR:** para mover contenido (entradas, páginas, taxonomías, autores) de un WordPress a otro. No incluye la configuración completa ni los plugins.
- **CSV:** para llevar listados a una hoja de cálculo o cargar usuarios en bloque. Al abrirlo en Calc conviene elegir coma como separador y UTF-8 como codificación.
- **JSON / API REST:** para que otras aplicaciones lean o escriban en el sitio. Lo público no requiere autenticación, por lo que hay que cuidar qué datos se exponen.
- **SQL:** para copias de seguridad y migraciones completas. Es el formato más completo y también el más delicado, porque incluye hashes de contraseñas y datos personales.

### Si algo falla

| Síntoma | Solución |
|---|---|
| `wp import`: *WordPress Importer needs to be installed* | `./wp plugin install wordpress-importer --activate` |
| `file doesn't exist` al importar | Comprobar que el fichero está en `datos/` y usar la ruta del contenedor (`/datos/...`) |
| `Error establishing a database connection` al usar `./wp` | Faltan `WP_DB_NAME`, `WP_DB_USER` o `WP_DB_PASSWORD` en el `.env` |
| `rest_no_route` o 404 en `/wp-json/` | Activar los enlaces permanentes o probar `http://localhost:8080/?rest_route=/wp/v2/posts` |
| El volcado SQL sale por pantalla | La redirección `>` no se aplicó: lanzar el comando completo en **una sola línea** |
