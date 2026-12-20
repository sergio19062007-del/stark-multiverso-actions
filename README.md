# Operación Multiverso - STARK-CI

## 1. Datos del proyecto

- **Alumno:** Sergio Martínez López
- **Grupo:** ASIR 2º — Universidad Europea
- **Repositorio:** https://github.com/sergio19062007-del/stark-multiverso-actions
- **Fecha:** diciembre de 2026

## 2. Objetivo

El objetivo de la práctica es automatizar las comprobaciones de un proyecto Python con **GitHub Actions**. En vez de fiarme de que alguien ejecute las pruebas a mano, quería que cada vez que se sube código o se abre una Pull Request hacia `main`, GitHub compruebe solo que el código no tiene errores de sintaxis, que las pruebas pasan y que se puede generar el informe del multiverso. Si algo falla, el cambio no puede entrar en la rama principal.

Por el camino he trabajado con ramas, Pull Requests, pruebas unitarias, workflows con varios jobs, artefactos descargables y protección de ramas.

## 3. Estructura del proyecto

Primero comprobé que tenía Python instalado (hace falta 3.11 o superior):

![Versión de Python](img/00-python-version.png)

Después creé en GitHub el repositorio `stark-multiverso-actions`, público y sin archivos iniciales, para que todo el proyecto saliera de mi ordenador:

![Creación del repositorio en GitHub](img/01-crear-repo.png)

![Repositorio recién creado, vacío](img/02-repo-vacio.png)

En local creé la carpeta del proyecto con esta estructura:

```
stark-multiverso-actions/
├── .github/
│   └── workflows/
│       └── stark-ci.yml
├── heroes/
│   └── __init__.py
├── tests/
│   ├── __init__.py
│   └── test_multiverso.py
├── multiverso.py
├── generar_informe.py
├── README.md
└── .gitignore
```

- `multiverso.py`: el programa principal. Tiene un diccionario con los universos y sus héroes, y cuatro funciones para consultarlos y modificarlos (`obtener_heroes`, `contar_heroes`, `agregar_heroe` y `existe_heroe`).
- `tests/test_multiverso.py`: las pruebas unitarias.
- `.github/workflows/stark-ci.yml`: el workflow de GitHub Actions. GitHub busca los workflows en esa carpeta.
- `generar_informe.py`: genera un informe de texto con los universos y los héroes (se añade en la fase 5).
- `heroes/__init__.py` y `tests/__init__.py`: archivos vacíos para que Python trate esas carpetas como paquetes.
- `.gitignore`: evita subir archivos temporales de Python (`__pycache__`, entornos virtuales, etc.).

Antes de subir nada, ejecuté el programa para ver que funcionaba:

```bash
python multiverso.py
```

![Ejecución de multiverso.py](img/03-ejecutar-multiverso.png)

Después hice el primer commit, conecté el repositorio local con GitHub y lo subí:

```bash
git add .
git commit -m "Inicio del proyecto STARK Multiverso"
git remote add origin https://github.com/sergio19062007-del/stark-multiverso-actions.git
git push -u origin main
```

![Primer commit y push a GitHub](img/04-primer-push.png)

El commit `bfe5d67` sube 5 archivos. La carpeta `__pycache__` que se creó al ejecutar el programa no aparece porque está en el `.gitignore`.

## 4. GitHub Actions

### 4.1. ¿Qué es un workflow?

Un workflow es un proceso automático que GitHub ejecuta cuando pasa algo en el repositorio, por ejemplo un push o una Pull Request. Se define en un archivo YAML dentro de `.github/workflows/`. En él se indica cuándo se ejecuta (los eventos), qué trabajos hace (los jobs) y los pasos de cada trabajo (los steps). GitHub lo ejecuta en sus propias máquinas virtuales (runners), no en mi ordenador.

En mi caso, el workflow se llama **STARK - Control del Multiverso** y está en `.github/workflows/stark-ci.yml`. La primera versión tenía un solo job, `comprobar-multiverso`, con estos pasos:

