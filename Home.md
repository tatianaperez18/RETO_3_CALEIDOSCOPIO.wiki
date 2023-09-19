# RETO_Nº_3_CALEIDOSCOPIO

### ALGORITMO PARA OBTENER NUMEROS PRIMOS
* pseudocódigo
 
```pseudocode
 [variables]
n : entero
i : entero
x : lista vacia numeros primos
inicio
 i := (2, n-1) 
  Mientras (i > n) hacer
    Si modulo (i % n) == 0 entonces
      eliminar
    sino
      enviar a la lista "x" de numeros primos
  Mientras (i = n) hacer 
      si modulo (i = n) entonces 
       enviar a la lista "x" de numeros primos
    i := i + 1
  Fin mientras
fin
```
* diagrama de flujo

```mermaid
graph TD;
 A(INICIO) --> B[numero n];
 B --> C;
 C[lista de 2 hasta n-1] --> D[i = 2];
 D --> E;
 E[lista vacía 'x' números primos] --> F{residuo de i/n es 0?};
 F -- Si --> G;
 F -- No --> H;
 G[eliminar] --> I;
 H[guardar en X] --> I;
 I[i=i+1] --> J{i mayor a n?};
 J -- Si --> F;
 J -- No --> k;
 k{i = n?} -- SI --> l[guardar en X];
 k -- NO --> M;
 l --> M([FIN]);
```
### ALGORITMO PARA HALLAR RAICES CUADRADAS
* pseudocódigo lo hice mediante metodo de heron
 
```pseudocode
 [variables]
n : entero
p : real
x(contador_iteraciones) : real
d : real
contador_iteraciones : entero
lim_max : real
inicio 
p = 0.0001
x0 = n/2
lim_max = 100
contador_iteraciones = 0
  mientras (d < p) entonces
       calcular (x1 = (x0 + a / x0) / 2)
		(d = (x1 - x0) 
   si modulo (d<p) entonces 
	fin mientras
   sino 
	x(contador_iteraciones) : x(contador_iteraciones + 1)
   si modulo (contador de iteraciones <= lim_max) entonces 
	escribir (error)
   sino
	x0 : x(contador iteraciones + 1)
  Fin mientras
fin
```
* diagrama de flujo

```mermaid
graph TD;
 A(inicio) --> B[numero n];
 B --> C;
 C[p = 0.0001] --> W[x0 = n/2];
 W --> D[lim.max = 100];
 D --> E
 E[contador.iteraciones = 0] --> F[x1 = 'x0 + a / x0'/ 2];
 F --> G;
 G[d = x1 - x0] --> H{d menor a p?};
 H -- SI --> I;
 H -- NO --> J;
 J[x0 = x'contador.iteraciones + 1'] --> K{contador.iteraciones MENOR O IGUAL A lim.max?};
 K -- SI --> L;
 K -- NO --> H;
 L[Escribir 'ERROR'] --> I(FIN);
```