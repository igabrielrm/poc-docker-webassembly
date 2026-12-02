# POC Docker: servidor JSON mínimo

Requisitos: Docker instalado y disponible desde la terminal. Ejecuta los comandos de PowerShell desde esta carpeta (`02-poc-docker`).

## Demostración paso a paso

### 1. Construir la imagen

```powershell
docker build -t docker-wasm-poc .
```

Demuestra cómo el `Dockerfile` convierte el código y su entorno base en una imagen reutilizable.

La base Alpine mantiene pequeña la imagen en comparación con una distribución general.

La aplicación usa únicamente la biblioteca estándar de Python; no hay paquetes que instalar.

### 2. Crear y arrancar el contenedor

```powershell
docker run -d --name docker-wasm-demo -p 8080:8080 docker-wasm-poc
```

Demuestra que un contenedor se crea a partir de una imagen y puede ejecutarse en segundo plano.

La opción `-p` publica el puerto 8080 del contenedor en el puerto 8080 del equipo.

El nombre facilita identificarlo y detenerlo durante la presentación.

### 3. Consultar el servicio

```powershell
curl.exe http://localhost:8080
```

También puedes abrir `http://localhost:8080` en el navegador.

La respuesta JSON muestra el estado, la fecha y hora UTC y el hostname del contenedor.

Al ejecutarlo de nuevo, la hora cambia; el hostname permite distinguir el proceso del host local.

### 4. Detener y eliminar el contenedor

```powershell
docker stop docker-wasm-demo
docker rm docker-wasm-demo
```

`docker stop` detiene el proceso que atiende las solicitudes.

`docker rm` elimina el contenedor detenido, pero conserva la imagen construida.

Así se demuestra que el ciclo de vida del contenedor es independiente del de la imagen.