1. **Descargar código** (`actions/checkout@v6`): baja el repositorio a la máquina de GitHub.
2. **Instalar Python** (`actions/setup-python@v6`): instala Python 3.12.
3. **Mostrar información**: escribe unos mensajes y la versión de Python.
4. **Ejecutar pruebas**: lanza `python -m unittest discover -s tests -v`.
5. **Misión completada**: un mensaje final si todo ha ido bien.

Lo subí al repositorio igual que el resto del código:

```bash
git add .
git commit -m "Creado sistema automatico STARK-CI"
git push
```

![Subida del workflow stark-ci.yml](img/07-push-workflow.png)

Al subir el commit `9224d45`, GitHub detectó el archivo YAML y lanzó el workflow automáticamente.

En la pestaña **Actions** aparece la primera ejecución (`STARK - Control del Multiverso #1`), en verde. Tardó 9 segundos:

![Primera ejecución del workflow en Actions](img/08-actions-lista-verde.png)

Al entrar en el job **Comprobar seguridad del multiverso** se ven todos los pasos en verde. Desplegando **Ejecutar pruebas** salen las mismas 5 pruebas que había lanzado en local, pero esta vez ejecutadas en la máquina de GitHub:

![Pasos del job y salida de las pruebas en GitHub](img/09-job-pasos-verde.png)

**Preguntas de la fase 3**

- **¿En qué ordenador se han ejecutado las pruebas?** En una máquina virtual Ubuntu de GitHub (un *runner*), por el `runs-on: ubuntu-latest`. No en mi PC.
- **¿Hemos necesitado tener el ordenador encendido después del push?** No. Una vez que el código está en GitHub, todo se ejecuta allí.
- **¿Qué pasaría si Python no estuviera bien instalado?** Fallaría el paso "Instalar Python" o el de "Ejecutar pruebas", el job se pondría en rojo y los pasos siguientes no se ejecutarían.
- **¿Qué diferencia hay entre `run` y `uses`?** `uses` usa una acción ya hecha por otros (como `actions/checkout` o `actions/setup-python`), y `run` ejecuta comandos de terminal escritos por mí.

Como el workflow tiene `workflow_dispatch`, también lo lancé a mano desde **Actions → STARK - Control del Multiverso → Run workflow**, eligiendo la rama `main`. En la lista aparece la ejecución #2 como **"Manually run by sergio19062007-del"**, sin haber cambiado nada de código:

![Ejecución manual del workflow](img/10-run-manual.png)


### 4.2. Eventos utilizados

```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  workflow_dispatch:
```

| Evento | Cuándo se ejecuta | Dónde se ve en la práctica |
|---|---|---|
| `push` (a `main`) | Cada vez que llega un commit a `main`, ya sea por un push directo o al fusionar una Pull Request. | Ejecución #1 al subir el workflow y ejecución #5 al fusionar la PR de Ultron. |
| `pull_request` (hacia `main`) | Al abrir una Pull Request hacia `main` y cada vez que se sube un commit nuevo a su rama. | La PR de Ultron: primero en rojo y, tras la corrección, en verde. |
| `workflow_dispatch` | Cuando se lanza a mano desde la pestaña Actions con **Run workflow**. | Ejecución #2, *"Manually run by sergio19062007-del"*. |

Además puse `permissions: contents: read`, para que el workflow solo pueda leer el repositorio y no modificar nada. No necesita más permisos, y así es más seguro.

### 4.3. Jobs implementados

En la fase 5 cambié el workflow para que, en vez de un solo job, tuviera tres:

| Job | Nombre | Qué hace |
|---|---|---|
| `validar-codigo` | Validar sintaxis Python | Compila `multiverso.py` y `generar_informe.py` con `py_compile` para comprobar que no hay errores de sintaxis. |
| `ejecutar-pruebas` | Ejecutar pruebas unitarias | Ejecuta las pruebas de la carpeta `tests`. |
| `generar-informe` | Generar informe del multiverso | Genera `informe_multiverso.txt` y lo guarda como artefacto descargable. |

