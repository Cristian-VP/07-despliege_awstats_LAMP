# Implementación de AWStats y Pila LAMP en Contenedor Docker

**Práctica 6: Estadísticas Web y Sistema LAMP**

Este documento detalla la implementación de AWStats para análisis de tráfico web y la configuración completa de una pila LAMP (Linux, Apache, MySQL, PHP) dentro de un contenedor Docker sobre Fedora 43. El proyecto extiende una infraestructura web existente con HTTPS y autenticación, añadiendo capacidades de monitorización estadística y gestión de bases de datos.

Este documento detalla la implementación de AWStats para análisis de tráfico web y la configuración completa de una pila LAMP (Linux, Apache, MySQL, PHP) dentro de un contenedor Docker . El proyecto extiende una infraestructura web existente con HTTPS y autenticación, añadiendo capacidades de monitorización estadística y gestión de bases de datos.

---

## Contexto del Proyecto

### Infraestructura Base

El proyecto parte de un servidor Apache 2.4 ejecutándose en Docker con las siguientes características:

- Contenedor: `apache_auth` (imagen oficial httpd:2.4 sobre Debian Trixie)
- Host: Fedora 43
- Sitio web: www.sitio1.com
- Puertos: 8080 (HTTP) y 8443 (HTTPS)
- Características: SSL/TLS con certificados autofirmados, autenticación por grupos

### Objetivos

1. Implementar AWStats para análisis de tráfico web con actualización automática
2. Completar la pila LAMP añadiendo MySQL/MariaDB y PHP
3. Instalar phpMyAdmin para gestión web de bases de datos
4. Adaptar configuraciones de Ubuntu/Debian a la arquitectura del contenedor

---

## PARTE 1: IMPLEMENTACIÓN DE AWSTATS

### 1.1 Instalación de AWStats

AWStats es una herramienta de análisis de logs de servidor web que genera estadísticas detalladas sobre visitantes, páginas vistas, navegadores y más.

```bash
# Actualizar repositorios e instalar AWStats
sudo docker exec apache_auth apt update
sudo docker exec apache_auth apt install -y awstats libgeo-ip-perl libgeo-ipfree-perl
```

![Verificación de instalación de AWStats](screeenshots/07-lamp/awstat_docker-install.png)

*La instalación incluye módulos Perl necesarios para geolocalización de IPs y procesamiento de logs.*

### 1.2 Configuración de AWStats para sitio1.com

Se crea un archivo de configuración específico para el sitio a partir de la plantilla predeterminada.

```bash
# Crear configuración específica
sudo docker exec apache_auth cp /etc/awstats/awstats.conf /etc/awstats/awstats.sitio1.com.conf
```

![Copia del archivo de configuración](screeenshots/07-lamp/check_awstats_installed.png)

*El archivo awstats.sitio1.com.conf contendrá la configuración personalizada del sitio.*

### 1.3 Ajuste de Parámetros Críticos

Se configuran tres directivas esenciales que determinan qué logs procesar y cómo identificar el sitio.


![Configuración de parámetros principales](screeenshots/07-lamp/awstats-log-file_site-domine_host-aliases.png)

*LogFile apunta a los logs de Apache en el contenedor, SiteDomain identifica el sitio y HostAliases define variantes de nombre válidas.*

### 1.4 Habilitación de Logs en Apache

La imagen httpd:2.4 oficial redirige logs a stdout/stderr por defecto. Para AWStats se requieren archivos físicos de log, modificando httpd.conf.

```apache
# En httpd.conf - cambiar de stdout a archivo
ErrorLog "logs/error_log"
CustomLog "logs/access_log" combined
```

Tras reiniciar Apache, los logs se generan en `/usr/local/apache2/logs/access_log`.

### 1.5 Primera Generación de Estadísticas

AWStats procesa los logs mediante su script Perl, creando una base de datos de estadísticas.

```bash
# Ejecutar procesamiento inicial
sudo docker exec apache_auth /usr/lib/cgi-bin/awstats.pl -config=sitio1.com -update
```

