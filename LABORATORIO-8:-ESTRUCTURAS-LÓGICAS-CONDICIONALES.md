3.10.1 Condicionales
# 1. Escriba instrucciones Si-Sino apropiadas para cada una de las siguientes condiciones:

a) Si un ángulo es igual a 90 grados, imprima el mensaje “El ángulo es un ángulo recto”; de lo contrario imprima el mensaje “El ángulo no es un ángulo recto”.

INICIO

//Declaración de variables

ang,i[0-n]

//Inicialización de variables

ang<-0

//Entrada de datos

<<"Ingrese el valor del ángulo"

>>ang

//Proceso

Si(ang>90) entonces

  >>"El ángulo es un ángulo recto", +ang

Sino
  >>"El ángulo no es un ángulo recto"

Fin_Si

b) Si la temperatura está por encima de 100 grados, despliegue el mensaje “arriba del punto de ebullición del agua”; de lo contrario despliegue el mensaje “abajo del punto de ebullición del agua”.

INICIO

//Declaración de variables

tem,i[0-n]

//Inicialización de variables

tem<-0

//Entrada de datos

<<"Ingrese el valor de la temperatura"

>>tem

//Proceso

Si(tem>100) entonces

  >>"arriba del punto de ebullición del agua", +tem

Sino
  >>"abajo del punto de ebullición del agua"

Fin_Si

c) Si el número es positivo, sume al número sumpos, sino sume el número a sumneg.

INICIO

//Declaración de variables

num,i[0-n]

//Inicialización de variables

num<-0

//Entrada de datos

<<"Ingrese el valor del numero positivo"

>>num

//Proceso

Si(num>1) entonces

  >>+num=num+numerossumpos

Sino
  >>+num=num+numerossumneg

Fin_Si

d) Si la pendiente es menor que 0.5, fije la variable flag en 0; de lo contrario fijar flag en 1.

INICIO

//Declaración de variables

pend,i[0-n]

flag,i[0-n]

//Inicialización de variables

pend<-0, flag<-0

//Entrada de datos

<<"Ingrese el valor de la pendiente"

>>pend

//Proceso

Si(pend<0.5) entonces

  >>p<0.5 "flag en 0"

Sino
  >>p>0.5 "flag en 1"

Fin_Si

e) Si la edad es mayor que 18, muestre el mensaje “La persona es mayor de edad”; en caso contrario, muestre “La persona es menor de edad”.

INICIO

//Declaración de variables

edad,i[0-n]

//Inicialización de variables

edad<-0

//Entrada de datos

<<"Ingrese la edad"

>>edad

//Proceso

Si(edad>18) entonces

  >>"La persona es mayor de edad", +edad

Sino

  >>"La persona es menor de edad"

Fin_Si

f) Si el ingreso es ‘F’, muestre el mensaje “Es una mujer”; en caso contrario, “Es un hombre”.

INICIO

//Declaración de variables

gene,i[0-n]

//Inicialización de variables

gene<-0

//Entrada de datos

<<"Ingrese el genero"

>>gene

//Proceso

Si(F=mujer) entonces

  >>"Es una mujer", +gene

Sino
  >>"Es un hombre"

Fin_Si

g) Si la diferencia entre voltios1 y voltios2 es menor que 0.001, fije la variable aprox en 0, de lo contrario calcule aprox como la cantidad (voltios1 − voltios2)/2.0.

INICIO

//Declaración de variables

voltio1,i[0-n]

voltio2,i[0-n]

//Inicialización de variables

voltio1<-0, voltio2<-0

//Entrada de datos

<<"Ingrese el valor del voltio 1"

>>voltio1

<<"Ingrese el valor del voltio 2"

>>+voltio2

//Proceso

Si(voltio1-voltio2<0.001) entonces

  >>"Valdra", +0

Sino
  >>(voltio1-voltio2)/2.0

Fin_Si

h) Si la frecuencia es superior a 60, despliegue el mensaje “La frecuencia es demasiado alta”.

INICIO

//Declaración de variables

frec,i[0-n]

//Inicialización de variables

frec<-0

//Entrada de datos

<<"Ingrese el valor de la frecuencia"

>>frec

//Proceso

Si(frec>60) entonces

  >>"La frecuencia es demasiado alta", +frec

Fin_Si

i) Si la diferencia entre temp1 y temp2 excede 2.4, calcule error como (temp1 − temp2) ∗ 0.01.