Los dos primeros se ejecutan **a la vez**. El tercero tiene `needs: [validar-codigo, ejecutar-pruebas]`, así que espera a que los otros dos terminen bien. Si falla la sintaxis o alguna prueba, el informe no se llega a generar.

Cada job se ejecuta en su propia máquina virtual. Por eso los tres tienen que empezar descargando el repositorio e instalando Python.

Subí el nuevo workflow junto con `generar_informe.py` y el `.gitignore` actualizado:

```bash
git status
git add .
git commit -m "STARK-CI incorpora validacion, pruebas e informes"
git push
```

![Subida del workflow con tres jobs](img/22-push-3jobs.png)

En el `git status` no aparece `informe_multiverso.txt`, aunque existe en la carpeta, porque el `.gitignore` lo excluye.

La ejecución #6 terminó bien en 36 segundos. En el gráfico se ve la dependencia: "Validar sintaxis Python" y "Ejecutar pruebas unitarias" van juntos en la misma caja, porque se ejecutan en paralelo, y de ahí sale una línea hacia "Generar informe del multiverso":

![Gráfico de dependencias entre los tres jobs](img/23-grafico-3jobs.png)

Arriba, en **Artifacts**, aparece un 1: el informe generado. En **Annotations** sale un aviso (warning) de que `actions/upload-artifact@v4` usa Node.js 20, que GitHub va a dejar de soportar. Es solo un aviso y no afecta al resultado: la ejecución sigue saliendo como *Success*.

## 5. Pruebas automatizadas

Que el programa arranque no quiere decir que funcione bien. Si alguien cambia la función que cuenta héroes, el programa seguiría ejecutándose pero daría resultados equivocados. Para detectarlo añadí pruebas unitarias en `tests/test_multiverso.py`.

**Número de pruebas iniciales:** 5

| Prueba | Qué comprueba |
|---|---|
| `test_contar_heroes` | Que Tierra-616 tiene 3 héroes |
| `test_obtener_heroes` | Que Thor está en Tierra-616 |
| `test_agregar_heroe` | Que se puede añadir a Hawkeye y que luego existe |
| `test_evitar_duplicados` | Que si se añade otra vez a Thor no se duplica (siguen siendo 3) |
| `test_universo_inexistente` | Que un universo que no existe devuelve una lista vacía |

El método `setUp()` vuelve a dejar el diccionario como al principio antes de cada prueba. Así, si una prueba añade un héroe, no afecta a las demás.

Primero las ejecuté en mi ordenador:

```bash
python -m unittest discover -s tests -v
```

![Pruebas ejecutadas en local](img/05-tests-locales.png)

Las 5 pruebas dan `ok` y el resultado final es `OK`.

Después subí las pruebas a GitHub:

```bash
git add .
git commit -m "Añadidas pruebas de seguridad del multiverso"
git push
```

![Subida de las pruebas](img/06-push-tests.png)

En este punto el proyecto ya tenía código y pruebas, pero las pruebas solo se ejecutaban si yo las lanzaba a mano. Eso es lo que cambia con GitHub Actions.

## 6. Error provocado

**¿Qué archivo se modificó?** `multiverso.py`, en una rama aparte llamada `feature/ultron` para no tocar `main`.

**¿Qué error se introdujo?** Un error lógico en `contar_heroes`: le sumé 1 al resultado, así que siempre devuelve un héroe más de los que hay.

```python
def contar_heroes(universo):
    return len(obtener_heroes(universo)) + 1
```

Hice el cambio con `sed` y lo comprobé con `grep`. Después ejecuté las pruebas en local:

```bash
git switch main
git pull
git switch -c feature/ultron
sed -i 's/return len(obtener_heroes(universo))/return len(obtener_heroes(universo)) + 1/' multiverso.py
grep -n "+ 1" multiverso.py
python -m unittest discover -s tests -v
```

![Las pruebas fallan en local con el error de Ultron](img/11-ultron-fallo-local.png)

El programa sigue funcionando sin dar ningún error, pero dos pruebas fallan con `AssertionError: 4 != 3`:

