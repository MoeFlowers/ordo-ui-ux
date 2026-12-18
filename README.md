# ordo-ui-ux

Skill para Claude que diseña, revisa y construye pantallas de apps móviles con el sistema de diseño de **Ordo**: pocos tokens, cuatro componentes base y una sola curva de animación, en claro y oscuro.

Funciona en Flutter, Jetpack Compose o maquetas HTML. Se activa sola cuando la tarea es diseñar o mejorar una pantalla móvil.

## Qué enseña

- **Color con significado.** El acento va solo en la acción principal y en lo activo. El rojo es solo para peligro confirmado y el ámbar para lo que hay que revisar. Una nota o un ajuste nunca va en rojo.
- **Forma fija.** Radio 18 en tarjetas, 12 en controles y 9 dentro del selector. Lleva sombra solo lo que flota.
- **Pantallas que responden una pregunta.** Lo que sobra se compacta en una fila plegable, se lleva a Ajustes o se esconde en un tooltip.
- **Selectores horizontales,** no opciones apiladas en vertical, con una línea que describe la opción elegida.
- **Datos legibles.** "Hoy · jueves 17 dic" y "16 ene 2027". Los teléfonos van formateados y con su país.
- **Estados que explican.** Cargando, error y vacío se ven distintos, y el vacío dice qué se revisó y cuándo.
- **Verificación.** Claro y oscuro, de 360 a 390 px, letra al 130 % y contraste de 4.5:1.

## Contenido

```
ordo-ui-ux/
  SKILL.md                       Reglas y forma de trabajar una propuesta
  references/tokens.md           Paletas, tipografía y espaciado (CSS, Flutter, Compose)
  references/componentes.md      Medidas y código de cada componente
  references/caso-atalaya.md     Cinco propuestas resueltas, explicadas
  assets/ejemplo-propuestas.html Las mismas propuestas con maquetas interactivas
```

Para ver el ejemplo, descarga `ordo-ui-ux/assets/ejemplo-propuestas.html` y ábrelo con doble clic. Funciona sin internet.

Atalaya es una app ficticia de protección contra fraude telefónico y alertas de sismo, creada para el ejemplo.

## Instalación

**Claude Code**

```bash
git clone https://github.com/MoeFlowers/ordo-ui-ux.git
cp -r ordo-ui-ux/ordo-ui-ux ~/.claude/skills/
```

En Windows, copia la carpeta `ordo-ui-ux/ordo-ui-ux` a `C:\Users\<usuario>\.claude\skills\`.

**Claude (web o escritorio):** comprime la carpeta `ordo-ui-ux/ordo-ui-ux` en un zip y súbelo en Configuración > Capacidades > Skills.

## Uso

> Rediseña la pantalla de ajustes de mi app con la skill ordo-ui-ux.

> Revisa esta captura y dime qué cambiarías.

## Cómo se probó

Se pidió a un agente rediseñar la misma pantalla, primero sin la skill y después con ella.

Sin la skill:
- dejó la barra de navegación estándar;
- mantuvo un ícono rojo en un ajuste;
- mezcló cuatro radios distintos;
- inventó comportamientos de la app;
- dejó una lista vacía sin explicación.

Con la skill aplicó las reglas y dejó como pregunta para el equipo lo que no sabía.

## Licencia

MIT
