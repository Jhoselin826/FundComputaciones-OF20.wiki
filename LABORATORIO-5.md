# Primitivas Algorítmica.
## OBTENCIÓN DE PROMEDIOS.
ALGORITMO EN LENGUAJE NATURAL.
1. INICIO.
2. Ingresar la nota del Primer Bimestre.
3. Ingresar la nota del Segundo Bimestre.
4. Calcular el subtotal del promedio sumado la nota 1+ nota 2.
5. Calcular el total del promedio dividiendo el subtotal para 2.
6. presentar el promedio del ciclo del estudiante.
7. Final.

IDENTIFICACIÓN DE VARIABLES.

<table class="egt">
  <tr>
    <th scope="row">NOMBRE</th>
    <th>DESCRIPCIÓN</th>
    <th>TIPO DE DATO</th>
    <th>TIPO DE VARIABLE</th>
    <th>EXPRESIÓN CALCULO</th>
  </tr>
 <tr>
    <th>nota1</th>
    <td>Nota Primer Bimestre</td>
    <td> i[0-20]</</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>nota2</th>
    <td>Nota Segundo Bimestre</td>
    <td> i[0-20]</</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>subtotal</th>
    <td>Subtotal del Ciclo</td>
    <td>i[0-80]</td>
    <td>Proceso</td>
    <td>Subtotal-(nota1+nota2)</td> </tr>
  <tr>
    <th>total</th>
    <td>Promedio total del Ciclo</td>
    <td> i[0-40]</</td>
    <td>Proceso y Salida</td>
    <td>Total-(Subtotal/2)</td>
  </tr>
</table>


INICIO.

//Declaración de variables

  nota1,i[0-20]
  nota2,i[0-20]

  subtotal,i[0-80]

  total,i[0-40]

//Inicialización de variables

  nota1<-0,nota2<-0,subtotal<-0,total<-0

//Entrada de datos

  <<"Ingresar la nota del Primer Bimestre"

  >>nota1

  <<"Ingresar la nota del Segundo Bimestre"

  >>nota2

  Subtotal<-nota1+nota2

  Total<- Subtotal/2

  <<"El promedio total:",

  +nota1,+nota2,

  "Es:", +total

Final

### Conversion de Litos a Galones

ALGORITMO EN LENGUAJE NATURAL
1.Inicio.

2.Ingrese el valor 1

3.Ingrese el valor 2 

4.Ingrese el valor 3

5.Calcular el valor de la incógnita con una regla de tres

6.Final 

IDENTIFICACIÓN DE VARIABLES

<table class="egt">
  <tr>
    <th scope="row">NOMBRE</th>
    <th>DESCRIPCIÓN</th>
    <th>TIPO DE DATO</th>
    <th>TIPO DE VARIABLE</th>
    <th>EXPRESIÓN CALCULO</th>
  </tr>
 <tr>
    <th>valor1</th>
    <td>Valor del primero</td>
    <td> d[0-n]</</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>valor2</th>
    <td>Valor del segundo</td>
    <td> d[0-n]</</td>
    <td>Entrada</td>
    <td></td>
  </tr>
  <tr>
    <th>Total</th>
    <td>Incógnita X</td>
    <td>d[0-n]</td>
    <td>Proceso y salida</td>
    <td>X(valor3*valor2)/valor1</td> 
  </tr>
</table>
 
ALGORITMO ORIENTADO A DATOS.
1.Inicio.

2.valor1 ,d[0-n]

3.valor2 ,d[0-n]

4.valor3, d[0-n]

5.Total, d[0-n]

6.Final.

DECLARACIÓN DE VARIABLES.

Inicio

//Declaración de variables

valor1, d [0-n]

valor2, d [0-n]

valor3, d [0-n]

total, d [0-n]

//Inicialización de variables

valor1<-0, valor2<-0, valor3<-0, total<-0

//Entrada de datos

<< “Ingresar el Valor 1”

>> valor1

<< “Ingresar el Valor 2”

>> valor2

<< “Ingresar el Valor 3”

>> valor3

Respuesta<-(valor 3*valor2)/valor1

<< “La conversión de litros a galones:”

+valor1,+valor2,+valor3,

“Es:”,+total

Final  