INICIO

//Declaración de variables

temp1,i[0-n]

temp2,i[0-n]

//Inicialización de variables

temp1<-0, temp2<-0

//Entrada de datos

<<"Ingrese el valor del temperatura uno"

>>temp1

<<"Ingrese el valor de la temperatura dos"

>>temp2

//Proceso

Si(temp1-temp2>2.4) entonces

  >>"Error",+(temp1-temp2>2.4)

Sino
  >>(temp1-temp2)*0.01

Fin_Si

j ) Si la diferencia entre teorico y experimental excede en 5, calcule error como (teorico − experimental) ∗ 100/teorico.

INICIO

//Declaración de variables

teorico,i[0-n]

experimental,i[0-n]

//Inicialización de variables

teorico<-0, experimental<-0

//Entrada de datos

<<"Ingrese el valor teorico"

>>teorico

<<"Ingrese el valor experimental"

>>experimental

//Proceso

Si(teorico-experimental>5) entonces

  >>"Error"

Sino
  >>(teorico-experimental)*100/teorico

Fin_Si

k) Si x es mayor que y y z es menor que 20, lea un valor para p.

INICIO

//Declaración de variables

x,i[0-n]

y,i[0-n]

z,i[0-n]

p,i[0-n]

//Inicialización de variables

x<-0, y<-0, z<-0, p<-0

//Entrada de datos

<<"Ingrese el valor de x"

>>x

<<"Ingrese el valor de y"

>>y

<<"Ingrese el valor de p"

>>p

//Proceso

Si(x>y)&&(z<20) entonces

  >>"Lea valor para p"

Fin_Si

l ) Si la distancia es mayor que 20 y es menor que 35, lea un valor para
tiempo.

INICIO

//Declaración de variables

distan,i[0-n]

//Inicialización de variables

distan<-0

//Entrada de datos

<<"Ingrese el valor de la distancia"

>>distan

//Proceso

Si(distan>20)&&(distan<35) entonces

  >>"Lea un valor para tiempo",+distan

Fin_Si

# 2.Haga un algoritmo que dada una fecha entre 01/01/1990 al 31/12/2010, determine si es correcta o incorrecta. Tenga en cuenta los años bisiestos.
Entrada: El día, mes y año de una fecha.
Salida: Deberá decir si la fecha ingresada es válida o no.

INICIO

//Declaración de variables

dia,i[0-n]

mes,i[0-n]

anio,i[0-n]

//Inicialización de variables

dia<-0, mes<-0, anio<-0

//Entrada de datos

<<"Ingrese el día"

>>dia

<<"Ingrese el mes"

>>mes

>>"Ingrese el año"

>>anio

//Proceso

Si(anio>1990) entonces

  Si (mes>=0)&&(mes<12) entonces

    Si (m=1)&(m=3)&(m=5)&(m=7)&(m=10)&(m=12) entonces

      Si(dia>=0)&(dia<=31)entonces

        >>"Fecha Correcta"

      Sino

        >>"Fecha Incorrecta"

      Fin_Si

      Si (m=4)&(m=6)&(m=9)&(m=11) entonce

        Si(dia>0)&(dia<=30) entonces

          >>"Fecha Correcta"

      Sino

          >>"Fecha Incorrecta"
          
      Fin_Si

      Si anio mod 4=0 & ((anio mod 100<>0) | (anio mod 400=0)) entonces

        Si (dia>=0) & (dia <=29)

          >>"Es un año bisiestro" 

        Sino

          >>"No es un año bisiestro"

       Fin_Si

       Si (m=2) entonces

         Si(dia>=0)&(dia<=28) entonces

           >>"Fecha Correcta" 

         Sino

           >>"Fecha Incorrecta"

        Fin_Si

        Fin_Si
       Fin_Si
      Fin_Si
    Fin_si
  Fin_Si
Fin_Si

  >>"El ángulo es un ángulo recto", +ang

Sino
  >>"El ángulo no es un ángulo recto"

Fin_Si

# 3. Haga un algoritmo que dado dos números determine si uno es divisor del otro.
Entrada: Dos números enteros.
Salida: Si el número menor es o no divisor del otro.
INICIO

//Declaración de variables

n1,i[0-n]

n2,i[0-n]

//Inicialización de variables

n1<-0, n2<-0

//Entrada de datos

<<"Ingrese el valor del Primer Número"

>>n1

<<"Ingrese el valor del Segundo Número"

