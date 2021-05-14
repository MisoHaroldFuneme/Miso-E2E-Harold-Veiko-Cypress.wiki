# Descripción de los pros y contras de las dos herramientas


## Kraken

# Pros
- Al tener los pasos pre configurados presenta una ventaja a la hora de generar los escenarios, ya que entre más desacoplados estén de la interfaz gráfica estos servirán a nivel general y sé ira enriqueciendo la granja de casos con los que cuenta la herramienta.
- Al presentar la posibilidad de uso de usuarios de forma paralela, permite realizar pruebas a aplicaciones enfrentando dos escenarios. Lo cual abre la oportunidad de probar aplicaciones de mensajería instantánea, o envío de datos de una forma muy eficaz
- Lugo de la configuración se presenta la herramienta muy amigable para crear escenarios, al mismo tiempo permite generar la documentación activa de forma clara gracias al lenguaje de especificación  Gherkin.

# Contras
- La configuración de la herramienta es muy compleja y depende mucho del sistema operativo, lo que dificulta la aceptación generalizada de la comunidad de desarrollo.
- Al obtener un error los logs que proporciona la herramienta no son muy claros o no representan una ayuda aceptable para encontrar la solución
- La documentación actual de la herramienta es muy poca y teniendo en cuenta que no es una herramienta comercial, consideramos fundamental que se mejore esta documentación para poder generar aceptación en la comunidad en general. 

## Cypress

# Pros
- Presenta una configuración muy fácil y una curva de aprendizaje muy baja, esto facilita la implementación y no hace necesarios profesionales con mucha experiencia
- La documentación que tiene la herramienta es muy concreta, completa y fácil de leer. Se presenta de entrada una suite de ejemplos muy asertivos e implementados, los cuales dan de entrada una idea clara de lo que se espera de las pruebas con esta herramienta.
- La rapidez con la que corren las pruebas (luego de la primera iteración) es muy rápida y su interfaz gráfica ayuda a la documentación entendimiento y regresión de cada paso, lo que genera una comprensión general de cada paso.
- La comunidad que tiene la herramienta es creciente y presta mucha ayuda a la hora de abordar la herramienta. Permite el aprendizaje rápido y fácil

# Contras
- Esta herramienta al parecer solo tiene soporte para Chrome lo cual puede hacerla poco eficiente para algunas aplicaciones o proyectos que exijan utilizar otros navegadores (No se logró hacer en Firefox ni Safari)
- No es muy bueno trabajando con aplicaciones web que presenten recargas de elementos o estados diferentes en una iteración en concreto.
- A veces toca volver a ejecutarlo o resetearlo lo que da la impresión de que esté el desarrollo en beta.
- Limita el lenguaje a JavaScript lo que limita el uso para profesionales en otros lenguajes. 
- 