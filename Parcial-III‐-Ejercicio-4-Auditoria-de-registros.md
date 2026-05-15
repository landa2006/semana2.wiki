```python
for numero in range(1, 51):

    # Detener en 42
    if numero == 42:
        print("Brecha de seguridad detectada")
        break

    # Saltar múltiplos de 3
    if numero % 3 == 0:
        continue

    print(f"Procesando registro ID: {numero}")
```

Descripción

Este programa simula una auditoría de registros dentro de un sistema de seguridad.

Funcionamiento

El programa recorre registros del 1 al 50 utilizando un ciclo for. Los números múltiplos de 3 se consideran registros corruptos, por lo que se omiten usando continue. Cuando el sistema detecta el registro 42, se interpreta como una amenaza de seguridad y el programa se detiene inmediatamente utilizando break.

Funciones y estructuras utilizadas

* for: recorrer registros.
* range(): generar números del 1 al 50.
* if: validar condiciones.
* continue: omitir registros.
* break: detener el proceso.
* f-string: mostrar mensajes dinámicos.