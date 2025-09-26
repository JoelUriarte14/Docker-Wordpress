# Entorno de Desarrollo WordPress con Docker

Este proyecto configura un entorno de desarrollo completo para WordPress utilizando Docker Compose. Incluye WordPress, MySQL y phpMyAdmin en contenedores interconectados.

##  Características

- **WordPress**: Última versión estable con puerto 8000
- **Base de Datos**: MySQL 8.0 con configuración optimizada
- **phpMyAdmin**: Interfaz web para gestión de bases de datos (puerto 8080)
- **Volúmenes persistentes**: Datos conservados entre reinicios
- **Red aislada**: Comunicación segura entre servicios

##  Prerrequisitos

- Docker instalado
- Docker Compose instalado
- Puertos 8000, 8080 y 3306 disponibles

##  Instalación y Uso

1. **Clonar o descargar** el archivo `docker-compose.yml`
2. **Ejecutar** el entorno:
   ```bash
   docker-compose up -d