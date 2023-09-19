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
 j -- No --> k;
 k{i = n?} -- SI --> l[guardar en X];
 k -- NO --> M;
 l --> M([FIN]);
```

