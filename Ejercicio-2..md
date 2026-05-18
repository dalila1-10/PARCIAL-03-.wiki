Ejercicio 2. 

from decimal import Decimal

total = Decimal("0")

while True:
    try:
        precio = Decimal(input("Ingrese el precio: "))
        if precio == 0:
            break
        total += precio
    except:
        print("Error: Ingrese solo números.")

print(f"Total a pagar: {total}")

Descripción del Ejercicio.

1. Importar Decimal
from decimal import Decimal se usa en lugar de float para evitar errores de redondeo y tener precisión exacta en el dinero.

2. Iniciar el total en cero
total = Decimal("0") comienza la cuenta en 0 con formato decimal.

3. Bucle infinito con while True
El programa pide precios una y otra vez hasta que el usuario escriba 0.

4. Capturar errores con try-except
Si el usuario escribe texto en vez de número, el programa no se cierra. Muestra el mensaje "Error: Ingrese solo números." y sigue corriendo.

5. Condición de salida
if precio == 0: break detiene el bucle cuando el usuario ingresa 0.

6. Mostrar total con f-string
print(f"Total a pagar: {total}") imprime el total acumulado al final.

