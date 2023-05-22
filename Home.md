# Estrategia de pruebas: Generación de datos

## Puntos importantes:
1. Para la estrategia de pruebas de esta semana se rediseño la solución aplicando el patrón Page Object, logrando abstraer la implementación de cada uno de los escenarios de prueba de la implementación del uso de cypress, para facilitar la identificación de cada uno de los pasos y la aplicación de cada una de las estrategias descritas a continuación.

## A priori:
En la estrategia de pruebas realizada en la semana 7 sobre el software Ghost se utilizó una estrategia de generación de datos a priori en la que el pool de datos fue compuesto por objetos .json y datos en crudo sobre el código, donde se utilizan estructuras propias del lenguaje de programación cómo: Arreglos, Objetos, cadenas de texto y valores numéricos. Este conjunto de datos tiene la particularidad de ser constante así que las pruebas bajo esta estrategia siempre tomaran los mismos datos. Los objetos json mencionados fueron importados dentro del código principal dónde se definen los escenarios de prueba, se realiza una iteración sobre los datos y se ejecutan los escenarios de pruebas. En cuanto a los datos definidos dentro del código funcionan de manera similar pues el contenedor principal son arreglos sobre los que se iteran para ejecutar varias veces el mismo escenario de prueba. 


## Pseudo Aleatorio: 
La estrategia pseudo aleatorio es una combinación de la estrategia que combina la primer estrategia: A priori con variaciones en los datos con el objetivo de probar diferentes escenarios y comportamientos de la aplicación. Las pruebas también se ejecutan por medio de iteraciones sobre los conjuntos de datos y en cada iteración se realizan modificaciones sobre los datos de entrada. Existen casos particulares en los que los que el orden de ejecución de los pasos se realiza de manera aleatoria utilizando algoritmo de Fisher-Yates.


## Aleatorio:
La última estrategia utilizada, es la estrategia de datos aleatoria en donde se utilizaron datos generados a partir de la librería faker [faker](https://fakerjs.dev/guide/). En el proceso de generación de datos se utilizaron valores de tipo numérico, cadenas de texto, objetos y arreglos. La manera de integrar la librería dentro del repositorio, fue instalar la librería usando el comando `npm install @faker-js/faker --save-dev` o `yarn add @faker-js/faker --dev`. Luego de esto realizar la importación de la librería dentro del código, utilizando el fragmento de codigo: `import { faker } from '@faker-js/faker';` 