# ¿Cómo  ingresar datos por teclado en Python?

***

En la presente wiki se plasma el desarrollo de una ardua investigación que busca dar respuesta a la interrogante antes planteada la misma que es: ¿Cómo ingresar datos por teclado en Python?, para ello se investigó, analizó y resumió la información recolectada en el vasto internet y los frutos de dicha consulta son los siguientes:

***


![image](https://user-images.githubusercontent.com/115769565/204280614-9d17e9f9-89a6-4a99-828f-35293a49d1cd.png)

***

# **Input()**
En el lenguaje de programación Python, para ingresar datos de tipo **cadena** se utiliza la palabra reservada **Input()** la misma que desempeña el rol de pedir por teclado un dato del usuario y mientras este no sea ingresada el programa no avanzara. Por ejemplo

nombre = Input("Ingrese su nombre")

Como podemos ver en el ejemplo antes planteado se esta pidiendo el nombre por teclado ya que **nombre** esta definida como una variable de tipo cadena y esto permitirá el ingreso del nombre requerido por el usuario **por teclado**, agregado a esto el Input tiene una estructura simple **Input** la misma que consta de la palabra reservada **"Input"** y **()** los paréntesis los mismos que muestran un mensaje por pantalla, en este caso muestran el mensaje **"Ingrese su nombre"** 

***
# **Int(Input())**
Una ves indagado como pedir por teclado datos de tipo cadena, es necesario saber como ingresar **datos de tipo entero** y la verdad es muy similar a pedir datos de tipo cadena ya que también se usa el **Input()** lo único que se agrega es **Int()** esto para guardar los datos de una variable en forma numérica entonces la sentencia quedaría de la siguiente forma **Int(Input())**. Por ejemplo

numero = Int(Imput("Ingrese un número))

Como podemos ver en el ejemplo antes planteado se esta pidiendo un **valor numérico** por teclado y guardar en la variable **numero**, se pude notar una gran semejanza en la sintaxis para pedir valores de tipo numérico con la sintaxis para pedir datos de tipo cadena ya que la funcionalidad de **Int(Input())** es transformar la cadena en un dato de tipo **Int** es decir, la palabra reservada **Int** hace referencia a los valores enteros y **()** los paréntesis son los que retienen lo que se va a transformar a un valor entero.

***
# **Float(Input())**
Una ves indagado como pedir por teclado datos de tipo cadena y enteros, es necesario saber como ingresar **datos de tipo decimal** y la verdad es muy similar a los dos anteriores ya que también se usa el **Input()** lo único que se agrega es **Float()** esto para guardar los datos de una variable en **forma numérica decimal** entonces la sentencia quedaría de la siguiente forma **Float(Input())**. Por ejemplo

decimal = Float(Imput("Ingrese un número decimal))

Como podemos ver en el ejemplo antes planteado se esta pidiendo un **valor numérico decimal** por teclado y guardar en la variable **decimal**, se pude notar una gran semejanza en las sintaxis antes mencionadas ya que la funcionalidad de **Float(Input())** es transformar la cadena en un dato de tipo **Float** es decir, la palabra reservada **Float** hace referencia a los valores decimales y **()** los paréntesis son los que retienen lo que se va a transformar a un valor decimal.
***
