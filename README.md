# Docker y WebAssembly: consulta comparativa y POCs

Proyecto académico que presenta conceptos fundamentales de Docker y WebAssembly, junto con dos pruebas de concepto ligeras y ejecutables localmente.

## Estructura

```text
.
├── 01-consulta-teorica/
│   └── consulta_docker_wasm.md
├── 02-poc-docker/
│   ├── app.py
│   ├── Dockerfile
│   └── README.md
├── 03-poc-wasm/
│   ├── index.html
│   ├── modulo.wat
│   └── README.md
├── informe_entrega.html
└── .gitignore
```

## Ejecutar la POC de Docker

Requiere Docker. En PowerShell, abre la carpeta `02-poc-docker`:

```powershell
cd 02-poc-docker
docker build -t docker-wasm-poc .
docker run -d --name docker-wasm-demo -p 8080:8080 docker-wasm-poc
curl.exe http://localhost:8080
```

La respuesta JSON incluye el estado, la fecha y hora UTC y el hostname del contenedor. Al terminar:

```powershell
docker stop docker-wasm-demo
docker rm docker-wasm-demo
```

## Ejecutar la POC de WebAssembly

Requiere Python 3 para servir los archivos estáticos. Desde PowerShell:

```powershell
cd 03-poc-wasm
python -m http.server 8000
```

Abre <http://localhost:8000> en el navegador, introduce un número de 0 a 35 y pulsa **Calcular y comparar**. La página instancia WebAssembly desde bytes incluidos en `index.html` y compara Fibonacci recursivo con JavaScript. Detén el servidor con `Ctrl+C`.

## Informe para PDF

Abre `informe_entrega.html` en un navegador y usa `Ctrl+P` → **Guardar como PDF**. Activa **Gráficos de fondo** para conservar el diseño. Las capturas son opcionales: en cada recuadro selecciona `evidencia-docker.png` o `evidencia-wasm.png`; la imagen elegida aparecerá en el informe y en la impresión.