![Generación inicial de estadísticas](screeenshots/07-lamp/estadistica_inicial_awstats-pl.png)

*El script analiza cada línea del log, extrayendo información de visitantes, IPs, páginas solicitadas y más.*

### 1.6 Activación del Módulo CGI

AWStats requiere CGI para su interfaz web. Se habilita el módulo cgid (versión para MPM prefork/event).

```apache
# En httpd.conf
LoadModule cgid_module modules/mod_cgid.so
LoadModule actions_module modules/mod_actions.so
```


#### Verificar activación


![Módulo CGI habilitado](screeenshots/07-lamp/cgi_module-enable.png)

*El módulo cgid_module permite ejecutar scripts Perl de AWStats.*

### 1.7 Configuración de Apache para AWStats

Se añaden alias y permisos en site.conf para acceder a AWStats vía web.

![Configuración de Apache para AWStats](screeenshots/07-lamp/site-conf_for_awstats.png)

*ScriptAlias /awstats mapea la URL al directorio CGI de AWStats.*

### 1.8 Acceso Web a AWStats

Una vez configurado, AWStats es accesible vía navegador en la ruta /awstats.

**URL de acceso:** `https://www.sitio1.com:8443/awstats/awstats.pl?config=sitio1.com`

![AWStats funcionando en navegador](screeenshots/07-lamp/awstats_web-https_service.png)

*La interfaz muestra estadísticas de visitantes, páginas más vistas, navegadores, sistemas operativos y ubicaciones geográficas.*

### 1.9 Generación de Tráfico con Apache Benchmark

Para demostrar la actualización de estadísticas, se generan 5000 peticiones HTTP usando la herramienta ab.

```bash
# Instalar herramientas de Apache (si no están instaladas)
sudo dnf install -y httpd-tools

# Ejecutar 5000 peticiones con 10 conexiones concurrentes
ab -n 5000 -c 10 http://www.sitio1.com:8080/
```

![Ejecución de Apache Benchmark](screeenshots/07-lamp/ab_5000_requests.png)

*Apache Benchmark genera carga sintética mostrando métricas de rendimiento: peticiones por segundo, tiempo de respuesta y distribución de latencia.*

### 1.10 Actualización y Comparación de Estadísticas

Tras generar tráfico, se actualiza AWStats para reflejar las nuevas peticiones.

```bash
# Actualizar estadísticas
sudo docker exec apache_auth /usr/lib/cgi-bin/awstats.pl -config=sitio1.com -update
```

![Estadísticas actualizadas con 5000 peticiones](screeenshots/07-lamp/awstats_we-https_5000-reqest.png)

*Las estadísticas reflejan el incremento significativo en número de visitas, páginas vistas y hits totales comparado con la captura anterior.*

### 1.11 Automatización con Crontab

Para mantener las estadísticas actualizadas automáticamente, se configura una tarea programada que ejecuta el script cada 3 horas.

![Configuración de Crontab](screeenshots/07-lamp/contrab_modified.png)

*La tarea cron garantiza que AWStats procese nuevos logs cada tres horas sin intervención manual.*

---

## PARTE 2: IMPLEMENTACIÓN DE LA PILA LAMP

### 2.1 Instalación de MySQL/MariaDB

MariaDB es una bifurcación de MySQL que ofrece compatibilidad total con mejoras de rendimiento y licencia open source.

```bash
# Instalar MariaDB server y cliente
sudo docker exec apache_auth apt install -y mariadb-server mariadb-client

# Iniciar servicio
sudo docker exec apache_auth service mariadb start
```

![Instalación de MariaDB](screeenshots/07-lamp/maria-db_instaled.png)

*MariaDB 11.8.3 se instala junto con sus dependencias y herramientas de administración.*

### 2.2 Configuración de Seguridad de MySQL

Se establece contraseña para el usuario root y se eliminan cuentas anónimas y bases de datos de prueba.

