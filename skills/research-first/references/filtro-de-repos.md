# Filtro de repos y librerías

Aplica este filtro a cada repo o librería antes de proponerlo en el brief. Vale para una dependencia, para código que vas a copiar y para una implementación que citas como ejemplo a seguir.
El filtro no rige en dos casos:

- **Evidencia de un error.** Puedes citar un issue, una PR o un postmortem de un proyecto que no pasa. Cítalo solo como evidencia y di en qué estado está el proyecto.
- **Lo que el stack ya usa.** Puedes nombrar una dependencia actual del proyecto, directa o transitiva, para explicar un riesgo o una versión.

Si un subagente busca, incluye el filtro en sus instrucciones y pide los datos de cada candidato.

## 1. Mínimos

Un candidato pasa solo si cumple todos:

| Criterio | Mínimo |
| --- | --- |
| Adopción | 100 estrellas |
| Antigüedad | 1 año desde que se creó el repo |
| Mantención | No está abandonado, según la sección siguiente |
| Historial | Commits repartidos en el tiempo. Una sola carga de código no cuenta |
| Idioma | Documentación en un idioma que la persona lee. Si no lo sabes, usa español o inglés |

Si la persona da otros umbrales, usa los suyos.
Un fork se mide con sus propios datos, no con los del proyecto original.

**Excepción.** Un repo oficial puede no cumplir adopción, antigüedad e historial. Es oficial si lo publica el dueño del protocolo, del framework o del servicio. Confirma el dueño en su documentación y di en el brief que usaste la excepción.

## 2. ¿Abandonado o terminado?

La fecha del último commit no basta para descartar. Un proyecto chico y estable puede pasar años sin cambios porque no le falta nada.
Si el último commit tiene más de 12 meses, lee los issues y las PRs recientes, y decide:

- **Terminado (pasa):** el alcance es acotado, funciona con las versiones actuales de su lenguaje y de sus dependencias, y no hay errores graves sin respuesta.
- **Abandonado (no pasa):** basta una de estas señales:
  - el repo está archivado, o el autor dice que ya no lo mantiene;
  - hay errores graves o fallas de seguridad reportados, y nadie que mantenga el proyecto responde;
  - dejó de funcionar con un cambio de la plataforma, del protocolo o de una dependencia, y nadie lo arregló.

Sé más estricto si el proyecto depende de algo que cambia seguido, como la API de un tercero. Ahí, un año sin cambios rara vez significa terminado.
Si la evidencia no alcanza para decidir, el candidato no pasa.
Si el último commit es reciente, revisa solo que el repo no esté archivado ni declarado sin mantención.

## 3. Datos

Consulta los datos en esta sesión. No los estimes ni los cites de memoria. Con `gh`:

```bash
gh api graphql -f o=OWNER -f n=REPO -f query='query($o:String!,$n:String!){repository(owner:$o,name:$n){stargazerCount createdAt isArchived isFork licenseInfo{spdxId} latestRelease{publishedAt} defaultBranchRef{target{... on Commit{committedDate history{totalCount}}}}}}'
gh api 'repos/OWNER/REPO/commits?per_page=100' --jq '.[].commit.committer.date[:7]' | sort | uniq -c
```

El segundo comando cuenta los últimos 100 commits por mes. Úsalo para el historial.
Si `totalCount` es mucho mayor que 100, el repo es muy activo. En ese caso, 100 commits en un solo mes no son una carga única.
Si `latestRelease` es `null`, busca la última versión en los tags o en el registro de paquetes.

Sin `gh`, lee los mismos datos en la página del repo.
Si encontraste un paquete en un registro (npm, PyPI), mide su repo. Si el paquete no enlaza un repo público, descártalo.
Si no puedes obtener un dato, el candidato no pasa.
Para ahorrar búsquedas, filtra desde el inicio: `gh search repos palabra1 palabra2 --stars ">=100"`. No pongas las palabras entre comillas, porque `gh` busca la frase exacta. Usa pocas palabras.

## 4. Requisitos para reutilizar

Si propones instalar la librería o copiar su código, revisa también:

- **Licencia:** existe y es compatible con el proyecto de la persona. Nombra la obligación si es copyleft (GPL, AGPL).
- **Función publicada:** la última versión estable incluye lo que necesitas. Si solo está en la rama principal, dilo.
- **Madurez de la función:** las estrellas miden el proyecto completo. Revisa los tests y los issues de la parte que vas a usar.
- **Compatibilidad:** funciona con las versiones del stack del paso 1.

Si falla uno de estos puntos, el proyecto puede servir como referencia, pero no lo recomiendes para reutilizar.

## 5. Qué mostrar

- Junto a cada proyecto, anota estrellas, año de creación y fecha del último commit. Si pasó como terminado, di por qué en una frase.
- No nombres los descartados. Excepción: nombra en una línea, con el motivo, uno que la persona mencionó o que encontraría por su cuenta.
- Si ninguno pasa, di "No encontré un proyecto consolidado que resuelva esto". No bajes los mínimos ni rellenes la lista. Busca componentes más chicos que sí pasen, o propone código propio.