>>n2

//Proceso

Si(n1/n2==0) entonces

  >>"El numero", +n1, "es divisor de:", +n2

Sino

  Si(n2/n1==0) entonces

  >>"El número",+n2 ,"es divisor de:",+n1

  Sino

  >>"Los números no son divisibles"

  Fin_Si

Fin_Si

# 4. Escriba un algoritmo para calcular el valor de la presión en libras por pulgada cuadrada (psi) de una onda descrita como sigue:Para tiempo, t, igual a o menor que 35 segundos, la presión es 0.46t psi,
y para tiempo mayor que 35 segundos la presión es 0.19t + 9.45 psi.
El programa deber´a pedir el tiempo como entrada y deber´a desplegar la presión como salida.
Entrada: El tiempo
Salida: Presión en psi.
 
INICIO

//Declaración de variables

pres,i[0-n]

t,i[0-n]

//Inicialización de variables

pres<-0, t<-0

//Entrada de datos

<<"Ingrese el valor del tiempo"

>>t

//Proceso

Si(t<=35) entonces

  >>+pres<-t*0.46

Sino
  >>"La presión es igual a:",+pres,"psi"

Fin_Si

Si(t>=35) entonces

  >>+pres<-(0.19*t)+9.45

Sino

  >>"La presión es igual a:", +pres,"psi"

Fin_Si

# 5. Construya un algoritmo que reciba como datos de entrada tres números enteros, y regrese como dato de salida un mensaje que diga si esos tres números enteros pueden ser las medidas de los lados de un triangulo rectángulo.
Entrada: Tres números enteros.
Ej: 4, 4, 4.
Salida: No pueden ser los lados de un triángulos rectángulo.

INICIO

//Declaración de variables

n1,i[0-n]

n2,i[0-n]

n3,i[0-n]

//Inicialización de variables

n1<-0, n2<-0, n3<-0

//Entrada de datos

<<"Ingrese el primer lado del triángulo"

>>n1

<<"Ingrese el segundo lado del triángulo"

>>>n2

<<"Ingrese el tercer lado del triángulo"

>>n3

//Proceso

Si(n1^2=(n2^2)+(n3^2)) entonces

  >>"Son lados de un triángulo rectángulo", +n1

Sino
  Si(n2^2=(n1^2)+(n3^2))

     >>"Son lados de un triángulo rectángulo", +n2

   Sino
      Si(n3^2=(n1^2)+(n2^2))

         >>"Son lados de un triángulo rectángulo", +n3
      Sino

         >>"No son lados de un triángulo rectángulo"

      Fin_Si

  Fin_Si

Fin_Si

# 7. Escriba un algoritmo que le pida al usuario que introduzca dos números. Si el primer número introducido es mayor que el segundo, el programa deberá imprimir el mensaje “El primer número es mayor”; de lo contrario deber´a imprimir
el mensaje “El primer número es menor”. Pruebe su algoritmo introduciendo los números 5 y 8 y luego usando los números 11 y 2. ¿Qué piensa que desplegará su algoritmo si los dos n´umeros introducidos son iguales? Pruebe este caso.

INICIO

//Declaración de variables

numeroUno,i[0-n]

numeroDos,i[0-n]

//Inicialización de variables

numeroUno<-0, numeroDos<-0

//Entrada de datos

<<"Ingrese el valor del primer número"

>>numeroUno

<<"Ingrese le valor del segundo número"

>>numeroDos

//Proceso

Si(numeroUno>numeroDos) entonces

  >>"El Primer Número es mayor", +numeroUno

Sino

  Si(numeroDos>numeroUno) entonces

  >>"El Primer Número es menor"

  Sino
    Si(numeroUno=NumeroDos) entonces

    >>"Ambos son iguales"

    Fin_Si

  Fin_si

Fin_Si

8. La tolerancia de componentes críticos en un sistema se determina por la aplicación de acuerdo con la siguiente tabla:

