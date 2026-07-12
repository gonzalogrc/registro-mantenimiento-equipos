# Tecnologías 

- **Frontend:** HTML/CSS con Flask Templates
- **Backend:** Flask 
- **Base de datos:** SQLite
- **Sistema Operativo:** Ubuntu Server
- **Contenerización:** Docker
- **Puerto:** 5008

# Versiones del proyecto:

| Rama | Descripción |
|------|-------------|
| **main** | Versión original del proyecto. |
| **interfaz-oscura** | Implementa una interfaz en modo oscuro modificando el archivo `static/style.css` e incorpora un nuevo registro modificando el archivo `config.py`.  |


# Docker Hub

Las imágenes publicadas son: 

- **latest** Versión Original
- **dark** Versión con interfaz en modo oscuro.

# Repositorio en Docker Hub:
gonzalogrc2026/registro-mantenimiento-equipos

# Ejecución

- Descargar la imagen
  docker pull gonzalogrc2026/registro-mantenimiento-equipos:latest

- Ejecutar el contenedor
  docker run -d -p 5008:5008 --name mantenimiento gonzalogrc2026/registro-mantenimiento-equipos:latest

- Visualizar desde el navegador
  http://localhost:5008

# Funcionalidades

- Registrar mantenimientos.
- Editar registros.
- Eliminar registros.
- Consultar historial de mantenimientos.
- Calcular el costo total registrado.
- Desplegar mediante Docker. 
