# Checklist de Inspección — Laptop Usada

Herramienta web estática (100% del lado del cliente) diseñada para revisar laptops Windows usadas en persona, generar diagnósticos sin instalar programas y exportar un reporte en Markdown (`.md`) listo para que una IA evalúe la compra (**COMPRAR**, **NEGOCIAR** o **DESCARTAR**).

## ¿Qué incluye?

1. **Datos del anuncio (editables):** Permite registrar equipo, precio pedido (MXN), ubicación, vendedor, estado declarado de la batería y especificaciones anunciadas.
2. **Script de PowerShell integrado (sin instalar software):** Botón de copiado en un clic. Recopila datos de hardware en modo solo lectura y genera `diagnostico_laptop.txt` y `battery_report.html` en el Escritorio.
   - Modelo, fabricante y número de serie (`Service Tag` / BIOS).
   - Procesador, generación real, núcleos/hilos y frecuencia actual vs. máxima (para detectar estrangulamiento por cargador o BIOS).
   - Memoria RAM instalada, frecuencia, capacidad máxima y cantidad de slots (`MemoryDevices`).
   - Disco / SSD: tipo, interfaz, estado de salud (`HealthStatus`), temperatura y desgaste (`Wear`).
   - Estado de la batería y generación del reporte HTML nativo (`powercfg /batteryreport`).
   - Resolución real de pantalla y versión de Windows.
3. **Checklist de pruebas físicas:** Botones rápidos (`OK`, `Dudoso`, `Con fallo`) pensados para celular o escritorio: batería inflada/chasis, bisagras, pantalla (píxeles/manchas), touch, teclado y retroiluminación, puertos USB/audio/micrófono, firmeza del puerto de carga y `AC Adapter Type` en BIOS.
4. **Analizador local de `battery_report.html` con semáforo:** Procesa el archivo directamente en el navegador y muestra porcentaje real de vida, capacidad de diseño vs. actual, ciclos de carga y estimación histórica de duración:
   - **Verde (80% – 100%):** Óptima.
   - **Amarillo (60% – 79%):** Desgaste moderado (útil para negociar descuento).
   - **Rojo (< 60%):** Desgastada (considerar costo de reemplazo).
   - **Alerta de ciclos:** Avisa cuando la batería acumula **800 ciclos o más** o no se detectan valores válidos.
5. **Exportación para IA:** Descarga `reporte_inspeccion_laptop.md` (o copia el texto) con un prompt estructurado que integra los datos del anuncio, el checklist físico, el resumen de batería y la salida de PowerShell.

## Cómo usarla

1. Abre la página publicada en GitHub Pages desde tu celular o desde la laptop en revisión.
2. Llena o ajusta los **Datos del anuncio**.
3. En la laptop a revisar, abre **Windows PowerShell como administrador** (*clic derecho → Ejecutar como administrador*), pega el script copiado y presiona **Enter**.
   - *Nota:* Si se ejecuta sin permisos de administrador, el script maneja el error de forma limpia y solo omite la temperatura y el desgaste interno del SSD.
4. Completa las **Pruebas físicas** en persona.
5. Sube o pega el archivo `diagnostico_laptop.txt` generado en el Escritorio.
6. Sube el archivo `battery_report.html` (también en el Escritorio) para ver el semáforo de batería.
7. Haz clic en **Descargar reporte (.md)** o **Copiar reporte para IA** y pégalo en tu asistente de IA favorito para obtener el veredicto.

## Privacidad

Todo el procesamiento de archivos (`diagnostico_laptop.txt` y `battery_report.html`) ocurre **localmente en el navegador**. Ningún dato se envía a servidores externos ni se almacena.

## Publicación en GitHub Pages

1. Sube `index.html` a la raíz del repositorio.
2. Ve a **Settings → Pages → Build and deployment**.
3. Selecciona la rama `main`, carpeta `/ (root)` y guarda.
