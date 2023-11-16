
***
 **La Regla de 1/3 de Simpson**

Método de integración para calcular integrales definidas donde se conectan grupos sucesivos de tres puntos sobre la curva mediante parábolas de segundo grado. A las fórmulas que resultan de calcular la integral bajo estos polinomios se les llama Reglas de Simpson. Se utiliza la fórmula

:
En donde:
corresponde a:
Un ejemplo de aproximación es el siguiente:
Utilizando los conceptos expuestos anteriormente debe:
1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función . Se recomienda analizar lo
siguiente:
1. El tipo de dato que devolverá la función integracion
2. ¿Cuáles son los parámetros que recibe la función?
2. Aproxima el valor de las siguientes integrales definidas usando la función
integracion creada en el paso 1.
∫
b
a
f (x)d x ≅ (b − a) f (a) + 4f ( ̄x) + f (b)
6
 ̄x  ̄x = a + b
2
I = ∫
5
3
= (−x 2 + 8x − 12)d x ≅ 7.33
f (x)


![image](https://github.com/sebastianmend/Trabajo-de-consulta/assets/130588370/4972df0d-9e86-4c6e-9287-5ddefce7ffae)
En donde:

![image](https://github.com/sebastianmend/Trabajo-de-consulta/assets/130588370/a8ad6231-d70b-4e2b-b34e-2d59a4e6dbd9)
