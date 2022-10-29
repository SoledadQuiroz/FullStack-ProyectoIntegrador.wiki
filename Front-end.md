## Mejoras a realizar - Sprint 2

* **Modificar header - nav:**
    - **tarea**: Incluir “mi cuenta” y “login” en el header, en lugar del nav.
    - **solución**: se modifico la estructura del header, dividiéndolo en 2 partes (un div contiene el logo principal de la pagina y el otro las opciones 
      para acceder a "mi cuenta" y "login")

* **Modificar footer:**
    - **tarea**: Agregar mas información y mejorar el diseño en general.
    - **solución**: se añadió el isologo de la pagina y se agregaron algunos detalles para mejorar el diseño general.

* **Definir layout general:**
    - **tarea**:  Se debería definir una forma estándar para hacer el layout general de la pagina para que todos los elementos principales (header, nav y 
      footer) se visualicen en la misma proporción.
    - **solución**: el layout general se realiza con "grid-template-area" en conjunto con "grid-template-rows/columns" y los elementos de la pagina (header, 
      nav, etc) se alinean usando "grid-area".
        
* **Tarjetas de mi jardín:**
    - **tarea**: Las tarjetas deben mostrar el tiempo faltante para la cosecha del cultivo (similar a lo que se puede ver en el esquema de referencia).

* **Agregar sistema de validación en el formulario de registro / login:**
    - tarea: Esto se puede hacer usando expresiones regulares (RegEx) en JS o programando condiciones manualmente.