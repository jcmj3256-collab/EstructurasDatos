# Sesión 1: Punteros (intercambiar dos variables)
 
**Fecha:** 16 de diciembre de 2026
**Tema:** 1 Punteros y memoria dinámica
 
## Lo que aprendí
 
### Paso por valor
C le pasa a la función una **copia** de cada valor. Si intercambio las copias, `x` y `y` no cambian, y las copias (junto con `temp`) mueren al terminar la función.
 
```c
void intercambiar(int a, int b) {   // no funciona
    int temp = a;
    a = b;
    b = temp;
}
```
 
### Operadores
 
| Escribo | Significa |
|---|---|
| `int *p;` | `p` es un puntero a `int` (guarda una dirección) |
| `&n` | la dirección de `n` |
| `p` | la dirección guardada |
| `*p` | lo que hay en esa dirección |
| `*p = 25;` | guarda 25 en la dirección que tiene `p` |
 
```text
        dirección    valor
   n      0x500      [ 10 ]
   p      0x600      [ 0x500 ]  ──▶ apunta a n
```
 
### Versión que sí funciona
 
```c
#include <stdio.h>
 
void intercambiar(int *a, int *b)
{
    int temp = *a;
    *a = *b;
    *b = temp;
}
 
int main(void)
{
    int x = 3, y = 7;
    intercambiar(&x, &y);
    printf("%d, %d\n", x, y);
    return 0;
}
```
 
## Errores que cometí
 
- Llamar `intercambiar(x, y)` sin `&`: la función espera direcciones.
- Escribir `b = *temp;` en lugar de `*b = temp;`: `temp` es un número, no una dirección.
- Olvidar `void` antes del nombre de la función.
 
## Cómo compilar
 
```bash
gcc -Wall intercambiar.c -o intercambiar
.\intercambiar.exe
```
 
## Pendiente para la próxima sesión
 
- [ ] Explicar con mis palabras **qué se intercambia**: ¿las direcciones o los valores?
- [ ] Predecir qué imprime `main` si la función hace `int *temp = a; a = b; b = temp;` y explicar por qué
- [ ] Reescribir `intercambiar` sin ayuda y sin ver estos apuntes
- [ ] Después: recorrer un arreglo con aritmética de punteros
 
