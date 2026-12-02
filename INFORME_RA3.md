# RA3 – Práctica 3: Importación y exportación de contenidos en WordPress

**Módulo:** Implantación de Aplicaciones Web (0376)  
**Curso:** 2.º ASIR  
**Fecha de realización:** 24/11/2026  
**Criterio de evaluación:** RA3 · CE e

## 4. Importación y exportación de contenidos en distintos formatos

### 4.1. Objetivo y formatos utilizados

El objetivo de esta práctica es aprender a trasladar contenidos y usuarios entre instalaciones de WordPress utilizando WXR, CSV, JSON y SQL, mediante WP-CLI, Docker Compose y la API REST. El entorno utilizado corresponde al proyecto `ra2-ws`, con WordPress accesible en `http://localhost:8080` y MariaDB como base de datos.

| Formato | Contenido | Utilidad |
| --- | --- | --- |
| WXR (XML) | Entradas, páginas, categorías, etiquetas, comentarios y autores | Intercambiar contenidos entre sitios WordPress |
| CSV | Datos organizados en filas y columnas | Importar usuarios y exportar listados |
| JSON | Datos estructurados | Integración con aplicaciones y API REST |
| SQL | Estructura y datos de tablas | Copias de seguridad y migraciones de bases de datos |

La carpeta destinada a las exportaciones es `exportaciones/`.

```bash
mkdir -p exportaciones
```

### 4.2. Exportación del sitio en WXR

WordPress permite exportar todo el contenido desde **Herramientas → Exportar → Todo el contenido**. También se puede realizar desde WP-CLI. En la terminal se utilizó el siguiente nombre de archivo:

```bash
sudo ./wp export --stdout > exportaciones/adamsitio.WordPress.2026-11-24.xml
grep -c '<item>' exportaciones/adamsitio.WordPress.2026-11-24.xml
grep -o '<wp:post_type>.*</wp:post_type>' exportaciones/adamsitio.WordPress.2026-11-24.xml | sort | uniq -c
```

La opción `--stdout` envía el XML a la salida estándar y `>` lo guarda en un fichero. Inicialmente se intentó buscar `sitio_*.xml`, pero ese patrón no coincidía con el nombre real. Al utilizar el nombre correcto se obtuvieron **29 elementos**.

| Tipo | Cantidad |
| --- | ---: |
| flamingo_contact | 8 |
| flamingo_inbound | 2 |
| page | 8 |
| post | 4 |
| rcb-banner-link | 4 |
| rcb-cookie | 1 |
| wp_global_styles | 1 |
| wpcf7_contact_form | 1 |
| **Total** | **29** |

![Recuento y clasificación de elementos WXR](capturas/01.png)

La captura acredita el recuento del fichero existente, aunque no muestra la finalización de la orden de exportación ni la descarga desde el panel.

### 4.3. Importación de contenidos de ejemplo (WXR)

Se instaló y activó el importador oficial de WordPress y se importó el fichero proporcionado por el profesorado.

```bash
./wp plugin install wordpress-importer --activate
./wp import /datos/contenidos_asir.xml --authors=create
./wp post list --post_type=post,page --fields=ID,post_type,post_title,post_author
./wp term list category --fields=name,count
```

La ruta `/datos/` corresponde al interior del contenedor WP-CLI. La opción `--authors=create` permite crear autores que no existan y reutilizar los existentes.

La importación terminó correctamente y añadió seis entradas y dos páginas:

| ID | Tipo | Título |
| --- | --- | --- |
| 101 | Entrada | Jornada de puertas abiertas del ciclo ASIR |
| 102 | Entrada | Charla: contenedores en producción |
| 103 | Entrada | Nuevo armario de comunicaciones en el aula |
| 104 | Entrada | Práctica: el stack de WordPress en contenedores |
| 105 | Entrada | Empresas colaboradoras para la formación en empresa |
| 106 | Entrada | Hackathon de ciberseguridad |
| 107 | Página | Horario del ciclo |
| 108 | Página | Normas del aula técnica |

El listado de categorías muestra Eventos (3), Noticias (3), Prácticas (1) y Sin categoría (4). Estos recuentos corresponden al sitio tras la importación, no exclusivamente al fichero importado.

![Instalación, importación y comprobación de contenidos](capturas/02.png)

### 4.4. Importación de usuarios desde CSV

Se examinó la cabecera del fichero CSV para conocer sus campos y posteriormente se importaron los usuarios.

```bash
head -3 datos/usuarios.csv
./wp user import-csv /datos/usuarios.csv
./wp user list --fields=user_login,display_name,roles
```

Los campos incluyen `user_login`, `user_email`, `display_name`, `first_name`, `last_name` y `role`. El importador crea los usuarios nuevos y actualiza los que ya existen, evitando duplicados. El fichero no contiene contraseñas; WordPress genera contraseñas aleatorias para los nuevos usuarios cuando no se proporcionan.

![Comprobación de la estructura CSV](capturas/03.png)

![Resultado de la importación de usuarios](capturas/04.png)

