#  Operadores lógicos
Existen tres operadores lógicos: and, or, y not. La semántica (significado) de estos operadores es similar a sus significados en inglés (en español “y”, “o” y “no”). Por ejemplo, x > 0 and x < 10 es verdadero sólo si x es mayor que 0 y menor que 10.

n % 2 == 0 or n % 3 == 0 es verdadero si cualquiera de las condiciones es verdadera, o sea, si el número es divisible por 2 o por 3.

Finalmente, el operador not niega una expresión booleana, de forma que not(x > y) es verdadero si (x > y) es falso, o sea, si x es menor o igual que y.


##  Operadores lógicos: Devuelven un bool.
Operador	Descripción	Ejemplo
and	¿se cumple a y b?	r=True and False # r es False
or	¿se cumple a o b?	r=True o False # r es True
not	No a	r=not True #r es False

Es verdadero solo si ambos valores lo son Es verdadero si alguno de los valores lo es Es verdadero si el valor A es falso.

## Operadores relacionales: comparan dos expresiones y devuelven un bool.
Operador	Descripción	Ejemplo
==	¿Son iguales a y b?	r=5==3 # r es False
!=	¿Son distintos a y b?	r=5!=3 # r es True
<	¿Es a menor que b?	r=5<3 # r es False
>	¿Es a mayor que b?	r=5>3 3 r es True
<=	¿Es a menor o igual que b?	r=5<=5 # r es True
>=	¿Es a mayor o igual que b?	r=5>=3 # r es True

## Operadores aritméticos: de números reales y enteros.
Operador	Descripción	Ejemplo
+	Suma	r=3+2 # r es 5
-	Resta	r=4-7 # r es -3
-	Negación	r=-7 # r es -7
*	Multiplicación	r=2*6 # r es 12
**	Exponente	r=2**6 # r es 64
/	División	r=3.5/2 # r es 1.75
//	División Entera	r=3.5//2 r es 1.0
%	Módulo	r=7%2 # r es 1

Nota. Algunos operadores sirven para tipo str también, por ejemplo 'Py' + 'thon', se corresponde con el string 'Python'. En este caso decimos que el operador + está sobrecargado.
### Bibliografía.

* https://www.fing.edu.uy/inco/cursos/fpr/wiki/index.php/Operadores_en_Python

* http://www.openbookproject.net/thinkcs/archive/python/spanish2e/cap04.html

* https://www.codigofuente.org/operadores-en-python/