- `test_contar_heroes`: espera 3 héroes en Tierra-616 y recibe 4.
- `test_evitar_duplicados`: también cuenta los héroes de Tierra-616 y recibe 4 en vez de 3.

El resultado final es `FAILED (failures=2)`. Las otras tres pruebas pasan porque no usan `contar_heroes`.

Aun así, subí la rama defectuosa a GitHub:

```bash
git add .
git commit -m "Ultron modifica el contador del multiverso"
git push -u origin feature/ultron
```

![Push de la rama feature/ultron](img/12-push-ultron.png)

Este push **no** lanzó el workflow. STARK-CI solo se activa con un push a `main` o con una Pull Request hacia `main`, y `feature/ultron` es otra rama. Para que GitHub compruebe el cambio hay que abrir una Pull Request.

**¿Cómo se detectó?** Abrí una Pull Request de `feature/ultron` hacia `main`, con el título *"Ultron intenta modificar el contador de héroes"* y una descripción del cambio:

![Creación de la Pull Request de Ultron](img/13-crear-pr-ultron.png)

Nada más crearla, GitHub lanzó STARK-CI con el evento `pull_request`, y el check salió en **rojo**: *"All checks have failed — 1 failing check"*. El commit `3a3250b` aparece marcado con una X roja:

![Pull Request con el check fallido](img/14-pr-ultron-rojo.png)

GitHub sigue enseñando el botón **Merge pull request**, porque no hay ninguna regla que lo impida (eso se configura en la fase 7), pero el check avisa claramente de que el cambio rompe las pruebas y no se debe fusionar.

Al abrir el check fallido se ve dónde está el problema. El paso **Ejecutar pruebas** está en rojo, y los pasos que van detrás ("Misión completada") ni siquiera se ejecutan:

![Registro de la ejecución fallida en GitHub Actions](img/15-log-fallo-actions.png)

- **¿Por qué GitHub ha considerado incorrecta la modificación?** Porque al ejecutar las pruebas con el código de la Pull Request, dos de ellas no dan el resultado esperado.
- **¿Qué prueba ha detectado el problema?** `test_contar_heroes` y `test_evitar_duplicados`, las dos con `AssertionError: 4 != 3`.
- **¿Qué significa el código de salida 1?** Que el comando `python -m unittest` ha terminado con error. Si un comando acaba con un código distinto de 0, GitHub Actions da el paso por fallido, para el job y lo marca en rojo (`Error: Process completed with exit code 1`).

**¿Cómo se solucionó?** En la misma rama `feature/ultron` quité el `+ 1` de `contar_heroes`, comprobé que la función había quedado bien, volví a pasar las pruebas en local y subí la corrección:

```bash
sed -i 's/return len(obtener_heroes(universo)) + 1/return len(obtener_heroes(universo))/' multiverso.py
grep -n "def contar_heroes" -A2 multiverso.py
python -m unittest discover -s tests -v
git add .
git commit -m "Corregido error introducido por Ultron"
git push
```

![Corrección del error y push](img/16-correccion-ultron.png)

La función vuelve a ser `return len(obtener_heroes(universo))`, las 5 pruebas dan `ok` y el commit `269ffe6` se sube a la misma rama. Como la Pull Request sigue abierta, este push lanza otra vez el workflow.

Esta vez el resultado sale en verde: **"All checks have passed"**. En la Pull Request se ve el historial completo: el commit de Ultron (`3a3250b`) con la X roja y el de la corrección (`269ffe6`) con el check verde.

![Pull Request en verde tras la corrección](img/17-pr-ultron-verde.png)

No fusioné hasta que el check estuvo en verde. Entonces le di a **Merge pull request** y la PR quedó como **Merged**, con el commit de fusión `fd5c627` en `main`:

![Pull Request de Ultron fusionada](img/18-pr-ultron-merged.png)

Al fusionar se hace un push a `main`, así que STARK-CI se volvió a ejecutar. En la pestaña Actions se ve toda la historia de esta fase:

![Historial de ejecuciones tras la fase 4](img/19-actions-historial-fase4.png)

