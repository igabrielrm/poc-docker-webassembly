# Docker y WebAssembly: consulta comparativa

## 1. Docker

### ¿Qué es?

Docker es una plataforma para construir, distribuir y ejecutar aplicaciones dentro de **contenedores**. Un contenedor empaqueta una aplicación con sus dependencias y configuración para que se comporte de forma consistente en distintos entornos. Comparte el kernel del sistema operativo anfitrión; no es una máquina virtual completa.

Su propósito principal es facilitar la entrega reproducible de software y el aislamiento de procesos, tanto en equipos de desarrollo como en servidores.

### ¿Cómo funciona?

1. Se describe el entorno de la aplicación en un `Dockerfile`.
2. `docker build` transforma esas instrucciones en una imagen formada por capas reutilizables.
3. La imagen se guarda localmente o se publica en un registro.
4. Al ejecutar un contenedor, el runtime crea un proceso aislado a partir de la imagen.

En Linux, el aislamiento se apoya principalmente en *namespaces* (vista de procesos, red, montajes, etc.) y *cgroups* (límites y contabilidad de recursos). Docker Engine coordina el ciclo de vida; componentes como `containerd` y `runc` participan en la gestión y ejecución de contenedores.

**Frente a una máquina virtual:** una VM virtualiza hardware y ejecuta su propio sistema operativo invitado, por lo que suele requerir más memoria y tiempo de arranque. Un contenedor comparte el kernel del host y normalmente inicia con mayor rapidez y menor consumo. A cambio, el aislamiento y la compatibilidad dependen del kernel y la configuración del host; un contenedor no sustituye todas las garantías de una VM.

### ¿Dónde se puede usar?

- Desarrollo local reproducible y entornos de prueba.
- Empaquetado y despliegue de servicios web y APIs.
- Integración continua y ejecución aislada de trabajos.
- Microservicios y plataformas de orquestación como Kubernetes.
- Modernización y distribución de aplicaciones en infraestructura local o en la nube.

### ¿Quién lo implementa?

Docker y el formato de contenedores se utilizan ampliamente en equipos de desarrollo y plataformas de nube. Por ejemplo, **Amazon ECS** y **Google Kubernetes Engine** documentan el despliegue de imágenes de contenedor; empresas como **Shopify** han descrito públicamente el uso de contenedores en sus plataformas. Estos ejemplos ilustran usos de contenedores y no implican que todos ejecuten cada servicio con Docker Engine.

### ¿Quién lo creó?

Docker nació como un proyecto interno de **dotCloud**, empresa fundada por **Solomon Hykes**. Se presentó públicamente como proyecto de código abierto en **PyCon US el 15 de marzo de 2013**. La tecnología pasó a ser el foco de la compañía, que posteriormente adoptó el nombre Docker, Inc.; su desarrollo hoy incluye una comunidad y varios proyectos de código abierto.

## 2. WebAssembly (Wasm)

### ¿Qué es?

WebAssembly, abreviado **Wasm**, es un formato binario portable y un modelo de ejecución de bajo nivel basado en una máquina virtual de pila. Está diseñado para ejecutar código de forma eficiente y con aislamiento en navegadores y otros entornos compatibles.

No es un lenguaje de programación específico: lenguajes como C, C++, Rust y otros pueden compilarse a Wasm. También puede escribirse en su formato de texto legible, **WAT**, y convertirse a formato binario.

### ¿Cómo funciona?

1. Un compilador transforma el código fuente a un módulo Wasm (`.wasm`).
2. El runtime valida el módulo y lo compila o prepara para su ejecución.
3. El módulo opera dentro de un entorno aislado y accede a funciones externas mediante importaciones explícitas del anfitrión.
4. En un navegador, JavaScript puede cargar el módulo, compartir datos y llamar sus funciones.

Wasm define instrucciones, tipos y memoria lineal; no concede acceso directo e irrestricto al sistema operativo. Las capacidades disponibles dependen del anfitrión. Por ejemplo, en el navegador se usan APIs web; fuera del navegador, **WASI** ofrece interfaces estandarizadas en runtimes que las implementan.

**Frente a JavaScript tradicional:** JavaScript es un lenguaje dinámico integrado en los navegadores y suele ser la opción natural para manipular el DOM y las APIs web. Wasm proporciona un destino compacto para código compilado y puede ser conveniente para tareas intensivas o para reutilizar bibliotecas existentes. No es automáticamente más rápido: el resultado depende del algoritmo, el compilador, la comunicación con JavaScript y la carga del módulo. Ambos pueden trabajar juntos; Wasm no reemplaza JavaScript ni manipula el DOM directamente.

### ¿Dónde se puede usar?

- Módulos de navegador para edición multimedia, visualización, juegos y herramientas técnicas.
- Funciones de borde (*edge functions*) y extensiones ejecutadas en runtimes aislados.
- Plugins portables para aplicaciones que necesitan limitar las capacidades del código de terceros.
- Reutilización de bibliotecas nativas compiladas para Wasm.
- Ejecución de componentes portables en servidores, cuando el runtime y las interfaces del anfitrión son compatibles.

### ¿Quién lo implementa?

- **Cloudflare Workers** permite ejecutar módulos WebAssembly dentro de su plataforma.
- **Fastly Compute** ofrece un entorno de ejecución basado en WebAssembly para aplicaciones de borde.
- **Shopify Functions** permite implementar lógica de extensiones compilada a WebAssembly.
- En el navegador, los motores de Chrome, Firefox, Safari y Edge implementan WebAssembly.

Cada producto define sus propias APIs, límites y compatibilidad; Wasm por sí solo no proporciona servicios de red, archivos o navegador.

### ¿Quién lo creó?

WebAssembly fue diseñado colaborativamente por el **W3C WebAssembly Community Group**, con participación de organizaciones como Mozilla, Google, Microsoft y Apple. El grupo anunció el proyecto en **2015**; los navegadores publicaron implementaciones iniciales durante los años siguientes. El W3C publicó la primera recomendación estándar de WebAssembly en **diciembre de 2019**. Por tanto, no corresponde atribuir su creación a una sola empresa o persona.

## Comparación breve

| Aspecto | Docker | WebAssembly |
|---|---|---|
| **Propósito** | Empaquetar y ejecutar aplicaciones en contenedores | Ejecutar módulos portables compilados en un runtime |
| **Entorno de ejecución** | Proceso aislado que comparte el kernel del host | Máquina virtual de pila dentro de un navegador o runtime compatible |
| **Aislamiento** | Aislamiento de procesos y recursos mediante mecanismos del sistema operativo | Validación y sandbox del runtime; capacidades mediadas por el anfitrión |
| **Caso ideal** | Desplegar servicios y reproducir entornos completos de aplicación | Ejecutar componentes portables, especialmente en navegador o en runtimes Wasm |

## Referencias para ampliar

- Docker Docs, *What is Docker?*: https://docs.docker.com/get-started/docker-overview/
- Docker Docs, *Docker Engine*: https://docs.docker.com/engine/
- Docker, *Docker: An open platform for distributed applications* (2013): https://www.docker.com/blog/docker-at-pycon-us-2013/
- WebAssembly, portal oficial y documentación: https://webassembly.org/
- W3C, *WebAssembly Core Specification*: https://www.w3.org/TR/wasm-core-1/
- Cloudflare, *WebAssembly*: https://developers.cloudflare.com/workers/runtime-apis/webassembly/
- Fastly, *Compute*: https://www.fastly.com/products/edge-compute
- Shopify, *Shopify Functions*: https://shopify.dev/docs/api/functions
