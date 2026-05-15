```python
temperaturas = []

# Solicitar temperaturas
for i in range(5):
    temp = int(input(f"Ingrese temperatura {i+1}: "))
    temperaturas.append(temp)

# Evaluar temperaturas
for temperatura in temperaturas:

    match temperatura:

        case 0:
            print("Alerta: Punto de Congelación")

        case 100:
            print("Alerta: Punto de Ebullición")

        case _:
            mensaje = (
                "Estado: Estable" if 10 <= temperatura <= 30 else "Estado: Crítico"
            )

            print(mensaje)
```

Descripción

Este programa simula el análisis de temperaturas enviadas por un sensor industrial para identificar diferentes estados y alertas.

Funcionamiento

El usuario ingresa 5 temperaturas que se almacenan en una lista. Luego, mediante un ciclo for y la estructura match-case, el programa evalúa cada temperatura para detectar puntos de congelación, ebullición o estados normales y críticos utilizando un operador ternario.

Funciones y estructuras utilizadas

* for: recorrer la lista de temperaturas.
* list: almacenar datos.
* match-case: evaluar diferentes casos.
* Operador ternario: determinar estados.
* if: validar rangos de temperatura.
* append(): agregar elementos a la lista.