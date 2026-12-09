<p align="center">
  <img src="docs/readme/banner.jpg" alt="TyScript: compilador académico de TyScript a JavaScript" width="100%">
</p>

# TyScript

**Un compilador académico, de principio a fin.** TyScript es un lenguaje tipado y un compilador escrito en TypeScript que traduce programas `.tys` a JavaScript y expone cada fase del proceso en un playground web.

![Estado](https://img.shields.io/badge/estado-demo%20web-3b82f6)
![React](https://img.shields.io/badge/React-19-61DAFB)
![Vite](https://img.shields.io/badge/Vite-8-646CFF)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6)
![D3](https://img.shields.io/badge/D3-7-F9A03C)
![Node.js](https://img.shields.io/badge/Node.js-LTS-5FA04E)
![Licencia](https://img.shields.io/badge/licencia-MIT-22c55e)

> **Playground 100% en el navegador.** El código no sale del equipo: el análisis, la compilación y la ejecución ocurren en el cliente. TyScript es un proyecto académico para estudiar las fases de un compilador, no un reemplazo de TypeScript.

**Demo en vivo:** [cesaroliva.github.io/TyScript](https://cesaroliva.github.io/TyScript/)

El proyecto implementa el recorrido clásico completo: análisis léxico, sintáctico y semántico, generación de código intermedio en cuádruples, optimización y generación de JavaScript. La interfaz permite editar, analizar y ejecutar programas; la CLI compila archivos y ejecuta el programa objeto con un runtime propio en Node.

## Capturas

| Playground | AST |
| :---: | :---: |
| [![Playground](docs/readme/01-playground.jpg)](docs/readme/01-playground.jpg) | [![AST](docs/readme/02-ast.jpg)](docs/readme/02-ast.jpg) |
| Editor con ejemplos, tabla de tokens y estado de compilación en vivo. | AST en JSON; el explorador también ofrece un grafo D3 con zoom, pan y pantalla completa. |

| Símbolos | Errores semánticos |
| :---: | :---: |
| [![Símbolos](docs/readme/03-simbolos.jpg)](docs/readme/03-simbolos.jpg) | [![Errores semánticos](docs/readme/04-errores.jpg)](docs/readme/04-errores.jpg) |
| Tabla de símbolos con nombre, tipo, kind y scope. | Diagnóstico acumulado: variables no declaradas, constantes, tipos y condiciones. |

| Ejecución | Paso a paso |
| :---: | :---: |
| [![Ejecución](docs/readme/05-ejecutar.jpg)](docs/readme/05-ejecutar.jpg) | [![Paso a paso](docs/readme/06-paso.jpg)](docs/readme/06-paso.jpg) |
| Terminal integrada con la salida del programa y entrada para `read()`. | Tokens consumidos, línea activa, fase actual y explicación de cada paso. |

<p align="center">
  <a href="docs/readme/07-paso-ast.jpg"><img src="docs/readme/07-paso-ast.jpg" alt="AST parcial en el modo paso a paso" width="82%"></a><br>
  <em>El AST parcial, la tabla de símbolos y la consola de diagnóstico se reconstruyen en cada paso.</em>
</p>

<p align="center">
  <a href="docs/readme/08-movil.jpg"><img src="docs/readme/08-movil.jpg" alt="TyScript en móvil" width="30%"></a><br>
  <em>La misma experiencia en móvil: ejemplos, editor y paneles adaptados a pantalla pequeña.</em>
</p>

Las capturas de escritorio se tomaron a 1440 × 900 px y la móvil a 390 × 844 px en la demo pública.

## Qué incluye

- **Editor `.tys`:** resaltado de línea activa, tabulación, contador de línea/columna, apertura y guardado de archivos.
- **Biblioteca de ejemplos:** válido, errores semánticos, scope, arrays y stack + while; además de nueve programas en `examples/`.
- **Tokens:** tipo, lexema y ubicación de cada token, con colores por categoría.
- **AST:** grafo interactivo con D3 (zoom, pan, expandir, colapsar y pantalla completa) y vista JSON.
- **Análisis semántico:** comprobación de tipos y ámbitos con diagnóstico acumulado y ubicación del error.
- **Tabla de símbolos:** nombre, tipo, kind y scope de cada declaración.
- **Modo paso a paso:** recorrido por Lexer, Parser y Semántico con línea activa, tokens consumidos, AST parcial, símbolos y diagnóstico; incluye reproducción automática.
- **Ejecución:** terminal integrada y redimensionable; los `read()` piden valores uno por uno.
- **Compilador completo:** cuádruples, optimizador y generación de JavaScript con runtime propio.
- **CLI:** compilación, volcado de IR, optimización y salida solo a archivos.
- **Tests:** arnés de extremo a extremo que cubre todas las fases.
- **Sin backend:** todo el playground funciona en el navegador.

## Cómo funciona

```text
fuente.tys
  → lexer → parser → analizador semántico
  → código intermedio (cuádruples) → optimizador
  → generador de JavaScript → out/<Programa>.js
  → ejecución (navegador o Node)
```

1. **Lexer.** Convierte el fuente en tokens y detecta errores léxicos con línea y columna.
2. **Parser.** Analiza la gramática con descenso recursivo y construye el AST.
3. **Semántico.** Recorre el AST con una tabla de símbolos por ámbitos y acumula errores de tipos y scope.
4. **Intermedio.** Traduce el AST a cuádruples con temporales y etiquetas; verifica que existan todos los destinos de salto.
5. **Optimizador.** Aplica plegado de constantes, simplificación algebraica, propagación de constantes y copias, eliminación de subexpresiones comunes, temporales muertos, etiquetas huérfanas y bloques inalcanzables.
6. **Generador.** Convierte los cuádruples en JavaScript con `CompilerRuntime`, un programa objeto autocontenido.
7. **Ejecución.** La CLI ejecuta el programa en Node con una instancia nueva de `CompilerRuntime`; el playground hace lo mismo en el navegador y captura `print` y `read`.

Las fases de análisis viven en `src/Analyzer/` y se reutilizan desde `src/compiler/`, que añade el código intermedio, el optimizador, el generador y la CLI.

## Lenguaje

- **Forma del programa:** `program Identificador { sentencias }`.
- **Tipos primitivos:** `int`, `float`, `bool`, `string`.
- **Tipos estructurados:** `stack<T>` y `queue<T>` con `T` primitivo.
- **Arreglos:** unidimensionales `T[]`, por ejemplo `int[] numeros = [10, 20, 30];`.
- **Declaraciones:** `int x = 10;`, `int x;`, `const int MAX = 100;`, `stack<int> s;`, `int[] a = [1, 2];`.
- **Asignación:** `x = expr;` y `arr[i] = expr;`.
- **Control de flujo:** `if / else if / else`, `for`, `while`, `do { ... } while (cond);`.
- **Entrada y salida:** `print(expr);`, `read(variable);`.
- **Colecciones:** `push`, `pop`, `peek`, `isEmpty`, `size`, `clear` para pilas; `enqueue`, `dequeue`, `front`, `isEmpty`, `size`, `clear` para colas.
- **Operadores:** `+ - * / %`, `== != < <= > >=`, `&& || !`.
- **Comentarios y terminador:** `//` y `;`.

Quedan fuera del alcance las funciones definidas por el usuario, clases, módulos, arreglos multidimensionales y `const` de tipos estructurados.

## Stack tecnológico

| Capa | Tecnología | Uso |
| --- | --- | --- |
| Interfaz | React 19 · Vite 8 · Tailwind CSS 4 | Playground, paneles y build. |
| Análisis | TypeScript 5.9 | Lexer, parser, AST, semántica y motor paso a paso. |
| Visualización | D3 7 | Grafo del AST con zoom, pan y pantalla completa. |
| Compilador | TypeScript | Cuádruples, optimizador, generador de JavaScript y runtime. |
| CLI | Node.js · ts-node | Compilación por consola y ejecución local. |
| Despliegue | GitHub Pages · gh-pages | Sitio estático. |

## Requisitos

- **Node.js LTS** y npm.
- No se necesita backend ni base de datos.
- Para la CLI y los tests se usa `ts-node`, incluido en las dependencias de desarrollo.

## Desarrollo local

Instala las dependencias:

```powershell
npm install
```

Inicia el playground:

```powershell
npm run dev
```

Abre la URL que imprime Vite. El proyecto usa `base: '/TyScript'`, por lo que el sitio se sirve bajo `/TyScript/`.

## Build y despliegue

```powershell
npm run build
npm run preview
```

El build ejecuta `tsc` y `vite build`, y genera el sitio estático en `dist/`. La publicación en GitHub Pages usa `gh-pages`:

```powershell
npm run deploy
```

`base: '/TyScript'` en `vite.config.ts` debe coincidir con el nombre del repositorio de GitHub Pages.

## CLI

Compila y ejecuta un programa:

```powershell
npm run --silent compile -- examples/factorial.tys
```

La salida es únicamente la del programa:

```text
120
```

Sin `--silent`, npm imprime su banner antes de la salida del script.

Opciones disponibles:

| Flag | Efecto |
| --- | --- |
| `--ir` | Muestra los cuádruples intermedios. |
| `--opt` | Muestra los pases aplicados y los cuádruples optimizados. |
| `--out` | Solo escribe `out/<Programa>.js` y `out/<Programa>.ir.txt`; no ejecuta. |
| `-h`, `--help` | Muestra la ayuda y sale con código 0. |

Los flags se pueden combinar:

```powershell
npm run --silent compile -- examples/factorial.tys --ir --opt
npm run --silent compile -- examples/factorial.tys --out
```

Archivos generados:

```text
out/Factorial.js       # programa objeto autocontenido (runtime + cuerpo generado)
out/Factorial.ir.txt   # cuádruples intermedios y optimizados
```

`out/` está ignorado por git.

### Entrada interactiva

Los programas con `read(variable);` aceptan un valor por línea. En una terminal interactiva, escribe el valor y pulsa `Enter`. También puedes canalizar la entrada:

```powershell
"10`n20" | npm run --silent compile -- examples/lectura.tys
```

```powershell
"10`n20" | node out/Lectura.js
```

## Ejemplos

| Archivo | Cubre | Salida esperada |
| --- | --- | --- |
| `factorial.tys` | `for`, constantes, multiplicación | `120` |
| `fibonacci.tys` | `while`, estado secuencial | `0 1 1 2 3 5 8 13 21 34`, uno por línea |
| `cuenta_regresiva.tys` | `do-while` | `3 2 1 Fin`, uno por línea |
| `condicionales.tys` | `if / else if / else`, `&&`, `\|\|`, `!` | `Aprobado`; cumple asistencia pero debe tareas; al menos un requisito |
| `arreglos.tys` | literales, lectura y escritura por índice | Suma `108`, primer elemento `5` |
| `estructuras.tys` | `stack<int>`, `queue<string>`, `push/pop/peek`, `enqueue/dequeue/front` | Tope `30`, pila `30 20 10`, frente `Ana`, cola `Ana Luis Marta` |
| `primos.tys` | ciclos anidados, `%`, bandera booleana | `2 3 5 7 11 13 17 19 23 29`, uno por línea |
| `lectura.tys` | `read`, aritmética y división entera | Suma `30`, producto `200`, promedio `15` para `10` y `20` |
| `triangle.tys` | `read`, condiciones booleanas compuestas, `else if` | Válido y equilátero para `3`, `3`, `3` |

```powershell
npm run --silent compile -- examples/primos.tys
```

```powershell
"3`n3`n3" | npm run --silent compile -- examples/triangle.tys
```

## Tests

```powershell
npm test
```

`src/compiler/tests.ts` ejercita todas las fases:

- **Lexer, parser y semántico:** programa válido, errores acumulados y variables fuera de scope.
- **Código intermedio:** cuádruples para `for`, `while`, `do-while`, `if/else`, pilas, colas, arreglos, lógica y `read`; verifica destinos de salto.
- **Optimizador:** plegado de constantes, simplificación algebraica, propagación, eliminación de subexpresiones comunes (CSE), temporales muertos, etiquetas huérfanas y bloques inalcanzables.
- **Generación de JavaScript:** ejecuta el programa objeto con un runtime silencioso, compara la salida y comprueba la equivalencia antes y después de optimizar.

También puedes verificar los tipos de todo el proyecto:

```powershell
npx tsc --noEmit
```

## Estructura

```text
src/
  App.tsx                 playground: edición, ejecución y modo paso a paso
  Analyzer/               lexer, parser, AST, tabla de símbolos, semántica y motor paso a paso
  compiler/               cuádruples, optimizador, generador JS, CLI y tests
  components/             editor, pestañas, AST, terminal y depurador paso a paso
examples/                 programas TyScript (.tys)
documentation/            especificaciones, notas por módulo y manuales
out/                      programas generados (ignorado por git)
docs/readme/              banner y capturas del README
index.html                entrada de Vite
vite.config.ts            base '/TyScript' y plugins
```

## Documentación

- [`documentation/1-Especificacion_LenguajeDeProgramacion.md`](documentation/1-Especificacion_LenguajeDeProgramacion.md): definición del lenguaje y tipos.
- [`documentation/2-Especificacion_Lexica_Formal.md`](documentation/2-Especificacion_Lexica_Formal.md): tokens, expresiones regulares y criterios léxicos.
- [`documentation/3-Especificacion_Sintactica_Formal.md`](documentation/3-Especificacion_Sintactica_Formal.md): gramática EBNF y precedencia.
- [`documentation/4-LogicaProposicional_Flujo.md`](documentation/4-LogicaProposicional_Flujo.md): diagramas de flujo y lógica proposicional.
- [`documentation/5-Compilador.md`](documentation/5-Compilador.md): plan de implementación del pipeline.
- [`documentation/Explanation/`](documentation/Explanation/): notas por módulo (lexer, parser, AST, semántica, IR, optimizador, generador).
- [`documentation/Manual_Usuario_TyScript.pdf`](documentation/Manual_Usuario_TyScript.pdf): manual de usuario.
- [`documentation/Manual_Tecnico_TyScript.pdf`](documentation/Manual_Tecnico_TyScript.pdf): manual técnico.

## Estado

| Fase | Estado |
| --- | --- |
| Lexer | Implementado |
| Parser + AST | Implementado |
| Analizador semántico + tabla de símbolos | Implementado |
| Código intermedio (cuádruples) | Implementado |
| Optimizador (local + bloques básicos) | Implementado |
| Generación de JavaScript + runtime | Implementado |
| CLI + ejecución local | Implementado |
| Arnés de tests de extremo a extremo | Implementado |

## Alcance y limitaciones

- Es un compilador académico: prioriza la claridad de las fases sobre el rendimiento o la compatibilidad con JavaScript moderno.
- El lenguaje es un subconjunto deliberadamente pequeño; no incluye funciones de usuario, clases, módulos, arreglos multidimensionales ni `const` de estructuras.
- La generación de JavaScript está pensada para ejecutar los programas del curso, no para producir código de producción.
- El playground ejecuta el programa en el navegador con `new Function`; el código no se envía a ningún servidor.
- `read()` funciona con valores por línea, tanto en la terminal del playground como en la CLI.

## Licencia

MIT © 2026 Cesar Oliva. Consulta [`LICENSE`](LICENSE).
