# Plantillas de issues

Copiar la carpeta `.github/ISSUE_TEMPLATE/` al repositorio público `.github` de la organización, en su rama predeterminada.

Los tipos Feature, Bug y Task deben existir en la organización. Se utilizan como tipos de GitHub, no como etiquetas.

Para asignar responsables por defecto, agregar `assignees: [nombre-usuario]` a cada formulario, al mismo nivel que `title`. No se han configurado usuarios porque no se proporcionaron sus nombres.

Para cambios multirepositorio, crear una issue principal y asociar las subissues técnicas mediante la interfaz de GitHub. El campo de referencia no crea esa relación automáticamente. Los PR usan Closes para la issue técnica y Refs para la principal. La principal permanece abierta hasta integrar y validar los componentes.

El título y el formato de los criterios son convenciones: el formulario no valida su sintaxis. Los estados y fechas del Project se configuran aparte.
