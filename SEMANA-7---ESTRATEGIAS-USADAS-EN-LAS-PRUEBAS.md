
**# IMPORTANTE!**

Tenga en cuenta que para ingresar a las plataformas, se debe ingresar las siguientes credenciales
* Github
  user: misoharoldfuneme@gmail.com
  password: Miso-pruebas%2021
* Mockaroo
  user: misoharoldfuneme@gmail.com
  password: Miso-pruebas%
* Jira
  user: misoharoldfuneme@gmail.com
  password: Miso-pruebas%
* Correo
  mail: misoharoldfuneme@gmail.com
  password: Miso-pruebas%

**# RECOMENDACION**

Teniendo en cuenta que la aplicación GHOST permite 100 peticiones, recomendamos ejecutar los escenarios por grupo (ejemplo: Positivos a-priori, Positivos a-priori random o Positivos escenarios aleatorios)


## ESTRATEGIAS USADAS
Se desarrollaron los 120 escenarios que usan las 3 estrategias:
1. **Pool de Datos a-priori:**
  Para la generación de pruebas se utilizó **Cypress** y para generación de Datapool a-priori se utilizó **mockaroo**, generando un esquema por cada escenario. Los datos obtenidos son almacenados en un archivo JSON que son consumidos por los escenarios. 
Como ejemplo los archivos JSON los puede ver en:


![Json Mockaroo](https://github.com/MisoHaroldFuneme/Miso-E2E-Harold-Veiko-Cypress/blob/main/mockaroo.PNG)

    Esquemas generados por Mockaroo https://mockaroo.com/schemas

2. **Pool de Datos aleatorio dinámico:**
  Para la generación de pruebas se utilizó **Cypress** y para obtener los datos aleatorios se utilizó APIs generadas en **mockaroo**, estas se consumieron desde un archivo JS utilizando la **librería axios** que permitió generar las peticiones y validar los CORS (Las APIs quedaron expuestas con el usuario de Mockaroo).

    APIs generadas en Mockaroo https://mockaroo.com/apis

3. **Escenario aleatorio:**
  Para la generación de pruebas se utilizó **Cypress** y para obtener los datos cada vez que se ejecute una prueba se utilizó **faker**.

Para las 3 estrategias se realizaron pruebas de escenarios negativos y positivos, como se puede apreciar en la siguiente imagen:

![Estructura de los 3 escenarios](https://github.com/MisoHaroldFuneme/Miso-E2E-Harold-Veiko-Cypress/blob/main/escenarios.PNG)


# SISTEMA DE REGISTRO DE INCIDENCIAS
En el siguiente link se puede apreciar las incidencias encontradas:

https://team-1618174103572.atlassian.net/jira/software/c/projects/PRB/issues/?filter=allissues

Las credenciales son:

     user: misoharoldfuneme@gmail.com

     password: Miso-pruebas%

# EJECUCION DE CYPRESS
Para la ejecución de cypress es necesario modificar el archivo **cypress.json** en:
![Configuracion de cypress.json](https://github.com/MisoHaroldFuneme/Miso-E2E-Harold-Veiko-Cypress/blob/main/ConfigCypress.PNG)

- Modificar el puerto de la web ghost, esto se realiza en **baseUrl**.
- Modificar el usuario por el que tienen registrado en ghost, esto se realiza en **user**.
- Modificar el password del usuario configurado en el paso anterior, esto se realiza en **password**.

