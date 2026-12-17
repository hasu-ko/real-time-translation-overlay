# Overlay de Traducción en Tiempo Real para Videojuegos

Aplicación de escritorio externa y no intrusiva diseñada para traducir en tiempo real videojuegos en japonés, coreano y otros idiomas, sin modificar los archivos del juego ni interferir con sistemas *anti-cheat*.

---

## 1. Principio Fundamental: Arquitectura 100% Externa
Para garantizar compatibilidad total y cero riesgo de bloqueos, la aplicación nunca inyecta código en el proceso del juego ni lee su memoria. En su lugar:
1. Lee únicamente los píxeles que Windows ya envía al monitor.
2. Procesa el texto de forma local y con baja latencia.
3. Dibuja la traducción en una ventana flotante transparente (*click-through*) sobre el juego.

> **Requisito para el usuario:** El juego debe ejecutarse en modo **Ventana sin bordes (*Borderless Windowed*)** o **Ventana**, ya que el modo pantalla completa exclusiva bloquea overlays externos en Windows.

---

## 2. Arquitectura del Pipeline (Objetivo: < 150–300 ms)

1. **Captura de Pantalla de Baja Latencia (`Windows Graphics Capture API` / `DXGI`):**
   * Copia únicamente la región seleccionada directo desde la memoria de video con impacto mínimo en los FPS.
2. **Detector de Cambios (*Diff Engine*):**
   * Compara un hash perceptual o diferencia de píxeles contra el cuadro anterior cada ~150–200 ms.
   * Si el texto no cambió, se omite el OCR y la traducción (ahorra ~90% de cómputo).
3. **OCR Local Especializado:**
   * Soporta texto horizontal y vertical (esencial para japonés).
   * Extrae tanto las cadenas de texto como sus coordenadas exactas (*bounding boxes*).
4. **Caché + Traducción y Análisis Morfológico (NLP):**
   * Consulta primero una caché local en memoria/SQLite (respuesta < 1 ms para menús o diálogos repetidos).
   * Traduce la oración completa y opcionalmente desglosa palabras, lecturas (furigana/romanización) y definiciones.
5. **Overlay Transparente (*Click-Through*):**
   * Ventana sin bordes, *Always on Top*, configurada con `WS_EX_TRANSPARENT` en Windows para que los clics pasen directo al juego sin perder el foco.

---

## 3. Stack Tecnológico Recomendado

| Capa | Tecnología | Justificación |
| :--- | :--- | :--- |
| **App y Overlay UI** | **Tauri (Rust + React/TypeScript)** o **PySide6 (Prototipo)** | Tauri ofrece mínimo consumo de RAM y acceso directo a las APIs de Windows en Rust para captura y *click-through*. |
| **Motor de Inferencia** | **ONNX Runtime + DirectML** | Aceleración por GPU en Windows compatible con AMD, NVIDIA e Intel sin depender de CUDA. |
| **Modelos OCR** | **PaddleOCR** / **MangaOCR** | PaddleOCR es veloz y multilingüe (JP/KR/ZH); MangaOCR destaca en fuentes estilizadas de juegos japoneses. |
| **Traducción y NLP** | **NLLB-200 / LLM local ligero** + **SudachiPy / MeCab / Kiwi** | Traducción fluida de oraciones junto con diccionarios offline (JMdict, Kengdic) para consultas palabra por palabra. |
| **Base de Datos Local** | **SQLite** | Caché de traducciones, historial de diálogos y lista de vocabulario del usuario sin necesidad de servidor. |

---

## 4. Experiencia de Usuario (UX)
La interfaz oculta la complejidad técnica detrás de **3 modos intuitivos**:

* **Modo Caja de Subtítulos:** El usuario dibuja un rectángulo una vez sobre la caja de diálogo del juego. La app monitorea esa zona y muestra la traducción en una barra limpia y ajustable.
* **Modo Lupa / Cursor:** Al mantener presionada una tecla (ej. `Alt`), la app lee el área alrededor del puntero y muestra un *tooltip* flotante (ideal para inventarios, ítems y habilidades).
* **Modo Congelar y Explorar:** Con un atajo global (ej. `Ctrl + Shift + Space`), el overlay pausa el *click-through* para permitir pasar el mouse sobre palabras individuales, ver su desglose gramatical/lectura y guardarlas para estudiar.

---

## 5. Hoja de Ruta (Roadmap)

### Fase 1: MVP — Captura, OCR y Overlay (Semanas 1–2)
- [ ] Crear ventana flotante transparente (*Always on Top* + *Click-Through*) con atajo global para alternar edición/juego.
- [ ] Implementar selector visual de región en pantalla.
- [ ] Conectar captura de región a **PaddleOCR** (vía ONNX Runtime) y mostrar el texto detectado en el overlay.

### Fase 2: Traducción Fluida y Rendimiento (Semanas 3–4)
- [ ] Implementar el **Detector de Cambios** para evitar reprocesar frames estáticos.
- [ ] Integrar motor de traducción (local o API configurable) con caché en **SQLite**.
- [ ] Añadir controles de personalización del overlay (opacidad, tamaño de fuente, mostrar texto original + traducción).

### Fase 3: Inmersión Palabra por Palabra (Semanas 5–6)
- [ ] Integrar tokenizadores locales (MeCab/SudachiPy para japonés, Kiwi para coreano) y diccionarios offline.
- [ ] Desarrollar el **Modo Lupa** al cursor.
- [ ] Desarrollar el **Modo Congelar** para inspección interactiva y guardado de vocabulario.

### Fase 4: Audio y Empaquetado (Semanas 7+)
- [ ] Captura de audio del sistema (*WASAPI Loopback*) + transcripción/traducción con **Whisper** para diálogos sin subtítulos.
- [ ] Crear instalador ligero con descarga de modelos de idioma bajo demanda.