```python
etiqueta = input("Ingrese la etiqueta de rastreo: ")

if etiqueta == "" or etiqueta is None:
    print("Error: Entrada inválida")
    exit()

# Slicing
inicio = etiqueta.find("-") + 1
fin = etiqueta.rfind("-")

categoria = etiqueta[inicio:fin]

print("Categoría:", categoria)

mensaje = "Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional"

print(mensaje)
```


Descripción

Este programa simula el sistema de rastreo de paquetes de una empresa de envíos. El usuario ingresa una etiqueta con información del paquete y el sistema analiza los datos ingresados.

Funcionamiento

El programa primero valida que el usuario no deje vacío el campo de entrada. Luego, utilizando slicing, extrae la categoría del paquete desde la etiqueta de rastreo. Finalmente, utiliza un operador ternario para identificar si la ruta es local o internacional según el país indicado al final del código.

Funciones y estructuras utilizadas

* input(): solicitar datos al usuario.
* if: validar condiciones.
* slicing: extraer una parte específica del texto.
* endswith(): verificar cómo termina una cadena.
* Operador ternario: tomar decisiones en una sola línea.
