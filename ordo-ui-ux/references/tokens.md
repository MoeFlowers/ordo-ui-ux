# Tokens

Los mismos nombres en todas las plataformas. Cambiar de marca = cambiar la tabla de color; forma, tipo y movimiento no cambian.

## Color

| Token | Uso |
|---|---|
| `bg` | Lienzo de la pantalla |
| `surface` | Tarjetas, barra flotante |
| `surface2` | Botón secundario, ícono neutro, hover |
| `surface3` | Pista del selector y del interruptor apagado |
| `border` | Borde de tarjeta y separadores |
| `text` / `muted` / `muted2` | Texto principal / secundario / pie y placeholder |
| `accent` | Acción principal, activo, interruptor encendido |
| `primaryInk` | Texto de acento sobre `tint` (si `accent` no llega a 4.5:1) |
| `tint` | Fondo de íconos de acceso y de la fila de protecciones |
| `hero` / `onHero` | Cabecera de Inicio y su texto (solo marcas que la usan) |
| `good` / `warn` / `crit` | Bien / revisar / peligro, cada uno con su `*Tint` de fondo |

### Ordo (marca propia)

| Token | Crema (claro) | Pino nocturno (oscuro) |
|---|---|---|
| bg | #F2F0EB | #0E1512 |
| surface | #FAF8F2 | #15211D |
| surface2 | #EFECE3 | #1C2A25 |
| surface3 | #E6E2D6 | #24332C |
| border | #E5E1D5 | #29382F |
| text | #1B2A26 | #EDEFE8 |
| muted | #5F6B64 | #93A099 |
| muted2 | #98A099 | #61706A |

En Ordo, `muted2` no llega a 4.5:1: úsalo solo en íconos y separadores; para texto pequeño usa `muted`.
| accent | #004741 | #2F9A89 |
| good | #2F7D5B | #4FB488 |
| warn | #C2872B | #D5A24A |
| crit | #C1483D | #E0655A |