```bash
# Establecer contraseña de root
sudo docker exec apache_auth mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED BY 'rootpass123'; FLUSH PRIVILEGES;"
```

![Configuración de usuario root](screeenshots/07-lamp/maria-db_root-user.png)

*Se configura autenticación para root y se verifica la creación del usuario.*

### 2.3 Instalación Segura de MySQL

Se ejecutan tareas de seguridad manualmente: eliminar usuarios anónimos, deshabilitar login remoto de root y borrar base de datos test.


![Proceso mysql_secure_installation](screeenshots/07-lamp/mysql_secure_installation.png)

*Se muestran usuarios finales y bases de datos después del proceso de securización.*

### 2.4 Instalación de PHP

PHP 8.4 se instala junto con el módulo Apache y el conector MySQL.

```bash
# Instalar PHP y módulos
sudo docker exec apache_auth apt install -y php libapache2-mod-php php-mysql
```

El módulo PHP de Debian está compilado para Apache2, pero nuestro contenedor usa httpd (Apache oficial). Se requiere configuración manual en httpd.conf:


**URL de prueba:** `https://www.sitio1.com:8443/prueba.php`

![PHP funcionando en navegador](screeenshots/07-lamp/php_web_init.png)

*La página phpinfo() confirma que PHP 8.4.11 está activo, mostrando módulos cargados, directivas de configuración y variables de entorno.*

### 2.5 Instalación de phpMyAdmin

phpMyAdmin es una interfaz web para administración de bases de datos MySQL/MariaDB escrita en PHP.

```bash
# Instalar phpMyAdmin y extensiones PHP necesarias
sudo docker exec apache_auth apt install -y phpmyadmin php-mbstring php-zip php-gd php-json php-curl
```

Durante la instalación se generan errores de configuración automática porque dbconfig-common no puede conectarse sin contraseña. Se resuelve configurando manualmente.

### 2.8 Configuración Manual de phpMyAdmin

Se crea el archivo de configuración principal especificando autenticación por cookie.

```bash
# Crear config.inc.php
sudo docker exec apache_auth bash -c 'cat > /etc/phpmyadmin/config.inc.php << "EOFPHP"
<?php
$cfg["blowfish_secret"] = "QtdRoGmbc9{8IZr323r023r}";
$i = 0;
$i++;
$cfg["Servers"][$i]["auth_type"] = "cookie";
$cfg["Servers"][$i]["host"] = "localhost";
$cfg["Servers"][$i]["compress"] = false;
$cfg["Servers"][$i]["AllowNoPassword"] = false;
$cfg["UploadDir"] = "";
$cfg["SaveDir"] = "";
EOFPHP'
```

### 2.9 Configuración de Alias Apache para phpMyAdmin

Se añade la configuración de alias en site.conf para acceder a phpMyAdmin vía web.


![Configuración de alias phpMyAdmin](screeenshots/07-lamp/php-config_site.conf.png)

*El alias /phpmyadmin mapea a la instalación de phpMyAdmin en /usr/share/phpmyadmin.*


### 2.10 Acceso Web a phpMyAdmin

phpMyAdmin está disponible en la ruta /phpmyadmin con autenticación requerida.

**URL de acceso:** `https://www.sitio1.com:8443/phpmyadmin`

**Credenciales:**
- Usuario: root
- Contraseña: rootpass123

![Pantalla de login de phpMyAdmin](screeenshots/07-lamp/php-my-admin_login.png)

*Interfaz de autenticación de phpMyAdmin solicitando credenciales.*

![phpMyAdmin tras login exitoso](screeenshots/07-lamp/php-my-admin_logged.png)

*Panel principal de phpMyAdmin mostrando bases de datos disponibles, herramientas de administración y opciones de consulta SQL.*

---

## Arquitectura del Sistema Implementado

El siguiente diagrama ilustra el flujo de datos y componentes del sistema completo:

