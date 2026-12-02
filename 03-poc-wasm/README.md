# POC WebAssembly: Fibonacci en el navegador

## Ejecutar

Desde esta carpeta (`03-poc-wasm`), inicia un servidor local:

```powershell
python -m http.server 8000
```

Abre `http://localhost:8000` en el navegador y pulsa **Calcular y comparar**. Para cerrar el servidor, vuelve a la terminal y pulsa `Ctrl+C`.

## Qué explicar durante la demostración

- `modulo.wat` muestra instrucciones WebAssembly legibles: tipos `i32`, operaciones y una llamada recursiva.
- El navegador instancia el módulo a partir del arreglo de bytes incluido en `index.html`; no necesita Emscripten, Rust ni otro compilador.
- La misma función Fibonacci se ejecuta en Wasm y JavaScript, y se muestran sus resultados y tiempos.
- El ejemplo usa Fibonacci recursivo deliberadamente por ser fácil de reconocer; la medición depende del navegador y no demuestra que Wasm siempre sea más rápido.
- El límite de 35 evita entradas que hagan demasiado lenta la función recursiva. El servidor local también evita restricciones del navegador al abrir el archivo directamente.
