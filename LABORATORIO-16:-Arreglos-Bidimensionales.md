1) Escriba un algoritmo que calcule la suma de los elementos de la diagonal
principal de una matriz n × n.
![](https://github.com/Jhoselin826/FundComputaciones-OF20/blob/master/lab16/20200123_172756.jpg)
2) Escriba un algoritmo que permita sumar el número de elementos positivos y negativos de una matriz mxn.
![](https://github.com/Jhoselin826/FundComputaciones-OF20/blob/master/lab16/20200123_172831.jpg)
3)Una matriz m × m es simetrica si sus elementos satisfacen aij= aji a un algoritmo que determine si una matriz es o no simetrica.
Inicio 

I,j,i,[0-n]

matriz[n,n],i[0-n]

Para( i<-0 ; i<n ;i++) hacer

	<<”Ingrese los elementos de la fila “,+i

	Para ( j<-0; j<n ; j++) hacer

		<<”Ingrese el elemento en la posición” +i  “j ”, +j

		>>A[i,j]

	Fin_Para

Fin_Para

Para(i<-0; i<n; i++)  hacer

	Para(j<-0;j<n;j++) hacer

	  Si(matriz[i,j] == matriz[i,j]) entonces

		mensaje <-"La matriz SI es simétrica" 

	  Sino

		mensaje <-"La matriz NO es simétrica"

	  Fin_Si

        Fin_Para
Fin_Para

Fin