Se observan mensajes de éxito de actualización y creación de usuarios. La captura no incluye el listado final completo solicitado por el enunciado, por lo que queda pendiente documentarlo con el último comando.

### 4.5. Exportación de listados en CSV y JSON

Se exportaron las entradas en CSV y los usuarios en JSON mediante WP-CLI.

```bash
./wp post list --post_type=post --fields=ID,post_title,post_date,post_status --format=csv > exportaciones/entradas.csv
./wp user list --fields=user_login,user_email,roles --format=json > exportaciones/usuarios.json
cat exportaciones/entradas.csv
python3 -m json.tool exportaciones/usuarios.json | head -20
```

El CSV contiene una cabecera y una fila por entrada, con su identificador, título, fecha y estado. El JSON contiene objetos con el nombre de usuario, correo y rol. `json.tool` permite visualizar el JSON con una indentación legible. Para abrir el CSV en una hoja de cálculo se debe seleccionar UTF-8 y la coma como separador.

![Exportación y visualización de CSV y JSON](capturas/05.png)

### 4.6. Consulta JSON mediante la API REST

Se realizaron dos peticiones HTTP GET a la API REST de WordPress.

```bash
curl -s 'http://localhost:8080/wp-json/wp/v2/posts?per_page=3&_fields=id,title,link' | python3 -m json.tool
curl -s 'http://localhost:8080/wp-json/wp/v2/users?_fields=id,name' | python3 -m json.tool
```

El parámetro `per_page=3` limita el resultado a tres entradas y `_fields` selecciona los campos devueltos. La primera consulta devuelve las entradas «Entrada del profe», «Mi primera semana en prácticas» y «TUTORIALES». La segunda devuelve identificadores y nombres de autores públicos. No se necesita autenticación para consultar estos datos públicos.

![Consultas a la API REST](capturas/06.png)

### 4.7. Exportación SQL de la tabla wp_users

Se utilizó `mariadb-dump` desde el contenedor `db` para exportar únicamente la tabla de usuarios.

```bash
docker compose exec -T db sh -c 'mariadb-dump --no-tablespaces -u"$WP_DB_USER" -p"$WP_DB_PASSWORD" "$WP_DB_NAME" wp_users' > exportaciones/wp_users.sql
grep -o "'\$wp\$[^']*'" exportaciones/wp_users.sql | head -3
```

El volcado contiene instrucciones SQL para recrear la tabla e insertar sus registros. En un primer intento se visualizó el volcado en la terminal; posteriormente se ejecutó la orden con la redirección correctamente y se comprobaron tres hashes de contraseña con prefijo `$wp$2y$`.

![Estructura SQL de wp_users; registros sensibles ocultados](capturas/07.png)

![Comprobación de hashes; valores completos ocultados](capturas/08.png)

Las contraseñas se almacenan como hashes, no como texto plano ni como cifrado reversible. Aunque no se puedan descifrar directamente, un atacante podría intentar adivinarlas mediante fuerza bruta. Por ello se han ocultado los registros sensibles y los hashes completos en las capturas destinadas a GitHub.

Para evitar publicar información privada, se debe comprobar que `.gitignore` incluye estas rutas:

```gitignore
.env
backups/
exportaciones/
```

```bash
git status --short
git check-ignore exportaciones/wp_users.sql
```

No se dispone de captura de esta última comprobación. Los volcados SQL, exportaciones con datos de usuarios y credenciales no deben subirse al repositorio.

### 4.8. Intercambio de contenidos con un compañero

Este apartado consiste en crear una entrada en la categoría Prácticas, exportarla e intercambiarla con un compañero. Texto propuesto para la entrada:

> WXR permite trasladar contenidos entre instalaciones de WordPress.  
> CSV facilita la importación de usuarios y el intercambio de listados.  
> JSON permite que otras aplicaciones consulten datos estructurados.  
> SQL sirve para respaldar y migrar bases de datos.  
> Cada formato se utiliza según los datos que se necesiten trasladar.

Procedimiento: crear y publicar la entrada, acceder a **Herramientas → Exportar → Entradas → Categoría: Prácticas**, descargar el WXR y enviarlo al compañero. Para importar el fichero recibido, acceder a **Herramientas → Importar → WordPress** y comprobar que aparece la entrada con su autor.

**Estado:** pendiente de acreditar. Las capturas entregadas no muestran el intercambio ni la entrada del compañero publicada.

### 4.9. Conclusión

La práctica permite comprobar las diferencias entre los cuatro formatos. WXR es adecuado para trasladar contenidos de WordPress; CSV y JSON permiten intercambiar listados y datos estructurados; y SQL permite respaldar tablas de la base de datos. Las pruebas realizadas muestran la importación de contenidos y usuarios, la exportación de listados, la consulta de la API REST y la extracción de la tabla de usuarios. También se ha identificado la importancia de proteger las exportaciones que contienen datos personales y hashes de contraseñas. Queda pendiente acreditar el intercambio cooperativo y las comprobaciones indicadas anteriormente.
