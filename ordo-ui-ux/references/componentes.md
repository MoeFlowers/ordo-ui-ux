# Componentes

Medidas tomadas de `ordo_ui` (Flutter) y del ejemplo de Atalaya (HTML). `t` = tokens.

## Tarjeta
`surface`, borde 1 px `border`, radio 18, relleno 18 (filas de lista: 12 a 14). Sin sombra. Las filas dentro de una tarjeta se separan con borde superior de 1 px, no con espacio.

## Botón
| Variante | Fondo | Texto | Borde |
|---|---|---|---|
| primario | accent | onAccent | ninguno |
| secundario | surface2 | text | border |
| peligro | transparente | crit | crit al 55 % |

Radio 12, relleno 13 × 18, texto 14.5/700, ícono 18 con 8 de separación. Escala 0.96 al presionar (120 ms). Deshabilitado: opacidad 0.45. La acción principal de una pantalla ocupa todo el ancho.

Acción ligera dentro de una fila ("Reportar", "Cambiar"): botón de texto 13.5/700 color accent, sin fondo.

## Selector segmentado
Pista `surface3`, relleno 4, radio 12. Indicador `surface`, radio 9, sombra `0 2 8 negro 14-18 %`, se desliza 340 ms con `ordoEase`. Segmentos de igual ancho, texto 12 a 12.5/700: elegido `text`, resto `muted`. Debajo, una línea 12.5 `muted` que describe la opción elegida y cambia con ella (`aria-live="polite"` en web).

```dart
AnimatedPositioned(duration: const Duration(milliseconds: 340), curve: ordoEase,
  left: segW * selected, top: 0, bottom: 0, width: segW,
  child: Container(decoration: BoxDecoration(color: t.surface,
    borderRadius: BorderRadius.circular(9),
    boxShadow: [BoxShadow(color: Colors.black.withValues(alpha: .18), blurRadius: 8, offset: const Offset(0, 2))])))
```

## Barra de navegación flotante
Contenedor `surface`, borde `border`, radio 30 a 32, relleno 6, sombra `0 8 22 negro 10-12 %`, separada 12 a 14 de los bordes. Ítem: relleno 11 × 13, radio 24, ícono 20 a 21 `muted2`. Activo: fondo accent, ícono y etiqueta onAccent, etiqueta 13 a 13.5/700 que se revela por ancho y opacidad en 300 ms. El contenido de la pantalla deja 100 px libres abajo para que la barra no lo tape. Opcional: botón circular de 54 en accent a la derecha para "agregar".

## Interruptor
48 × 28 (Ordo: 44 × 24), pista `surface3` apagado y `accent` encendido, perilla blanca de 22 con sombra suave, 200 ms. Siempre con `role="switch"` / `Semantics(toggled:)` y su estado escrito al lado ("Encendido · se rechazan solas").

## Campo de texto
Etiqueta arriba 13/600 muted. Campo `surface2` o dentro de tarjeta, radio 12, relleno 14, texto 15/500, placeholder muted2. Foco: borde accent 1.5. Error: borde crit y mensaje 12/500 debajo. Si hay límite, contador "41 / 1000" abajo a la derecha.

## Ícono de acceso
Cuadro 40 (pequeño 34) radio 12 (10), fondo `tint`, ícono 18 a 20 en `accent`. Mismo color para todos los accesos de una pantalla; el color no distingue funciones, el ícono y la etiqueta sí.

## KPI / resumen
Eyebrow 11/600 mayúsculas +0.6 muted, cifra 24/800 tabular, pie 12 muted2. En fila de tres: columnas iguales separadas por borde de 1 px, etiqueta de una línea. El valor "bueno" (0 peligrosas) puede ir en accent.

## Tag
11/700, relleno 2 × 7, radio 7. Neutro: surface2 + muted. Revisar: warnTint + warn. Peligro: critTint + crit.

## Tooltip de información
Botón de 30 con ícono "info" muted junto al título del bloque. Al tocar abre una burbuja de 230 de ancho, fondo `text`, texto `bg` 12.5, radio 12, flecha arriba. Se cierra al tocar fuera. Web: `aria-expanded` + `role="tooltip"`.

## Fila de resumen plegable
Ancho completo, fondo tint, texto primaryInk 13/700, ícono de escudo, mini íconos de lo que resume y chevron que gira 90° al abrir. Al abrir: tarjeta con una fila por elemento (ícono, título 13.5/700, explicación 12 muted). Si un elemento falla, la fila pasa a warn y nombra el que falta.

## Diálogo
Radio 18, relleno 22, ícono 52 en círculo con accent o crit al 15 %, título 18/700, cuerpo 14 muted 1.5, botones en fila. Toast: radio 12, 2.6 s.

## Estados de lista
- Cargando: skeleton con la forma real de la fila (cuadro 34 radio 10, dos líneas 160 y 100, valor 54), filas separadas 10.
- Vacío: ícono en tint centrado, título 14.5/700, texto 12.5 muted con qué se revisó, cuándo y qué pasará.
- Error: misma forma que vacío con ícono warn y botón "Reintentar".