Ordo también trae dos temas neutros: Claro (bg #F4F5F7, surface #FFFFFF, accent #2563EB) y Oscuro (bg #0D0F12, surface #16191E, accent #4C8DFF).

### Atalaya (ejemplo de marca verde)

Paleta de una app ficticia, para mostrar cómo se adapta el sistema a otra marca. Ambos temas verificados a 4.5:1.

| Token | Claro | Oscuro |
|---|---|---|
| bg | #F2F5F4 | #0B1412 |
| surface | #FFFFFF | #13201C |
| surface2 | #EFF2F1 | #1A2925 |
| surface3 | #E4EAE7 | #23342F |
| border | #E1E7E4 | #24352F |
| text | #13231F | #E6EEEB |
| muted | #55625E | #A0B0AA |
| muted2 | #66726E | #8A9B94 |
| accent | #0E7C66 | #3CB398 |
| primaryInk | #0A6A57 | #3CB398 |
| onAccent | #FFFFFF | #04140F |
| tint | #E0F1EC | #183A32 |
| hero / onHero | #0B4E41 / #E4F4EE | #0E3B32 / #DFF3EC |
| crit / critTint | #C4313B / #F8E6E7 | #EF7077 / #3B1C20 |
| warn / warnTint | #93600F / #F6EFE1 | #E3A94F / #3A2D16 |

## Tipografía

Plus Jakarta Sans (Google Fonts). Números con `tabular-nums` (`FontFeature.tabularFigures()`).

| Rol | Tamaño / peso | Interlineado / tracking |
|---|---|---|
| Estado del hero ("Protegido") | 32 / 800 | 1.0, -0.03em |
| Título de pestaña | 30 / 800 | 1.1, -0.03em |
| Sección | 16 / 800 | -0.01em |
| Cifra KPI | 24 / 800 | -0.5 |
| Título de fila | 14.5 / 700 | |
| Cuerpo | 14 / 400 | 1.45 |
| Secundario | 12.5 / 400, color muted | |
| Botón | 14.5 / 700 | |
| Eyebrow KPI | 11 / 600 mayúsculas | +0.6 |
| Etiqueta (tag) | 11 / 700 | |

## Espaciado y forma

Escala: 4, 6, 8, 10, 12, 14, 16, 18, 20, 24. Margen lateral 16. Relleno de tarjeta 14 a 18. Entre secciones 20. Objetivo táctil mínimo 44.

Radios: tarjeta 18, botón/campo/selector/ícono 12, ícono pequeño 10, indicador interno 9, tag 7. Píldora solo en barra e interruptor.

Movimiento: `cubic-bezier(.22, 1, .36, 1)`; 120 ms presión, 200 ms interruptor, 300 ms barra, 340 ms selector.

## CSS

```css
:root {
  --bg:#F2F5F4; --surface:#FFFFFF; --surface2:#EFF2F1; --surface3:#E4EAE7; --border:#E1E7E4;
  --text:#13231F; --muted:#55625E; --muted2:#66726E;
  --accent:#0E7C66; --primary-ink:#0A6A57; --on-accent:#FFFFFF; --tint:#E0F1EC;
  --hero:#0B4E41; --on-hero:#E4F4EE;
  --crit:#C4313B; --crit-tint:#F8E6E7; --warn:#93600F; --warn-tint:#F6EFE1;
  --radius:18px; --radius-sm:12px; --ease:cubic-bezier(.22,1,.36,1);
  --font:"Plus Jakarta Sans", system-ui, sans-serif;
}
[data-theme="dark"] {
  --bg:#0B1412; --surface:#13201C; --surface2:#1A2925; --surface3:#23342F; --border:#24352F;
  --text:#E6EEEB; --muted:#A0B0AA; --muted2:#8A9B94;
  --accent:#3CB398; --primary-ink:#3CB398; --on-accent:#04140F; --tint:#183A32;
  --hero:#0E3B32; --on-hero:#DFF3EC;
  --crit:#EF7077; --crit-tint:#3B1C20; --warn:#E3A94F; --warn-tint:#3A2D16;
}
```

## Flutter (como en `ordo_ui`)

```dart
const Cubic ordoEase = Cubic(0.22, 1, 0.36, 1);

@immutable
class AppTokens extends ThemeExtension<AppTokens> {
  final Color bg, surface, surface2, surface3, border, text, muted, muted2;
  final Color accent, primaryInk, onAccent, tint, hero, onHero;
  final Color crit, critTint, warn, warnTint;
  final double radius = 18, radiusSm = 12;
  const AppTokens({required this.bg, required this.surface, required this.surface2,
    required this.surface3, required this.border, required this.text, required this.muted,
    required this.muted2, required this.accent, required this.primaryInk, required this.onAccent,
    required this.tint, required this.hero, required this.onHero, required this.crit,
    required this.critTint, required this.warn, required this.warnTint});

  static const light = AppTokens(bg: Color(0xFFF2F5F4), surface: Color(0xFFFFFFFF),
    surface2: Color(0xFFEFF2F1), surface3: Color(0xFFE4EAE7), border: Color(0xFFE1E7E4),
    text: Color(0xFF13231F), muted: Color(0xFF55625E), muted2: Color(0xFF66726E),
    accent: Color(0xFF0E7C66), primaryInk: Color(0xFF0A6A57), onAccent: Color(0xFFFFFFFF),
    tint: Color(0xFFE0F1EC), hero: Color(0xFF0B4E41), onHero: Color(0xFFE4F4EE),
    crit: Color(0xFFC4313B), critTint: Color(0xFFF8E6E7), warn: Color(0xFF93600F),
    warnTint: Color(0xFFF6EFE1));
  // dark: mismos campos con la columna Oscuro.

  // copyWith y lerp: Color.lerp campo por campo (ver ordo_ui/lib/src/tokens.dart).
  @override AppTokens copyWith() => this;
  @override AppTokens lerp(ThemeExtension<AppTokens>? o, double t) => this;
}

extension AppTokensX on BuildContext {
  AppTokens get tokens => Theme.of(this).extension<AppTokens>()!;
}
// ThemeData(useMaterial3: true, scaffoldBackgroundColor: t.bg,
//   textTheme: GoogleFonts.plusJakartaSansTextTheme(), extensions: [t])
```

## Jetpack Compose

```kotlin
@Immutable data class AppTokens(
  val bg: Color, val surface: Color, val surface2: Color, val surface3: Color, val border: Color,
  val text: Color, val muted: Color, val muted2: Color, val accent: Color, val primaryInk: Color,
  val onAccent: Color, val tint: Color, val hero: Color, val onHero: Color,
  val crit: Color, val critTint: Color, val warn: Color, val warnTint: Color,
)
val LightTokens = AppTokens(Color(0xFFF2F5F4), Color(0xFFFFFFFF), Color(0xFFEFF2F1), Color(0xFFE4EAE7),
  Color(0xFFE1E7E4), Color(0xFF13231F), Color(0xFF55625E), Color(0xFF66726E), Color(0xFF0E7C66),
  Color(0xFF0A6A57), Color(0xFFFFFFFF), Color(0xFFE0F1EC), Color(0xFF0B4E41), Color(0xFFE4F4EE),
  Color(0xFFC4313B), Color(0xFFF8E6E7), Color(0xFF93600F), Color(0xFFF6EFE1))
val LocalTokens = staticCompositionLocalOf { LightTokens }
val OrdoEase = CubicBezierEasing(0.22f, 1f, 0.36f, 1f)
object Radii { val card = 18.dp; val control = 12.dp; val inner = 9.dp }
```
