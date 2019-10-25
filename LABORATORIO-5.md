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


DECLARACIÓN DE VARIABLES.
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