```mermaid
graph TB
    subgraph "Host: Fedora 43"
        CRON[Cron Job<br/>Actualización AWStats<br/>cada 3 horas]
        BROWSER[Navegador Web<br/>Usuario]
    end

    subgraph "Contenedor Docker: apache_auth"
        subgraph "Apache httpd 2.4"
            HTTPD[Apache Server<br/>MPM Prefork<br/>Puerto 80/443]
            SSL[Módulo SSL/TLS<br/>Certificados]
            PHP_MOD[Módulo PHP 8.4<br/>libphp8.4.so]
            CGI_MOD[Módulo CGI<br/>mod_cgid]
            AUTH[Autenticación<br/>htpasswd + grupos]
        end

        subgraph "Aplicaciones Web"
            SITE[www.sitio1.com<br/>DocumentRoot]
            AWSTATS[AWStats 7.9<br/>Scripts Perl CGI]
            PHPMYADMIN[phpMyAdmin 5.2.2<br/>Interfaz PHP]
            PHPINFO[prueba.php<br/>phpinfo]
        end

        subgraph "Datos y Logs"
            ACCESS_LOG[access_log<br/>Registro de peticiones]
            ERROR_LOG[error_log<br/>Registro de errores]
            AWSTATS_DB[AWStats DB<br/>Estadísticas procesadas]
        end

        subgraph "Base de Datos"
            MARIADB[MariaDB 11.8.3<br/>Puerto 3306]
            DB_SYS[Bases de datos:<br/>mysql, phpmyadmin,<br/>information_schema,<br/>performance_schema]
        end
    end

    BROWSER -->|"HTTP :8080<br/>HTTPS :8443"| HTTPD
    
    HTTPD -->|SSL/TLS| SSL
    HTTPD -->|Autenticación| AUTH
    HTTPD -->|Procesa PHP| PHP_MOD
    HTTPD -->|Ejecuta CGI| CGI_MOD
    
    HTTPD -->|"/"| SITE
    HTTPD -->|"/awstats"| AWSTATS
    HTTPD -->|"/phpmyadmin"| PHPMYADMIN
    HTTPD -->|"/prueba.php"| PHPINFO
    
    HTTPD -->|Escribe| ACCESS_LOG
    HTTPD -->|Escribe| ERROR_LOG
    
    AWSTATS -->|Lee y procesa| ACCESS_LOG
    AWSTATS -->|Genera| AWSTATS_DB
    
    PHP_MOD -->|Ejecuta| PHPMYADMIN
    PHP_MOD -->|Ejecuta| PHPINFO
    
    PHPMYADMIN -->|Consultas SQL| MARIADB
    MARIADB -->|Gestiona| DB_SYS
    
    CRON -.->|Ejecuta script| AWSTATS
    
    style HTTPD fill:#e1f5ff
    style MARIADB fill:#fff4e1
    style AWSTATS fill:#f0f0f0
    style PHPMYADMIN fill:#e8f5e9
    style BROWSER fill:#fce4ec
    style CRON fill:#fff9c4
```

### Descripción del Flujo

1. **Entrada de Tráfico:** El navegador del usuario realiza peticiones HTTP/HTTPS a los puertos 8080/8443 del host, mapeados al contenedor.

2. **Procesamiento Apache:** El servidor httpd recibe las peticiones, aplicando SSL/TLS si es HTTPS y verificando autenticación según la ruta solicitada.

3. **Enrutamiento de Contenido:**
   - Peticiones a `/` sirven contenido estático del sitio
   - Peticiones a `/awstats` ejecutan scripts Perl vía CGI
   - Peticiones a `/phpmyadmin` y `/prueba.php` son procesadas por PHP
   - Peticiones a `/ficheros` requieren autenticación por grupos

4. **Registro de Actividad:** Todas las peticiones se registran en access_log, mientras errores van a error_log.

5. **Análisis Estadístico:** AWStats lee access_log periódicamente (vía cron o manualmente), procesa las entradas y genera una base de datos de estadísticas accesible vía web.

