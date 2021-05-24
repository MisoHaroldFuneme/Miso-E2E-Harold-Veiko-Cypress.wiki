## ESTRATEGIAS USADAS
Se desarrollaron los 120 escenarios que usan las 3 estrategias:
- Pool de Datos a-priori.
  Para la generación de pruebas se utilizó **Cypress ** y para generar datos de prueba se utilizó **mockaroo** para generar datos a-priori por cada escenario de prueba. Los datos son almacenados en un archivo JSON que son consumidos por los escenarios.
- Pool de Datos aleatorio dinámico.
  Para la generación de pruebas se utilizó **Cypress** y para realizar 
- Escenario aleatorio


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