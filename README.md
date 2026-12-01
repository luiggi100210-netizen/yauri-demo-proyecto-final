# Yauri: demo académica

Prototipo local para demostrar la gestión de entregas, cobros y bidones retornables con un asistente de consulta por reglas.

## Tecnología y ejecución

Desarrollado en HTML, CSS y JavaScript. Se ejecuta en el navegador abriendo `index.html`, con `core.js` en la misma carpeta. No requiere Java, NetBeans, servidor ni instalación para la demostración. El código puede editarse con un editor compatible con tecnologías web.

1. Descargar el repositorio con Code > Download ZIP.
2. Descomprimir la carpeta.
3. Abrir `index.html`.
4. Consultar `LEEME.txt` para la secuencia de exposición.

## Pruebas

Con Node.js instalado: `node test.js`. Los resultados de los 15 casos definidos están en `resultados_pruebas.txt`.

## Alcance

Datos ficticios y pedidos precargados. Registra entregas, cobros y devoluciones. Consulta pendientes, ventas y cobros del día seleccionado y saldo acumulado de envases. Guarda datos en el navegador y permite exportarlos a JSON.

Sin autenticación, servidor, cuentas reales ni integración con WhatsApp. El asistente usa reglas, no IA generativa. El piloto empresarial y la medición de mejoras reales están pendientes. No cargar datos personales ni comerciales reales.

Proyecto académico de Innovación y Transformación Digital. Luiggi Remy Aragón Aparicio.