| # | Evento | Resultado |
|---|---|---|
| 3 | Pull request #1 *opened* (código de Ultron) | Rojo |
| 4 | Pull request #1 *synchronize* (corrección) | Verde |
| 5 | Push a `main` al fusionar (`fd5c627`) | Verde |

Por último sincronicé mi ordenador con el `main` de GitHub:

```bash
git switch main
git pull
git log --oneline --graph -5
```

![Sincronización de main tras la fusión](img/20-pull-main-fase4.png)

En el gráfico se ve la rama de Ultron, con el commit del error (`3a3250b`) y el de la corrección (`269ffe6`), uniéndose a `main` en el commit de fusión `fd5c627`.

En esta fase usé todo junto: ramas, commits, una Pull Request, pruebas automáticas y GitHub Actions. Lo importante es que el error se detectó **antes** de llegar a `main`.

## 7. Pull Requests

La primera Pull Request fue la de Ultron (#1), explicada en el apartado 6. La segunda fue para añadir un universo nuevo, siguiendo el flujo que se usa en un proyecto real: rama, cambios, pruebas, Pull Request y fusión.

**Pull Request #2 — Universo de Spider-Man**

En la rama `feature/spiderman` añadí **Tierra-1610** con Miles Morales y Gwen Stacy. También añadí ese universo al `setUp()` de las pruebas y escribí una prueba nueva, `test_universo_spiderman`, que comprueba que tiene 2 héroes y que Miles Morales está en él.

```bash
git switch main
git pull
git switch -c feature/spiderman
# cambios en multiverso.py y tests/test_multiverso.py
python multiverso.py
python -m unittest discover -s tests -v
```

![Nuevo universo y pruebas en local](img/27-spiderman-local.png)

El programa muestra ya cuatro universos y pasan las **6 pruebas**. Después subí la rama:

```bash
git add .
git commit -m "Nuevo universo de Spider-Man"
git push -u origin feature/spiderman
```

![Push de la rama feature/spiderman](img/28-push-spiderman.png)

Abrí la Pull Request #2, *"Incorporación del universo de Spider-Man"*. Esta vez aparecen **3 checks**, uno por cada job del workflow, y los tres pasan:

![Pull Request #2 con los tres checks en verde](img/29-pr-spiderman-verde.png)

Con el workflow de la fase 5, cada job sale como un check independiente (validar sintaxis, ejecutar pruebas y generar informe). Así, si algo falla, se ve enseguida qué parte ha sido.

Con todo en verde, fusioné la Pull Request (commit de fusión `46f39bf`):

![Pull Request #2 fusionada](img/30-pr-spiderman-merged.png)

Y actualicé `main` en mi ordenador para comprobar que las 6 pruebas siguen pasando después de la fusión:

```bash
git switch main
git pull
python -m unittest discover -s tests -v
```

![main actualizado con el universo de Spider-Man](img/31-pull-main-spiderman.png)

### 7.1. Protección de la rama main

Hasta aquí, GitHub avisaba cuando una Pull Request fallaba, pero dejaba fusionarla igual, y también se podía hacer push directo a `main` sin pasar por ninguna comprobación. Para evitarlo, creé una regla de protección en **Settings → Branches → Add classic branch protection rule** para la rama `main`:

![Regla de protección: Pull Request obligatoria](img/32-proteccion-1.png)

![Checks obligatorios antes de fusionar](img/33-proteccion-checks.png)

![Sin excepciones para administradores](img/34-proteccion-bypass.png)

| Opción | Para qué sirve |
|---|---|
| **Require a pull request before merging** | Ningún cambio entra en `main` si no es a través de una Pull Request. |
| **Require approvals** (sin marcar) | Lo dejé desactivado porque el repositorio es individual y GitHub no deja que el autor apruebe su propia Pull Request. En un equipo real lo activaría para que otra persona revisara el código. |
| **Require status checks to pass before merging** | Exige que pasen los tres jobs de STARK-CI: *Validar sintaxis Python*, *Ejecutar pruebas unitarias* y *Generar informe del multiverso*. |
| **Do not allow bypassing the above settings** | La regla también se me aplica a mí como administrador del repositorio. |

![Regla de protección creada para main](img/35-regla-creada.png)

Para comprobar que la regla funcionaba, intenté subir un commit directamente a `main`, sin Pull Request:

```bash
git switch main
git commit --allow-empty -m "Intento de push directo a main"
git push
```

![GitHub rechaza el push directo a main](img/36-push-directo-rechazado.png)

GitHub lo rechaza con `GH006: Protected branch update failed` y explica por qué: *"Changes must be made through a pull request"* y *"3 of 3 required status checks are expected"*. Después borré ese commit de prueba con `git reset --hard origin/main`.

**¿Qué diferencia hay entre recibir una advertencia y bloquear completamente una fusión?** Antes de la protección, el check en rojo era solo un aviso: GitHub enseñaba el botón **Merge pull request** igualmente, y se podía fusionar código roto si no se prestaba atención. Con la protección, el botón queda bloqueado hasta que los tres checks están en verde, y ni siquiera el administrador puede saltárselo ni hacer push directo a `main`.

### 7.2. Trabajo en equipo (fase 8)

Esta fase está pensada para hacerla en grupos de 3 o 4 personas. Yo la hice solo, haciendo de tres compañeros distintos. Cada uno trabajó en su propia rama y tocó un archivo diferente, para que las tres Pull Requests pudieran fusionarse sin conflictos:

| Rama | Cambio | Archivo |
|---|---|---|
| `feature/wakanda` | Nuevo universo **Wakanda** con Black Panther y Shuri | `multiverso.py` |
| `feature/test-universo-nuevo` | Nueva prueba que añade un héroe a un universo que todavía no existe | `tests/test_multiverso.py` |
| `feature/documentacion` | Nueva sección del README explicando la automatización | `README.md` |

**Compañero 1 — Universo de Wakanda**

```bash
git switch -c feature/wakanda
# se añade "Wakanda": ["Black Panther", "Shuri"] al diccionario de universos
python multiverso.py
git add .
git commit -m "Nuevo universo de Wakanda"
git push -u origin feature/wakanda
git switch main
```

![Rama feature/wakanda](img/37-equipo-wakanda.png)

El programa ya muestra **Wakanda: 2 héroes** y la rama se sube a GitHub con el commit `2e52b15`.

**Compañero 2 — Prueba para universos nuevos**

Partiendo otra vez de `main`, añadí la prueba `test_agregar_en_universo_nuevo`. Comprueba que `agregar_heroe` crea el universo si no existe: al añadir a Hawkeye en "Tierra-50", ese universo tiene que quedar con `["Hawkeye"]`.

```bash
git switch -c feature/test-universo-nuevo
# se añade la prueba al final de la clase TestMultiverso
python -m unittest discover -s tests -v
git add .
git commit -m "Prueba para agregar heroes en un universo nuevo"
git push -u origin feature/test-universo-nuevo
git switch main
```

![Rama feature/test-universo-nuevo](img/38-equipo-test.png)

Pasan las **7 pruebas** y la rama se sube con el commit `5e9f1a0`.

**Compañero 3 — Documentación**

```bash
git switch -c feature/documentacion
# se añade al README.md del proyecto una sección "Automatización"
git add .
git commit -m "Documentada la automatizacion STARK-CI"
git push -u origin feature/documentacion
git switch main
```

![Rama feature/documentacion](img/39-equipo-docs.png)

La rama se sube con el commit `f9c3605`.

**Pull Requests del equipo**

Abrí una Pull Request por cada rama. En la de Wakanda (#3) ya se nota la protección de `main` de la fase 7: los tres checks salen marcados como **Required**, así que no se podría fusionar si alguno fallara:

![Pull Request #3 con los checks obligatorios](img/40-pr3-wakanda.png)

Antes de fusionar, el "compañero revisor" dejó un comentario en la Pull Request:

![Comentario de revisión en la Pull Request #3](img/41-pr3-revision.png)

Y después la fusioné (commit `9b42c4a`):

![Pull Request #3 fusionada](img/42-pr3-merged.png)

Con la Pull Request de la prueba nueva (#4) seguí el mismo proceso: checks en verde, comentario de revisión y fusión (commit `0fa31bb`):

![Pull Request #4 revisada y fusionada](img/43-pr4-merged.png)

Y lo mismo con la de documentación (#5), fusionada con el commit `c00a530`:

![Pull Request #5 revisada y fusionada](img/44-pr5-merged.png)

En la lista de Pull Requests cerradas se ven todas las del proyecto hasta este punto, todas fusionadas y con sus checks en verde (`1/1` en la primera, cuando el workflow tenía un solo job, y `3/3` en el resto):

![Lista de Pull Requests fusionadas](img/45-lista-prs.png)

**Enlaces a las Pull Requests:**

- [#1 — Ultron intenta modificar el contador de héroes](https://github.com/sergio19062007-del/stark-multiverso-actions/pull/1)
- [#2 — Incorporación del universo de Spider-Man](https://github.com/sergio19062007-del/stark-multiverso-actions/pull/2)
- [#3 — Nuevo universo de Wakanda](https://github.com/sergio19062007-del/stark-multiverso-actions/pull/3)
- [#4 — Prueba para universos nuevos](https://github.com/sergio19062007-del/stark-multiverso-actions/pull/4)
- [#5 — Documentación de la automatización](https://github.com/sergio19062007-del/stark-multiverso-actions/pull/5)

## 8. Artefactos

Para tener un resultado que se pudiera descargar, añadí el script `generar_informe.py`. Recorre el diccionario de universos y escribe en `informe_multiverso.txt` la fecha en UTC, los héroes de cada universo, el total de cada uno y el total general.

Lo probé primero en local:

```bash
python generar_informe.py
cat informe_multiverso.txt
```

![Informe generado en local](img/21-informe-local.png)

Sale un total de 7 héroes (3 + 2 + 2). Añadí `informe_multiverso.txt` al `.gitignore`, porque es un archivo que se genera solo y no tiene sentido guardarlo en el repositorio. En GitHub se genera de nuevo en cada ejecución.

En el workflow, el último paso del job `generar-informe` usa `actions/upload-artifact@v4` para guardar el archivo:

```yaml
- name: Guardar informe descargable
  uses: actions/upload-artifact@v4
  with:
    name: informe-stark-multiverso
    path: informe_multiverso.txt
    if-no-files-found: error
    retention-days: 7
```

- `name`: el nombre con el que aparece el artefacto en GitHub.
- `path`: el archivo que se guarda.
- `if-no-files-found: error`: si el informe no se hubiera generado, el paso fallaría en vez de seguir como si nada.
- `retention-days: 7`: GitHub guarda el artefacto 7 días y luego lo borra.

Al terminar la ejecución, el artefacto aparece abajo del todo en la página de resumen, en el apartado **Artifacts**:

![Artefacto informe-stark-multiverso](img/24-artifact.png)

Ocupa 348 bytes, y GitHub muestra también su hash SHA-256 para poder comprobar que el archivo no se ha modificado.

Al hacer clic en él se descarga un `.zip` con el archivo dentro:

![Contenido del artefacto descargado](img/25-artifact-zip.png)

Y este es el informe generado por GitHub Actions:

![Informe descargado desde GitHub](img/26-informe-descargado.png)

Es el mismo contenido que el informe que generé en local (los 3 universos y un total de 7 héroes), pero la fecha es la del momento en que se ejecutó el job en la máquina de GitHub.

## 9. Reto individual

**Función implementada:** `transferir_heroe(origen, destino, heroe)`

Mueve un héroe de un universo a otro. Si el héroe no está en el universo de origen, no hace nada y devuelve `False`. Si está, lo quita del origen, lo añade al destino y devuelve `True`. Para añadirlo reutilicé `agregar_heroe`, así que si el universo de destino no existe se crea automáticamente y nunca se duplica un héroe.

```python
def transferir_heroe(origen, destino, heroe):
    """Mueve un héroe de un universo a otro."""
    if not existe_heroe(origen, heroe):
        return False
    universos[origen].remove(heroe)
    agregar_heroe(destino, heroe)
    return True
```

**Pruebas creadas:**

| Prueba | Qué comprueba |
|---|---|
| `test_transferir_heroe` | Al mover a Thor de Tierra-616 a Tierra-838, la función devuelve `True`, Thor ya no está en el origen y sí en el destino. |
| `test_transferir_heroe_inexistente` | Si se intenta mover a un héroe que no está (Deadpool), devuelve `False` y el destino no cambia. |
| `test_transferir_a_universo_nuevo` | Si el destino no existe (Tierra-50), se crea con el héroe dentro y el origen se queda con un héroe menos. |

Hice el reto en su propia rama, `feature/transferir-heroe`, partiendo del `main` actualizado con todas las Pull Requests anteriores:

```bash
git switch main
git pull
git switch -c feature/transferir-heroe
# se añade la función a multiverso.py y las 3 pruebas a tests/test_multiverso.py
grep -n "def transferir_heroe" -A6 multiverso.py
python -m unittest discover -s tests -v
```

![Función transferir_heroe y 10 pruebas en local](img/46-reto-local.png)

Ya son **10 pruebas** (5 iniciales, la de Spider-Man, la del equipo y las 3 del reto), y todas pasan. Subí la rama:

```bash
git add .
git commit -m "Nueva funcion transferir_heroe con sus pruebas"
git push -u origin feature/transferir-heroe
```

![Push de la rama del reto](img/47-reto-push.png)

Abrí la Pull Request #6, *"Reto final: transferir héroes entre universos"*. Los tres checks obligatorios pasaron:

![Pull Request #6 del reto en verde](img/48-pr6-verde.png)

Y la fusioné en `main` (commit `6ec5e9e`):

![Pull Request #6 fusionada](img/49-pr6-merged.png)

**Enlace a la Pull Request del reto:** [#6 — Reto final: transferir héroes entre universos](https://github.com/sergio19062007-del/stark-multiverso-actions/pull/6)

## 10. Conclusiones

**¿Qué ventajas aporta la integración continua?**
Que los errores se detectan solos y pronto. En la fase 4, el error de Ultron no daba ningún fallo al ejecutar el programa, pero las pruebas lo detectaron en cuanto abrí la Pull Request, antes de que llegara a `main`. Sin CI habría tenido que acordarme de pasar las pruebas a mano cada vez, y es fácil que se olvide.

**¿Qué problemas evita en un equipo de desarrollo?**
Evita que alguien suba a `main` código que rompe lo que ya funcionaba, que cada uno pruebe las cosas a su manera, o que se fusione algo "porque en mi ordenador funciona". Como todo se ejecuta en la misma máquina limpia de GitHub, el resultado es igual para todos. En la fase 8 se ve bien: varias ramas a la vez, cada una con su Pull Request comprobada antes de fusionarse.

**¿Por qué no es suficiente con que el programa se ejecute sin errores?**
Porque un programa puede ejecutarse perfectamente y dar resultados equivocados. Con el `+ 1` de Ultron, `multiverso.py` seguía funcionando, pero decía que Tierra-616 tenía 4 héroes en vez de 3. Solo las pruebas, que comparan el resultado con lo que se espera, pueden detectar ese tipo de error.

**¿Qué mejoras añadirías al workflow?**
- Actualizar `actions/upload-artifact` a una versión más nueva, para quitar el aviso de Node.js 20.
- Ejecutar las pruebas con varias versiones de Python a la vez usando una `matrix` (por ejemplo, 3.11, 3.12 y 3.13).
- Medir la cobertura de las pruebas con `coverage` y guardar ese informe también como artefacto.
- Añadir un linter como `flake8` para revisar también el estilo del código.
- En un equipo real, activar en la protección de `main` la opción de exigir la aprobación de otra persona antes de fusionar.
