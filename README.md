# XPorte

**Haz deporte. Conoce gente. Suma XP.**

XPorte es una aplicación para que las personas hagan deporte y conozcan a otras mientras lo practican. Muchas personas quieren hacer deporte pero no tienen con quién o no encuentran gente de su nivel cerca. La app las pone en contacto a través de **quedadas** deportivas, y cada vez que alguien participa en una quedada gana **puntos XP** (de ahí el nombre: XP + deporte).

Proyecto de la asignatura *Bases del método científico y de tecnologías en actividad física y deporte*, Facultad de Ciencias del Deporte y la Educación Física (CAFyD), Universidade da Coruña.

## Pantallas

- **Registro**: alta de usuario con nombre, correo, fecha de nacimiento, ciudad, foto de perfil (opcional) y deportes que practica. No se piden DNI ni teléfono: solo los datos imprescindibles (minimización de datos, RGPD).
- **Inicio**: puntos XP y nivel con su historial desplegable, próximas quedadas, quedadas recomendadas y resumen por deporte.
- **Quedadas**: explorar, apuntarse, crear y organizar quedadas, con material necesario.
- **Detalle de la quedada**: dos pestañas, *Info* (criterios, material, participantes, valoraciones) y *Chat del grupo* (organizador + participantes).
- **Perfil**: datos del usuario, sus deportes (solo los que practica, en orden alfabético; el resto aparece al pulsar *Añadir deporte*), valoración media como organizador/a e historial de XP.

### Pantallas autosuficientes

Cada pantalla permite terminar la tarea sin ir a otra:

- Te apuntas desde la propia tarjeta de la quedada (botón *Apuntarme*), en Inicio o en Explorar.
- El chat está dentro del detalle de la quedada: lees la información y hablas con el grupo en la misma ventana.
- La pestaña *Chats* reúne todos tus grupos; al tocar uno se abre la quedada en su pestaña de chat, y desde ahí pasas a *Info* sin cambiar de pantalla. Los mensajes nuevos también se avisan en la tarjeta de cada quedada.
- El historial de XP se despliega desde la tarjeta de puntos del Inicio.

## Reglas principales

- Cada quedada tiene **un único organizador**; un usuario puede organizar unas quedadas y participar en otras.
- Cada quedada tiene un **mínimo de personas** (por defecto 2, organizador incluido) que elige quien la organiza. Si no se realiza, nadie gana puntos.
- Al crear una quedada es **obligatorio** indicar sus criterios, para que quien se apunte sepa a qué se enfrenta:
  - nivel mínimo (Principiante, Intermedio o Avanzado; la app explica qué significa cada uno),
  - intensidad (baja, moderada o alta),
  - requisitos para apuntarse,
  - contenido de la sesión: calentamiento, parte principal y vuelta a la calma.
- **Valoración obligatoria antes de finalizar**: cuando la quedada termina (fecha + hora + duración), cada participante tiene que valorar de **1 a 5 estrellas** cómo se organizó. La app se lo recuerda al entrar, en el Inicio, en la tarjeta y en el detalle, pero no le bloquea.
- **Quien organiza solo puede finalizar cuando han valorado todos.** Mientras tanto ve quién falta por valorar.
- Al finalizar se reparten los XP: **+50 XP** por participar y **+80 XP** por organizar.
- **Puntos extra por buena organización**: al finalizar, cada valoración de 4 o 5 estrellas suma **+10 XP** a quien organizó (máximo +30 XP por quedada). Lo calcula la propia base de datos.

## Cómo probarla

Abre `index.html` en un navegador (mejor en el móvil o con la ventana estrecha). Puedes registrarte o entrar con la cuenta de ejemplo.

## Estructura

```
index.html                      → la aplicación completa (HTML, CSS y JavaScript)
diagrama-entidad-relacion.png   → diagrama entidad-relación (imagen)
diagrama-entidad-relacion.svg   → el mismo diagrama en vectorial, para ampliarlo sin perder calidad
```

Los datos se guardan en una base de datos PostgreSQL en Supabase.


## Modelo de datos

![Diagrama entidad-relación de XPorte](diagrama-entidad-relacion.png)

En naranja, lo que se ha añadido con las correcciones.

**Entidades:** USUARIO, DEPORTE, QUEDADA, MENSAJERÍA y PUNTUACIÓN.

**Relaciones:**

| Relación | Entre | Cardinalidad | Atributos propios |
|---|---|---|---|
| *practica* | USUARIO – DEPORTE | N:M | |
| *organiza* | USUARIO – QUEDADA | 1:N | |
| *se apunta* | USUARIO – QUEDADA | N:M | estado, material |
| *valora* (nueva) | USUARIO – QUEDADA | N:M | estrellas (de 1 a 5), fecha |
| *es de* | DEPORTE – QUEDADA | 1:N | |
| *contiene* | QUEDADA – MENSAJERÍA | 1:N | |
| *escribe* | USUARIO – MENSAJERÍA | 1:N | |
| *genera* | QUEDADA – PUNTUACIÓN | 1:N | |
| *gana* | USUARIO – PUNTUACIÓN | 1:N | |

**Atributos nuevos:**

- **QUEDADA**: `intensidad`, `requisitos`, `calentamiento`, `parte_principal`, `vuelta_calma`.
- **PUNTUACIÓN**: `tipo` (`base` = por participar u organizar; `extra` = por buena organización).
- **valora**: `estrellas` (de 1 a 5, ambos incluidos) y `fecha`. En la base de datos es la tabla `valoracion`, con clave primaria (`id_usuario`, `id_quedada`): cada persona valora una sola vez cada quedada.

**Reglas que controla la base de datos:**

- Solo se pueden valorar quedadas ya terminadas y todavía sin finalizar, y solo quien participó en ellas.
- No se puede finalizar una quedada si algún participante no la ha valorado.
- Al finalizar, se suman +10 XP extra a quien organizó por cada valoración de 4 o 5 estrellas, hasta un máximo de +30 por quedada.
