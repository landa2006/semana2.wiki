```python
from decimal import Decimal

total = Decimal("0")

while True:
    try:
        precio = input("Ingrese el precio del producto (0 para salir): ")

        monto = Decimal(precio)

        if monto == 0:
            break

        total += monto

    except ValueError:
        print("Error: Debe ingresar un número válido")

    except:
        print("Entrada inválida")

print(f"Total acumulado: ${total}")
```

Descripción

Este programa funciona como un sistema de cobro seguro que permite ingresar precios de productos y calcular un total acumulado con precisión bancaria.

Funcionamiento

El sistema utiliza un ciclo while para solicitar precios de manera continua. Con try-except, el programa evita errores cuando el usuario escribe texto en lugar de números. Además, se utiliza la clase Decimal para manejar montos con mayor precisión. El programa finaliza únicamente cuando el usuario ingresa el número 0.

Funciones y estructuras utilizadas

* while: repetir el proceso de ingreso de datos.
* try-except: manejar errores de entrada.
* Decimal: trabajar con números decimales precisos.
* if: validar condiciones.
* break: finalizar el programa.
* f-string: mostrar mensajes dinámicos.