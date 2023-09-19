# RETO_Nº_3_CALEIDOSCOPIO

### ALGORITMO PARA OBTENER NUMEROS PRIMOS
* pseudocódigo
 
```pseudocode
 [variables]
n : entero
i : entero
x : lista vacía números primos
inicio
 i := 2 
  Mientras (i > n) hacer
    Si modulo (i % n) == 0 entonces
      eliminar
    sino
      enviar a la lista "x" de números primos
  Mientras (i = n) hacer 
      si modulo (i = n) entonces 
       enviar a la lista "x" de números primos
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
* pseudocódigo lo hice mediante método de Herón
 
```pseudocode
 [variables]
n : entero
p : real
x(contador.iteraciones) : real
d : real
contador.iteraciones : entero
lim.max : real
inicio 
 p : = 0.0001
  x0 : = n/2
   lim.max : = 100
    contador.iteraciones : = 0
   calcular: (x'contador.iteraciones + 1' = ( x'contador.iteraciones' + a )/ x''contador.irtraciones'' )/ 2)
              (d = (x'contador.iteraciones + 1' - x'contador.iteraciones')
  mientras (d < p) hacer 
   si modulo (d<p) entonces 
	fin mientras
   sino 
	x(contador.iteraciones) : x(contador.iteraciones + 1)
   si modulo (contador.iteraciones <= lim.max) entonces 
	escribir (error)
   sino
	x(contador.iteraciones) : x(contador iteraciones + 1)
  Fin mientras
fin
```
* diagrama de flujo

```mermaid
graph TD;
 A(inicio) --> B[numero n];
 B --> C;
 C[p = 0.0001] --> W[x'contador.iteraciones' = n/2];
 W --> D[lim.max = 100];
 D --> E
 E[contador.iteraciones = 0] --> F[x'contador.iteraciones + 1' = '' x'contador.iteraciones' + a '/ x''contador.irtraciones'' '/ 2];
 F --> G;
 G[d = x'contador.iteraciones + 1' - x'contador.iteraciones'] --> H{d menor a p?};
 H -- SI --> I;
 H -- NO --> J;
 J[x0 = x'contador.iteraciones + 1'] --> K{contador.iteraciones MENOR O IGUAL A lim.max?};
 K -- SI --> L;
 K -- NO --> H;
 L[Escribir 'ERROR'] --> I(FIN);
```