# XPorte

**Haz deporte. Conoce gente. Suma XP.**

XPorte es una aplicación para que las personas hagan deporte y conozcan a otras mientras lo practican. Muchas personas quieren hacer deporte pero no tienen con quién o no encuentran gente de su nivel cerca. La app las pone en contacto a través de **quedadas** deportivas, y cada vez que alguien participa en una quedada gana **puntos XP** (de ahí el nombre: XP + deporte).

Proyecto de la asignatura *Bases del método científico y de tecnologías en actividad física y deporte*, Facultad de Ciencias del Deporte y la Educación Física (CAFyD), Universidade da Coruña.

## Pantallas

- **Registro**: alta de usuario con nombre, correo, fecha de nacimiento, ciudad, foto de perfil (opcional) y deportes que practica. No se piden DNI ni teléfono: solo los datos imprescindibles (minimización de datos, RGPD).
- **Inicio**: puntos XP y nivel, próximas quedadas, quedadas recomendadas y resumen por deporte.
- **Quedadas**: explorar, apuntarse, crear y organizar quedadas, con material necesario.
- **Chats**: un chat de grupo por quedada (organizador + participantes).
- **Perfil**: datos del usuario, deportes e historial de XP.

## Reglas principales

- Cada quedada tiene **un único organizador**; un usuario puede organizar unas quedadas y participar en otras.
- Cada quedada tiene un **mínimo de personas** (por defecto 2, organizador incluido) que elige quien la organiza. Si no se realiza, nadie gana puntos.
- Al finalizar una quedada: **+50 XP** por participar y **+80 XP** por organizar.

## Cómo probarla

Abre `index.html` en un navegador (mejor en el móvil o con la ventana estrecha). Puedes registrarte o entrar con la cuenta de ejemplo.

## Estructura

```
index.html   → la aplicación completa (HTML, CSS y JavaScript)
logos/       → logotipo e icono de XPorte
```


## Modelo de datos

Entidades: USUARIO, DEPORTE, QUEDADA, MENSAJERÍA y PUNTUACIÓN.
Relaciones: *practica* (USUARIO–DEPORTE, N:M), *se apunta* (USUARIO–QUEDADA, N:M), *organiza* (USUARIO–QUEDADA, 1:N), *es de* (DEPORTE–QUEDADA, 1:N), *contiene* (QUEDADA–MENSAJERÍA, 1:N), *escribe* (USUARIO–MENSAJERÍA, 1:N), *genera* (QUEDADA–PUNTUACIÓN, 1:N) y *gana* (USUARIO–PUNTUACIÓN, 1:N).
