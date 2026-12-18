---
name: ordo-ui-ux
description: Use when designing, redesigning, reviewing or building screens of a mobile app (Flutter, Jetpack Compose or an HTML mockup) that should follow the Ordo design system, or when a mobile screen feels crowded, inconsistent, hard to read, or uses colors and icons that confuse users. Also use for writing before/after UX proposals.
---

# Diseño UX/UI estilo Ordo

## Idea central

Una pantalla responde a una pregunta del usuario y la decisión que toma ahí. Todo lo demás se compacta, se mueve a Ajustes o se esconde hasta que lo pide. El estilo visual de Ordo es fijo y pequeño: pocos tokens, cuatro componentes base, una sola curva de animación.

## Recetas (cómo debe quedar cada cosa)

**Colores**
- Usa solo los tokens de [references/tokens.md](references/tokens.md). Toda pantalla existe en claro y oscuro.
- El acento va en la acción principal, el estado activo y los íconos de acceso. Nada más.
- Rojo (`crit`) = peligro real confirmado (fraude, sismo ocurrido, borrar cuenta). Ámbar (`warn`) = dato a revisar, no confirmado (número extranjero, licencia por vencer). Un ajuste o una nota informativa nunca es rojo ni ámbar.
- Contraste mínimo 4.5:1 en texto normal y 3:1 en texto de 24 px o más. Si un texto de acento sobre su tinte no llega, usa `primaryInk` (más oscuro); el botón conserva el acento.

**Forma**
- Solo tres radios: 18 tarjetas, 12 botones/campos/selectores, 9 indicador interno. La cápsula (radio total) solo en la barra de navegación y los interruptores.
- Tarjeta = `surface` + borde de 1 px `border`, sin sombra. Sombra solo en lo que flota: barra de navegación e indicador del selector.
- Íconos de un solo set de trazo (Lucide en web, Lucide/Material Symbols Rounded en móvil), en cuadro de 40 px radio 12 con fondo tinte. Nunca emojis.

**Estructura de pantalla**
- Solo Inicio lleva cabecera de color (hero). Las demás pestañas: título grande 30/800 sobre el fondo, igual en todas.
- Navegación: barra flotante tipo píldora de Ordo; la pestaña activa se rellena de acento y muestra su nombre, las otras solo ícono.
- Un ajuste de 2 a 4 opciones excluyentes = selector segmentado horizontal con indicador que se desliza, más una línea debajo que describe la opción elegida. Nunca radios en vertical con descripción por opción. Las etiquetas de los segmentos son cortas (máximo 10 caracteres: "4+", "5+", "6+") y la unidad va en el título del bloque ("Avisarme desde magnitud"); así caben con letra al 130 % sin encoger el texto.
- Explicaciones de reglas ("números que no empiezan por +58...") van en un tooltip con ícono de información, no en párrafo fijo.
- Varios estados del mismo tipo ("Identificador ✓ Aviso ✓ SMS ✓") = una fila resumen plegable ("3 protecciones activas"), no chips sueltos que parecen filtros.
- Cuentas, licencia, privacidad y cerrar sesión viven en Ajustes (engranaje arriba a la derecha de Inicio). Vuelven a Inicio solo como aviso cuando requieren acción (vence en 7 días o menos, vencida).
- Una pantalla de detalle se cierra con la flecha de volver; no añadas un botón "Listo" que solo cierra.

**Datos y texto**
- Toda fecha relativa lleva su fecha absoluta: "Hoy · jueves 17 dic". Cada evento: "jue 17 dic · 10:20". Fechas largas: "16 ene 2027", nunca "16/01/2027".
- Números de teléfono formateados por país con su código de 2 letras: "+1 202 555 0123 · US".
- Cifras de un resumen: solo conteos del mismo tipo, etiqueta de una línea. Un dato de otro tipo (hora de la última revisión) va aparte.
- Copia corta en español neutro, segunda persona, sin rayas largas. Vacíos como "N/D".
- No inventes comportamiento: si no sabes si algo se puede apagar o cuánto tarda, no lo afirmes en la copia; márcalo como pregunta para el equipo.

**Estados**
Cada lista tiene tres estados distintos: cargando (skeleton con la forma real), error ("No pudimos revisar. Reintentar") y vacío que explica: qué se revisó, cuándo y qué pasará ("Revisado hoy a las 11:44. Si hay uno, te avisamos aunque la app esté cerrada.").

**Movimiento**
Curva `cubic-bezier(.22, 1, .36, 1)` (`ordoEase`), 200 a 340 ms. Botones escalan a 0.96 al presionar. Nada se anima en bucle. Respeta "reducir movimiento".

## Cómo trabajar una propuesta

1. Captura la pantalla actual y lista sus elementos de arriba a abajo.
2. Para cada elemento: ¿responde a la pregunta de la pantalla? Si no, compáctalo, muévelo o escóndelo (recetas de arriba).
3. Entrega antes y después, lado a lado, con una lista numerada "Qué cambia" de una línea por cambio con su porqué. Formato de referencia: [assets/ejemplo-propuestas.html](assets/ejemplo-propuestas.html).
4. Verifica: claro y oscuro, ancho 360 a 390 px y tamaño de letra al 130 %, contraste de cada texto, ningún texto cortado ni desborde, y que la barra flotante no tape el final del contenido (deja 100 px abajo).

## Referencias

- [references/tokens.md](references/tokens.md): paletas de Ordo y de Atalaya, tipografía, espaciado; en CSS, Flutter y Compose.
- [references/componentes.md](references/componentes.md): medidas y código de tarjeta, botón, selector, barra, interruptor, campo, KPI, tooltip y estados.
- [references/caso-atalaya.md](references/caso-atalaya.md): cinco propuestas aplicadas a Atalaya, una app ficticia antifraude, como ejemplos resueltos.

## Errores comunes

| Error | Corrección |
|---|---|
| Barra de navegación estándar de Material | Barra flotante de Ordo |
| Ícono rojo en un ajuste o nota | Ícono en acento sobre tinte; rojo solo para peligro |
| Radios 14, 20, 999 mezclados | 18 / 12 / 9 |
| Cabecera de color en todas las pestañas | Solo en Inicio |
| Opciones con descripción en cada segmento | Etiqueta corta en el segmento, una línea debajo para la elegida |
| "Hoy" sin fecha, hora sin día | Fecha absoluta siempre |
| Vacío genérico "Sin datos" | Qué, cuándo y qué pasará |
| Copia que promete algo no confirmado | Pregunta al equipo antes de escribirlo |
| No medir contraste | Medirlo en ambos temas |
