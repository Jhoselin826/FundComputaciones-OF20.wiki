# Ejercicio 1:
## Creación de un correo electrónico.
<table class="egt">
  <tr>
    <th scope="row">NRO.PASOS</th>
    <th>NOMBRE DE VARIABLE</th>
    <th>DESCRIPCIÓN</th>
    <th>TIPO DE VARIABLE</th>
    <th>DOMINIO</th>
  </tr>
  <tr>
    <th>1.</th>
    <td>Inicio</td>
    <td></td>
    <td></td>
    <th></th>
  </tr>
  <tr>
    <th>2.</th>
    <td>nombres</td>
    <td>Nombres del Usuario</td>
    <td>Cadena</td>
    <td>x(30)[{A-Z},{a-z},{BS}]</td>
  </tr>
  <tr>
    <th>3.</th>
    <td>apellidos</td>
    <td>Apellidos del Usuario</td>
    <td>Cadena</td>
    <td>x(40)[{A-Z},{a-z},{BS}]</td>
  </tr>
  <tr>
    <th>4.</th>
    <td>sexo</td>
    <td>Sexo del Usuario</td>
    <td>Cadena</td>
    <td>x(10)[{A-Z},{a-z}]</td>
  </tr>
  <tr>
    <th>5.</th>
    <td>celu</td>
    <td>Número de celular</td>
    <td>cadena</td>
    <td>x(12)[1{593},9{0-9}]</td>
  </tr>
  <tr>
    <th>6.</th>
    <td>pais</td>
    <td>Lugar donde vive</td>
    <td>Cadena</td>
    <td>x(20)[{A-Z},{a-z},{BS}]</td>
  </tr>
  <tr>
    <th>7.</th>
    <td>correo</td>
    <td>Correo a usar del usuario</td>
    <td>Cadena</td>
    <td>x(15)[{A-Z},{a-z},{1-n},{@}]</td>
  </tr>
  <tr>
    <th>8.</th>
    <td> contra </td>
    <td>Contraseña del correo</td>
    <td>Cadena</td>
    <td>x(16)[{A-Z},{a-z}{1-n}]</td>
  </tr>
  <tr>
    <th>9.</th>
    <td> Fin </td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>

# Ejercicio 2:
## Regla de tres simple.

<table class="egt">
  <tr>
    <th scope="row">NOMBRE DE LA VARIABLE</th>
    <th>DESCRIPCIÓN</th>
    <th>TIPO DE DATO</th>
    <th>TIPO DE VARIABLE</th>
    <th>DOMINIO</th>
  </tr>
  <tr>
    <th>Q</th>
    <td>Valor de la variable 1</td>
    <td>Decimal</td>
    <td>Entrada</td>
    <td>d(0-n)</td>
  </tr>
  <tr>
    <th>R</th>
    <td>Valor de la variable 2</td>
    <td>Decimal</td>
    <td>Entrada</td>
    <td>d(0-n)</td>
  </tr>
  <tr>
    <th>S</th>
    <td>Valor de la variable 3</td>
    <td>Decimal</td>
    <td>Entrada</td>
    <td>d(0-n)</td>
  </tr>
<tr>
    <th>Establecer Proporcionalidad</th>
    <td>Establecer la proporcionalidad entre A y B</td>
    <td></td>
    <th></th>
    <th>Q-></th>
  </tr>
  <tr>
    <th>Se calcula T</th>
    <td>Encontrar el valor de T multiplicando (R) por (S) dividiendolo para (Q)</td>
    <td>Decimal</td>
    <td>Proceso</td>
    <td>(R+S)/Q->T</td>
  </tr>
  <tr>
    <th>Presentar Resultado</th>
    <td>Obtener el valor final de T</td>
    <td>Decimal</td>
    <td>Salida</td>
    <td>d(0-n)</td>
  </tr>
</table>