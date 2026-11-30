# .github

Plantillas comunes de la organización `nuon-gconomic`.

GitHub sirve estas plantillas a cualquier repositorio de la organización que no
tenga las suyas propias:

- `.github/ISSUE_TEMPLATE/task.md`: tarea (mantenimiento, refactor, documentación).
- `.github/ISSUE_TEMPLATE/bug.md`: algo que una app o la plataforma hace mal.
- `.github/ISSUE_TEMPLATE/feature.md`: comportamiento nuevo en una app o la plataforma.
- `.github/ISSUE_TEMPLATE/config.yml`: permite el issue en blanco.
- `pull_request_template.md`: cuerpo por omisión de los PR.

Las plantillas de issue tienen que estar en `.github/ISSUE_TEMPLATE/`: en la
raíz, GitHub no las ofrece. La de PR vale en la raíz.

La plantilla de PR es la de `templates/_repo/.github/pull_request_template.md`
en `nuon-gconomic/eng-handbook` (TPL-02), con `Closes #N` (PR-L01). Si cambia
allí, cambia aquí también.

Un repositorio con plantillas propias (por ejemplo `nuon-plus`, que añade
`app-migration` y `platform`) las usa primero y estas no aparecen allí: la
carpeta `ISSUE_TEMPLATE` propia tapa todas las de issue, y su
`pull_request_template.md` tapa la de PR.
