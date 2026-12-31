# Plataforma curricular Maximino Avila

Plataforma web para **analizar, diseñar y evaluar el currículo** de Maximino Avila, una primaria ficticia. Es un proyecto académico de la Maestría en Innovación Docente, alineado con la materia Proyectos Institucionales y Concreción Curricular.

**Equipo:** ANA BELEN ORTEGA MORENO

**URL pública:** <https://mv51737-eng.github.io/Maximino-avila-/>

> Todos los datos son ficticios. No se debe registrar información de personas reales.

## Módulos

| Módulo | Archivo | Qué hace | Origen de los datos |
|---|---|---|---|
| Inicio | `index.html` | Menú de acceso a los módulos | No usa datos |
| Alumnos | `alumnos.html` | Consulta, busca y filtra alumnos; permite agregarlos y editarlos | Google Sheets |
| Estrategias | `estrategias.html` | Muestra 30 estrategias pedagógicas y filtra por competencia | Fijos en la página |
| Evaluación | `evaluacion.html` | Captura rúbricas de 4 niveles y muestra un tablero con barras | Iniciales en la página; las capturas se guardan en el navegador |
| Plan de estudios | `plan-estudios.html` | Muestra la matriz competencia × asignatura | Fijos en la página |
| Formación docente | `formacion.html` | Presenta 4 cursos para docentes | Fijos en la página |

## Cómo se conectan

**Navegación:** todas las páginas comparten un menú.

**Relación pedagógica:** los identificadores `ID_COMPETENCIA` (C01 a C04) e `ID_ASIGNATURA` (A01 a A06) enlazan alumnos, estrategias, evaluación, plan de estudios y cursos. Por ejemplo, si un alumno requiere apoyo en C02, se pueden consultar las estrategias de C02.

**Conexión técnica:**

```
alumnos.html (GitHub Pages)  <->  Google Apps Script  <->  Google Sheets
```

- La página lee los datos con una petición `GET`.
- Para agregar o editar envía una petición `POST` y solicita una clave, que no está guardada en el repositorio.

**Alcance actual:** solo el módulo Alumnos está conectado con la hoja de cálculo. Un cambio en ese módulo no actualiza automáticamente las evaluaciones ni las demás páginas.

## Tecnologías

HTML, CSS, JavaScript, Google Sheets, Google Apps Script y GitHub Pages.

## Uso de inteligencia artificial

El código, los datos ficticios y este documento se elaboraron con apoyo de Claude, un asistente de inteligencia artificial de Anthropic.

## Fuentes

Anthropic. (2026). *Claude* [Modelo de lenguaje de gran tamaño]. <https://claude.ai>

GitHub. (s. f.). *Introducción a GitHub Pages*. GitHub Docs. <https://docs.github.com/es/free-pro-team@latest/github/working-with-github-pages/getting-started-with-github-pages>

Google. (s. f.). *Web apps*. Google for Developers. <https://developers.google.com/apps-script/guides/web>

Secretaría de Educación Pública. (2022, 19 de agosto). *Acuerdo número 14/08/22 por el que se establece el Plan de Estudio para la educación preescolar, primaria y secundaria*. Diario Oficial de la Federación. <https://sidof.segob.gob.mx/notas/5661845>

Secretaría de Educación Pública. (2023, 15 de agosto). *Acuerdo número 08/08/23 por el que se establecen los Programas de Estudio para la educación preescolar, primaria y secundaria: Programas Sintéticos de las Fases 2 a 6*. Diario Oficial de la Federación. <https://sidof.segob.gob.mx/notas/docFuente/5698665>
