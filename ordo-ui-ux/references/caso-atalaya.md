# Caso resuelto: Atalaya

Atalaya es una app ficticia de protección contra fraude telefónico y alertas de sismo. Cinco propuestas sobre su primera versión. El archivo visual completo, con antes y después lado a lado, está en [../assets/ejemplo-propuestas.html](../assets/ejemplo-propuestas.html).

## 1. Inicio
**Antes:** "Esta semana" con tres cifras mezcladas (dos conteos y "11 min" de última revisión) y etiquetas de tres líneas. "Tu protección" en lista con Bloquear, Reportar, Licencia y Sismos, cada uno con fondo de color distinto (rojo, crema, menta). Barra de navegación estándar.
**Después:**
- Hero con escudo y "Protegido", y debajo una pastilla "Lista de fraude al día · hace 11 min".
- "Esta semana · 14 al 20 dic": tres conteos (revisadas, peligrosas, en tu lista) y una barra por día, los días futuros atenuados.
- Accesos (opción elegida): Bloquear fraude ancho con interruptor; Reportar llamada y Alertas de sismo en dos botones grandes debajo. Todos con ícono en tint y acento.
- Licencia sale de Inicio; engranaje arriba a la derecha.
- Barra flotante.
**Por qué la opción B y no una grilla de 3:** Bloquear es un interruptor y los otros abren pantallas; en una grilla igual se pierde su estado.

## 2. Llamadas
**Antes:** párrafo + tres chips con check que parecen filtros; "Hoy" sin fecha; hora sin día; números sin formato; extranjero como tres radios verticales con descripción (unos 330 px).
**Después:**
- Fila plegable "3 protecciones activas".
- "Hoy · jueves 17 dic".
- Filas con código de país (GB, US), número formateado ("+44 7700 900123"), "jue 17 dic · 10:20" y tag ámbar "Extranjero · Reino Unido", más la acción "Reportar".
- Bloqueo: interruptor + "Llamadas del extranjero" como selector Permitir / Avisar / Bloquear, con la línea descriptiva debajo y la regla del +58 en un tooltip (unos 120 px).

## 3. Licencia en Ajustes
**Antes:** pantalla "Cuenta" con "Licencia activa ✓" (check doble), fecha 16/01/2027, botón grande "Listo" que solo cierra, cerrar sesión y borrar cuenta.
**Después:**
- Ajustes con tarjeta de licencia: "Licencia activa · Quedan 30 días", válida hasta 16 ene 2027, dispositivo "Este teléfono", y la nota de un teléfono a la vez.
- Grupos "Protección" (identificador de llamadas activo, notificaciones) y "Cuenta" (privacidad, cerrar sesión), y "Borrar mi cuenta" en rojo al final.
- Sin "Listo".
- Vuelve a Inicio solo como aviso a los 7 días o menos.

## 4. Mensajes
**Antes:** botones en cápsula "Pegar" y "Analizar" del mismo peso; nota de privacidad al fondo.
**Después:**
- Campo con placeholder "Pega aquí el SMS, el WhatsApp o el enlace", con el chip "Pegar" y el contador dentro.
- "Analizar mensaje" a todo el ancho, deshabilitado sin texto.
- La privacidad va junto al botón.
- El interruptor se llama "Revisar SMS al llegar" y muestra su estado en palabras.

## 5. Alertas
**Antes:** zona en tarjeta y umbral como nota suelta con campana roja; "Recientes" vacío sin explicación.
**Después:**
- Una tarjeta con dos filas: zona y "Aviso a pantalla completa · desde magnitud 6, con sonido", cada una con "Cambiar".
- Campana en acento.
- "Recientes · últimos 7 días" con un vacío que explica, y estados distintos para cargando y error.

## Diagnóstico general que se repite en apps nuevas
1. El historial no dice si un evento fue peligroso.
2. Datos sin formato (teléfonos, fechas).
3. Chips de estado que parecen filtros.
4. El mismo ajuste duplicado en dos pestañas sin decir que es el mismo.
5. Resúmenes que mezclan tipos de dato.
6. Listas vacías sin explicación.
7. Cabeceras distintas en cada pestaña.
8. Botones en cápsula junto a tarjetas cuadradas.

Lo que sí funciona y se conserva: el estado general claro a primera vista y la copia de privacidad sencilla.
