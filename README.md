# Tier List Interactiva (100% Local y Offline)

Aplicación web ligera y autocontenida en un único archivo HTML para crear, personalizar y organizar **Tier Lists** con imágenes locales desde tu ordenador. Diseñada para funcionar tanto desde **GitHub Pages** como **100 % sin conexión a internet**, sin dependencias de compilación y **sin almacenar ningún dato o caché persistente** al recargar o cerrar el navegador.

🔗 **Demo en vivo (GitHub Pages):** [https://camilonunez141.github.io/tier-list-interactiva/](https://camilonunez141.github.io/tier-list-interactiva/)

---

## Características Principales

### 1. Carga Múltiple de Imágenes y Carpetas Locales
- **Arrastrar y soltar (Drag & Drop):** Arrastra imágenes individuales, múltiples archivos o carpetas completas directamente desde tu explorador de archivos hacia cualquier fila, a la bandeja inferior o sobre los botones de carga.
- **Selectores del sistema:** Botones dedicados **`+ Agregar Carpeta`** (con lectura recursiva de directorios) y **`+ Agregar Imágenes`** para seleccionar archivos locales desde el explorador.
- **Ordenamiento natural:** Las imágenes cargadas se ordenan automáticamente de forma alfanumérica por nombre de archivo (`1.png`, `2.png`, `10.png`...).
- **Soporte de transparencia real:** Las miniaturas muestran las imágenes íntegras (`object-fit: contain`) sobre fondo transparente, respetando la transparencia original de los archivos `.png`, `.webp`, `.svg` o `.gif`.

### 2. Organización Fluida y Expansión Automática
- **Reordenamiento libre:** Arrastra las miniaturas dentro de una misma fila para cambiar su orden o muévelas libremente entre distintas filas y la bandeja inferior.
- **Tamaño fijo sin encogimiento:** Cada miniatura mantiene siempre un tamaño fijo de `62px × 62px`. Al añadir muchas imágenes en una misma categoría, la fila y su bloque de color lateral crecen verticalmente de forma automática.
- **Título editable:** Haz clic sobre **`Tier List Name`** en la parte superior para personalizar el nombre de tu clasificación.

### 3. Gestión de Filas y Contadores en Tiempo Real
- **Filas configurables (`S` hasta `F`):** Incluye las 7 categorías clásicas por defecto (`S`, `A`, `B`, `C`, `D`, `E`, `F`). Con los botones **`- Fila`** y **`+ Fila`** puedes reducir el tablero hasta dejar como mínimo `S`, `A` y `B`, o volver a ampliarlo hasta la `F`.
- **Contadores dinámicos:** Muestra un contador global (**`Total`**) en la barra superior y un indicador numérico individual en el extremo derecho de cada fila, actualizándose al instante con cada movimiento.
- **Limpieza rápida:**
  - Botón **`×`** en la esquina superior derecha de cada miniatura para eliminarla individualmente.
  - Icono de **papelera** en cada fila y en la bandeja inferior para vaciar solo esa sección.
  - Botón **`Restaurar`** en la barra superior para limpiar todas las imágenes colocadas en las filas de una sola vez.

### 4. Modo Presentación / Candado Inteligente
- **Bloqueo total de edición:** Al hacer clic en el icono del **candado**, se bloquea el arrastre y la edición de texto, y se ocultan todos los botones de control, papeleras, contadores y la bandeja inferior vacía para lograr una vista limpia ideal para capturas de pantalla o transmisiones.
- **Desvanecimiento automático:** Una vez cerrado el candado, tras **2 segundos** de inactividad se desvanece suavemente durante **1 segundo** hasta volverse invisible. Al pasar el cursor por encima reaparece al instante, permaneciendo visible hasta que vuelves a alejar el puntero.

---

## Privacidad y Funcionamiento Offline

- **Procesamiento 100 % en el navegador:** Incluso al usarse desde GitHub Pages, las imágenes nunca se suben ni se envían a ningún servidor; se leen directamente desde tu dispositivo mediante `URL.createObjectURL()`.
- **Sin caché ni almacenamiento persistente:** No se utiliza `localStorage`, `sessionStorage`, `IndexedDB` ni cookies. Al cerrar la pestaña o recargar la página (`F5`), toda la memoria se libera automáticamente.
- **Cero conexión requerida:** Toda la interfaz, lógica e iconos vectoriales (`SVG`) están integrados dentro del mismo archivo HTML.

---

## Estructura del Proyecto

```text
.
├── index.html   # Aplicación completa (HTML + CSS + JavaScript)
└── README.md    # Documentación del proyecto
```

---

## Cómo Usarlo

### Opción 1: En línea mediante GitHub Pages
Accede directamente desde cualquier navegador a:
- **[https://camilonunez141.github.io/tier-list-interactiva/](https://camilonunez141.github.io/tier-list-interactiva/)**

### Opción 2: En local (100 % Offline)
1. Descarga o clona este repositorio en tu equipo:
   ```bash
   git clone https://github.com/camilonunez141/tier-list-interactiva.git
   ```
2. Abre el archivo **`index.html`** con doble clic en cualquier navegador moderno (Chrome, Firefox, Edge, Brave, Safari).
3. No requiere servidor local, instalación de paquetes ni conexión a internet.

---

## Tecnologías Utilizadas

- **HTML5** (Drag & Drop API, File API, `webkitdirectory`)
- **CSS3** (Flexbox, variables de estado, transiciones suaves)
- **JavaScript Vanilla (ES6+)** (manipulación eficiente del DOM mediante `DocumentFragment` y gestión de memoria con `ObjectURL`)