![](https://raw.githubusercontent.com/stevejr23/FundComputaciones-OF20/master/Laborario8y9/indice8.png)

INICIO

//Declaración de variables

tole,i[0-n]

//Inicialización de variables

tole<-0

//Entrada de datos

<<"Ingrese el valor de tolerancia"

>>tole

//Proceso

Si(tole<0.1) entonces

  >>"Exploración espacial", +tole

Sino

  Si(tole>=0.1)&(tole<1) entonces

  >>"Grado militar", +tole

  Sino
    Si(tole>=1)&(tole>10) entonces

    >>"Grado Comercial"

    Sino
       Si(tole>=10) entonces

       >>"Grado de Juguete"

       Fin_Si

    Fin_Si

  Fin_si

Fin_Si

# 10. Escriba un programa que lea tres enteros y emita un mensaje que indique si están o no en orden numérico.
Entrada: 3
Entrada: 2
Entrada: 5
Salida: Los números no están orden.
Entrada: 3
Entrada: 4
Entrada: 5
Salida: Los números si están orden.

INICIO

//Declaración de variables

n1,i[0-n]

n2,i[0-n]

n3,i[0-n]

//Inicialización de variables

n1<-0, n2<-0, n3<-0

//Entrada de datos

<<"Ingrese el valor del numero uno"

>>n1

<<"Ingrese el valor del numero dos"

>>n2

<<"Ingrese el valor del numero tres"

>>n3

//Proceso

Si(n1<n2) entonces

   Si n2<n3 entonces

      >>"Los números están en orden"

    Fin_Si

Sino
  >>"Los números están en desorden"

Fin_Si

***

//Inicialización de variables

n1<-0, n2<-0, n3<-0

//Entrada de datos

<<"Ingrese el valor del numero uno"

>>n1

<<"Ingrese el valor del numero dos"

>>n2

<<"Ingrese el valor del numero tres"

>>n3

//Proceso

Si(n1<n2) entonces

   Si n2<n3 entonces

      >>"Los números están en orden"

    Fin_Si

Sino
  >>"Los números están en desorden"

Fin_Si

# 11. Escriba una sentencia Si-Sino que clasifique un entero en una de las siguientes categorías y escriba un mensaje adecuado:
x <0     0≤ x ≤ 100     x > 100
Entrada: 5
Salida: El número es menor o igual que 100 y mayor o igual que 0.

Algoritmo

  Definir x como Entero

    Escribir "Ingrese un numero"

    leer x

    Si x < 0 Entonces

        Escribir "El numero " x " es menor que 0"

    SiNo
        Si x >= 0 && x <= 100 Entonces

            Escribir "El numero " x " es menor o igual que 100 y mayor o
                            igual que 0"

        SiNo

            Escribir "El numero " x " es mayor que 100"

        Fin_Si

    Fin_Si

FinAlgoritmo

# 14. Escriba un algoritmo que clasifique un entero leído del teclado de acuerdo a los siguientes puntos:
a) Si es 30 o mayor, o negativo, visualice un mensaje en ese sentido;
b) si es un numero primo, potencia de 2 o un número compuesto, visualice el mensaje correspondiente;
c) si es 0 o 1, muestre “cero” o “unidad”, según corresponda.
Entrada: 12
Salida: El número corresponde a la categoría B.

# 17. El costo de inscripción en un concurso de Algoritmia es de 100 000 pesos por inscripción de la universidad mas 5000 pesos por cada alumno participante. Si la universidad se inscribe con al menos 250 participantes, no se cobran los 100 000 pesos de inscripción del colegio. Haga un algoritmo que reciba como entrada el número de estudiantes que un colegio va a inscribir en un evento de olimpiadas y que calcule el monto del pago por la inscripción.
Entrada: 50
Salida: 350000
Entrada: 252
Salida: 1260000

# 18. Haga un programa que reciba como entrada tres números y diga si hay alguno que sea múltiplo de los otros dos; en caso afirmativo debe decir cuál es.
Entrada: 5, 3, 2
Salida: No
Entrada: 5, 20, 4
Salida: Si, 20

INICIO

//Declaración de variables

n1,i[0-n]

n2,i[0-n]

n3,i[0-n]

//Inicialización de variables

n1<-0, n2<-0, n3<-0

//Entrada de datos

<<"Ingrese el primer número"

>>n1

<<"Ingrese el segundo número"

>>>n2

<<"Ingrese el tercer número"

>>n3

//Proceso

Si(n1*2=n3) entonces

  >>"El número", +n1, "Es divisor de los otros 2 numeros"

Sino

  Si(n1*n3=n2)

     >>"El número", +n2, "es divisor de los otros dos números"

   Sino

      Si(n2*n3=n1) entonces

         >>"El número", +n3, "es divisor de los otros dos números"
      Sino

         >>"Ninguno de los números es un divisor para el resto"

      Fin_Si

  Fin_Si

Fin_Si