6. **Gestión de Base de Datos:** phpMyAdmin proporciona interfaz web para administrar MariaDB, permitiendo crear/modificar bases de datos, tablas y ejecutar consultas SQL.

7. **Automatización:** Un trabajo cron en el host ejecuta el script de AWStats cada 3 horas para mantener estadísticas actualizadas automáticamente.

---

## Adaptaciones para Entorno Docker

### Diferencias con Instalación Nativa Ubuntu

| Aspecto | Ubuntu Nativo | Docker (httpd:2.4) |
|---------|---------------|-------------------|
| Directorio configuración Apache | `/etc/apache2/` | `/usr/local/apache2/conf/` |
| Directorio documentos | `/var/www/html/` | `/usr/local/apache2/htdocs/` |
| Directorio logs | `/var/log/apache2/` | `/usr/local/apache2/logs/` |
| Archivo configuración principal | `apache2.conf` | `httpd.conf` |
| Archivo configuración sitio | `sites-available/*.conf` | `conf.d/*.conf` |
| Nombre ejecutable | `apache2` / `apache2ctl` | `httpd` / `apachectl` |
| Módulos habilitados | `a2enmod` | Edición manual httpd.conf |
| Sitios habilitados | `a2ensite` | Incluir en httpd.conf |
| MPM por defecto | `event` o `prefork` | `event` |
| Servicio | `systemd` | `service` dentro del contenedor |

### Desafíos y Soluciones

1. **Logs a stdout:** La imagen oficial redirige logs a stdout/stderr para Docker. Solución: modificar httpd.conf para escribir en archivos físicos.

2. **Módulo PHP incompatible:** libapache2-mod-php está compilado para rutas de Apache2 Debian. Solución: cargar manualmente el módulo .so y configurar handlers.

3. **MPM incompatible:** PHP requiere MPM prefork, pero la imagen usa event. Solución: cambiar LoadModule en httpd.conf.

4. **Persistencia de MariaDB:** El servicio MariaDB no se inicia automáticamente tras restart del contenedor. Solución: ejecutar `service mariadb start` manualmente o usar script de inicio.

5. **Configuración phpMyAdmin:** dbconfig-common falla por falta de contraseña root. Solución: crear config.inc.php manualmente.

---

## Resultados y Verificación

### URLs de Acceso Funcionales

- **Sitio principal:** `https://www.sitio1.com:8443/`
- **AWStats:** `https://www.sitio1.com:8443/awstats/awstats.pl?config=sitio1.com`
- **phpinfo():** `https://www.sitio1.com:8443/prueba.php`
- **phpMyAdmin:** `https://www.sitio1.com:8443/phpmyadmin`

### Componentes Instalados y Versiones

- Apache httpd: 2.4.65
- AWStats: 7.9
- MariaDB: 11.8.3
- PHP: 8.4.11
- phpMyAdmin: 5.2.2
- Sistema base contenedor: Debian GNU/Linux 13 (Trixie)

### Funcionalidades Implementadas

1. Análisis estadístico de tráfico web con AWStats
2. Actualización automática de estadísticas cada 3 horas
3. Gestión de bases de datos mediante phpMyAdmin
4. Procesamiento de scripts PHP dinámicos
5. Conexión PHP-MySQL operativa
6. Autenticación y cifrado SSL/TLS mantenidos del proyecto base

---

## Conclusiones

Se ha logrado implementar exitosamente un stack LAMP completo dentro de un contenedor Docker, adaptando procedimientos de instalación nativa Ubuntu a la arquitectura de la imagen httpd:2.4 oficial. La integración de AWStats proporciona capacidades de monitorización y análisis de tráfico web, mientras que la adición de MySQL/MariaDB y PHP completa las herramientas necesarias para desarrollo y gestión de aplicaciones web dinámicas.

Las adaptaciones realizadas demuestran flexibilidad en la resolución de incompatibilidades entre distribuciones Linux y configuraciones de Apache, manteniendo la funcionalidad completa del sistema mientras se aprovechan las ventajas de la contenerización con Docker.

---


