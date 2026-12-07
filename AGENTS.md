# Manual de uso de zeivo — instrucciones para quien escribe

Sitio de documentación en [Mintlify](https://mintlify.com): páginas `.mdx` con frontmatter YAML, y la
configuración (colores, fuentes, navegación) en `docs.json`. Se publica solo al llegar a `main`.

## El plan

El índice completo del manual —qué guías hay, para quién y con qué prioridad— vive en el repo de la
app: `adminZeivo/zeivo-app`, archivo `docs/manual-de-uso.md`. Cada guía nueva sale de ahí; si cambia
el plan, se cambia allá.

## Cómo se escribe

- **Una guía = una tarea**, paso a paso. Título con verbo cuando se pueda («Crear un expediente
  desde un correo»), en mayúscula solo la primera palabra.
- **Tú, en español neutro.** Nada de voseo ni de «usted». Una idea por oración.
- **Los nombres de la pantalla, en negrita y tal cual aparecen**: **Inicio**, **Bandeja**,
  **Expedientes**, **Partes**, **Informes**, **Ajustes**, **Crear**. Se sacan de
  `dictionaries/es.json` de la app, no de memoria.
- **Roles**: Administrador, Manager, Team Leader, Agente, Colaborador. «Agente» es el rol que en el
  código se llama `PARALEGAL`.
- **Nunca afirmar algo sin comprobarlo en el código de la app.** Un manual que promete lo que la app
  no hace es peor que no tener manual.

## Capturas

- Solo de la organización de prueba, con **datos inventados**. El manual es público: ningún nombre,
  DNI, correo o número de autos real.
- Van en `images/<sección>/` y se citan con texto alternativo.

## Qué no se documenta

- Roles y permisos configurables (`/admin/roles`): todavía no deciden los permisos.
- Entrar con Google o Microsoft: hoy no funciona.
- DEHú / LexNET: no están integrados.
- Pantallas internas de zeivo.

## Cómo se publica

Rama + PR, nunca directo a `main`. Para previsualizar: `npx mint dev` (en http://localhost:3000).
Antes de abrir el PR: `npx mint broken-links`.

## Fuentes

`fonts/` trae Space Grotesk y Hanken Grotesk, las mismas de la app, con sus licencias OFL al lado:
redistribuirlas sin la licencia es incumplirla.
