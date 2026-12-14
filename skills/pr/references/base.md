## Rama base

La rama base depende de dos datos:

- La rama en la que estás.
- Si el repositorio tiene una rama de integración.

La rama de integración es `stg` (o `staging`) cuando existe en el remoto.
Revisa el remoto con `git ls-remote --exit-code --heads origin stg`.
No uses la copia local, porque puede ser de una rama que alguien ya borró.
Obtén la rama por defecto del repositorio con `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
Normalmente es `main`, pero no lo asumas.

**En una rama de trabajo**, apunta el PR a la rama de integración si existe. Si no existe, apunta el PR a la rama por defecto.
En un repositorio con `stg`, el equipo integra y prueba el trabajo en `stg` antes de producción.
Un PR de una rama de trabajo directo a `main` salta ese paso, aunque `main` sea la rama por defecto en GitHub.

**En la rama de integración**, el pedido puede significar dos cosas. El contexto casi siempre dice cuál.

- **Trabajo hacia `stg`.** La persona habla de un cambio concreto. Además, `stg` tiene commits locales que no están en `origin/stg`, o tiene cambios sin commitear. Crea una rama desde donde estás con `git switch -c <rama>`. La rama nueva se lleva esos commits. Abre el PR de esa rama a `stg`.
- **Promoción a producción.** La persona habla de publicar, liberar, promover o "pasar a producción". Además, `stg` está igual que `origin/stg` y va por delante de la rama por defecto. Abre el PR de `stg` a la rama por defecto, sin crear una rama. En la descripción, resume todo lo que entra a producción (`git log origin/<defecto>..origin/stg`).
- **Señales insuficientes o contradictorias.** Por ejemplo, la persona pide "el PR" a secas, `stg` tiene commits sin subir y además va por delante de `main`. Pregunta cuál de los dos PR quiere antes de empujar nada. Si eliges por tu cuenta, puedes publicar a producción trabajo que solo necesitaba revisión, o esconder un release dentro de una rama de trabajo.

**En la rama por defecto**, trata el pedido como trabajo nuevo: crea una rama desde ahí y aplica la regla de las ramas de trabajo.

Si la persona nombra la base ("ábrelo contra `main`", "esto es un hotfix a producción"), usa esa base.
Las reglas anteriores dan el valor por defecto, no una restricción.
Si la persona no nombra la base, no tomes la base de la documentación del repositorio ni de PRs anteriores cuando contradicen esta regla.
En ese caso, informa la contradicción y pregunta.

En un stack, la base es la rama de la PR anterior.
