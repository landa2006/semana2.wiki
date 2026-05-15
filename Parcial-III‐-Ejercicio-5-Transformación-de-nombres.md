```python
nombre = input("Ingrese su nombre completo: ")

# Convertir a lista
lista_nombre = nombre.split()

# Invertir usando slicing
lista_invertida = lista_nombre[::-1]

# For anidado
for palabra in lista_invertida:

    letras = ""

    for letra in palabra:
        letras += letra + "."

    print(letras[:-1])
```

Descripción

Este programa transforma el nombre completo del usuario invirtiendo el orden de las palabras y separando cada letra mediante puntos.

Funcionamiento

El programa solicita el nombre completo del usuario y utiliza .split() para convertir el texto en una lista. Luego, mediante slicing con [::-1], invierte el orden para mostrar primero el apellido y después el nombre. Finalmente, utiliza un for anidado para recorrer cada letra e imprimirlas separadas por puntos.

Funciones y estructuras utilizadas

* input(): solicitar datos al usuario.
* split(): dividir el texto en palabras.
* slicing: invertir el orden de la lista.
* for anidado: recorrer palabras y letras.
* concatenación: unir letras con puntos.