# El método Simpson

El método de Simpson es una técnica numérica utilizada para aproximar el valor de una integral definida, es decir, para calcular la acumulación de una función continua en un intervalo dado. El método de Simpson es particularmente efectivo para funciones suavemente curvadas y proporciona resultados más precisos que otros métodos numéricos, como la regla del trapecio, en muchas situaciones.

Dicho Método cuenta con la siguiente Fórmula:

![image](https://github.com/SamuelRe17/Consulta/assets/116181899/93f97240-48dd-4c29-be45-b0c769b28d12)

# PROGRAMA EN SCALA
## Función de integración
```scala
def integracion(a: Double, b: Double, f: Double => Double): Double = 
  val xmed = (a + b)/2
  val res = (b-a) * (f(a) + 4 * f(xmed) + f(b)) / 6
  res
```
Esta función utiliza la regla de Simpson para aproximar la integral definida de una función dada en un intervalo dado [a, b].
En xmed calcula el punto medio del intervalo, almacenándolo en la variable xmed.
## Función de calculo de error
```scala
def cerror(re: Double, ro: Double): Double = 
  val calculoerror = math.abs(re - ro)
  calculoerror
```

Dicha función calcula el error del resultado que se espera al integrar, restando el valor que se obtiene y se guarda en res(n). A dicho resultado se tiene que obtener el valor absoluto para que el valor no sea negativo

## Composición de funciones de integración

```scala
def f(n)(x: Double): Double = //funcion
val res(n)= integracion(a,b,f(n))
val error(n)=cerror(resultadoesperado,res(n))
```

Dicha función definida es la forma o composición de las diferente integrales que se ha pedido, f(n) es una función que recibe un parámetro x de tipo Double, el cual es la variable independiente de las funciones y nos da un Double, luego se ubica la función.

luego en res(n) se llama a la función integración y se le asigna los intervalos a, b y la función f(n), de esta manera nos da un valor que se almacena en val res(n)

Por último en error(n) se llama a cerror función que calcula el error, y se le asigna los parámetros "el resultado esperado" y "resultado obtenido"

