# Condicionales en Python
Para comenzar a hablar de los condicionales en Python tenemos que saber primeramente para que nos sirven los condicionales.

***
# ¿Para qué nos sirven los condicionales?
Los condicionales nos sirven para comparar valores (generalmente dos valores sean estos de tipo: entero, cadena o decimal) y darnos un resultado lógico es decir si estos son verdaderos o son falsos

Si el valor da un resultado verdadero la condición se cumple y se va ejecutar un determinado numero de acciones que estén dentro de la condición, por otra parte, si el valor nos da falso como resultado entonces puede ejecutarse un determinado numero de acciones que estén dentro de la condición falsa o bien no se puede ejecutar nada y finalizar el programa.

***
Una vez tenemos claro para que nos sirven los condicionales empezaremos a definir los condicionales que se pueden utilizar en Python

***
# if() else()
La sentencia if nos hace comparar entre dos datos la misma que nos permite ejecutar el programa dándonos **dos caminos posibles**: si el valor da un resultado verdadero la condición se cumple y se va ejecutar un determinado numero de acciones que estén dentro de la condición, por otra parte, si el valor nos da falso como resultado entonces puede ejecutarse un determinado numero de acciones que estén dentro de la condición falsa o bien no se puede ejecutar nada y finalizar el programa. Por ejemplo

`numero = 0`
`if numero > 0:`

     `print("El numero es positivo")`

`else`

     `print("El numero es negativo")`

***
# elif
La sentencia elif sirve como una union de varias condiciones, si la condicion no fuera ni verdadera ni falsa se usa la sentencia elif, es decir un if anidado para un mejor entendimiento se muestra un ejemplo

`numero = 0`

`if numero > 0:`

     `print("El numero es positivo")`

`elif numero==0:`

     `print("El numero es 0)`

`else`

     `print("El numero es negativo")`





