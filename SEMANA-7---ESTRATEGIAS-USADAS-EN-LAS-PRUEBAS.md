## ESTRATEGIAS USADAS
Se desarrollaron los 120 escenarios que usan las 3 estrategias:
- **Pool de Datos a-priori:**
  Para la generación de pruebas se utilizó **Cypress** y para generar datos de prueba se utilizó **mockaroo** para generar datos a-priori por cada escenario de prueba. Los datos son almacenados en un archivo JSON que son consumidos por los escenarios.
- **Pool de Datos aleatorio dinámico:**
  Para la generación de pruebas se utilizó **Cypress** y para obtener los datos aleatorios se utilizó  **mockaroo** y así poder tener datos aleatorios dinámicos a través del consumo de un API.
- **Escenario aleatorio:**
  Para la generación de pruebas se utilizó **Cypress** y para obtener los datos cada vez que se ejecute una prueba se utilizó **faker** .

Para las 3 estrategias se realizaron pruebas de escenarios negativos y positivos, como se puede apreciar en la siguiente imagen:

![Estructura de los 3 escenarios](https://github.com/MisoHaroldFuneme/Miso-E2E-Harold-Veiko-Cypress/blob/main/escenarios.PNG)