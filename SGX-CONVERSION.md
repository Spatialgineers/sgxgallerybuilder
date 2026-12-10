# SGX Gallery Builder (Infinite Borikua) - SGX.Showcase

## Qué hace esta app

"SGX Gallery Builder" construye la galería virtual 360 "Infinite Borikua": una sala paramétrica en Three.js con 14 marcos de obra en tres paredes temáticas (Patrones, Conceptos y Créditos), navegable por botones, por parallax con el ratón o por tracking facial con MediaPipe FaceMesh (la cámara sigue la nariz del visitante).

Sus funciones principales, según su código:

- Panel del arquitecto (lil-gui): inyectar imágenes por URL o desde archivo local en cualquier marco, cambiar el estilo de los marcos (Neon Glow, Industrial Blue, Minimalist White, Dark Matter), redimensionar la sala (ancho, alto, profundidad y textura de paredes) y ajustar la física del tracking (amplitud, inercia, inversión, modo Portal o Espejo).
- Las paredes usan texturas de patrones de la comunidad con repetición corregida (sin efecto espejo) y rejillas de suelo en azul y de techo en amarillo que se pueden mostrar u ocultar.
- Exportación de la galería: clona el DOM, limpia la UI de personalización, inyecta la configuración y las URLs de los marcos, y descarga un HTML autónomo que entra directo en modo manual.

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `4b08b5e4`.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`) en el head, antes del CSS propio de la app, con la importación oficial de fuentes (Orbitron, Chakra Petch, Exo 2, Share Tech Mono). Sin bloques `@theme` de Tailwind v4 (esta app no usa Tailwind).
- **Variables propias al sistema:** su `--sgx-copper` de `#B87333` a `#B87000` (cobre oficial) y su `--glass` de `rgba(20, 20, 20, 0.75)` a `rgba(26, 26, 26, 0.75)` (metal oscuro).
- **Panel propio oficializado:** su `.sgx-panel` (nombre en colisión con el oficial, se conservó la suya) perdió el radio de 8px y ganó el corte de 45 grados de 15px; su título pasó de `#fff` a `var(--SGX_Cream)` con `var(--font-display)`.
- **Botones migrados en valores:** el principal (`.sgx-btn` propia) perdió el radio y ganó el corte de 10px y `var(--font-hud)`, con hover a crema; el secundario pasó de `#aaa`/`#444` a `#A3A3A3`/`#333333` sin radio; los de navegación pasaron a fondo metal translúcido, texto `#A3A3A3`, corte de 8px y `var(--font-hud)`.
- **HUD propio y lil-gui:** el HUD de tracking pasó a fondo metal al 80% y texto `#A3A3A3`, y ganó la clase oficial `sgx-readout`; las variables del lil-gui pasaron a la escala oficial (texto crema, títulos en metal oscuro).
- **Courier New eliminado:** el cuerpo usa `var(--font-mono)`; las etiquetas de los marcos en canvas usan Share Tech Mono y los títulos de pared Orbitron (ver tabla de JS).
- **Encabezado HUD del MCP integrado** en el panel de arranque: índice `02` en mono, LED oficial con el color del pilar Showcase (#00DDFF) y `SGX.Showcase // Gallery Builder` en Chakra Petch.
- **Identidad:** título `SGX.Showcase // SGX Gallery Builder`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica de la galería, el tracking y el exportador no se modificaron (ver los únicos cambios de JavaScript, abajo).

## Cambios en JavaScript (solo valores visuales)

| Línea | Antes | Después |
|---|---|---|
| Niebla de la escena (FogExp2) | `0x020202` | `0x050505` (negro base) |
| Luz principal (SpotLight) | `0xffffff` | `0xFFF9E2` (crema oficial) |
| Rejillas de suelo y techo, color de línea | `0x111111` (x2) | `0x1A1A1A` (metal oscuro) |
| Fondo de las etiquetas de marco (canvas) | `rgba(10, 10, 10, 0.85)` | `rgba(26, 26, 26, 0.85)` |
| Fuente de las etiquetas (canvas) | Courier New | Share Tech Mono |
| Fuente y color de los títulos de pared (canvas) | Courier New / `#FFFFFF` | Orbitron / `#FFF9E2` |
| Lienzo vacío de cada marco | `0x222222` | `0x1A1A1A` |
| Estilo de marco "Minimalist White" / "Dark Matter" | `0xffffff` / `0x444444` | `0xFFF9E2` / `0x333333` |

El resto del script quedó byte a byte idéntico al original (geometría de la sala, gestión de marcos, MediaPipe, parallax y exportación intactos), verificado con diff del bloque script y `node --check` sobre el módulo.

## Qué quedó sin migrar

- Las texturas de patrones y las obras de los marcos son el contenido de la galería y no se tocaron; el tinte `0x777777` de las paredes se conservó porque regula cómo se ven esas texturas.
- La luz ambiental se quedó en blanco neutro a propósito (ilumina las obras con sus materiales y texturas propias), el mismo criterio que en los pilotos.
- El botón principal no se envolvió en `sgx-glow`: es un botón de ancho completo dentro del panel y el envoltorio alteraría su ancho; su fondo ya es el amarillo oficial.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
