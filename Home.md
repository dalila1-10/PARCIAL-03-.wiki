Ejercicio 1.
# Solicitar etiqueta al usuario
etiqueta = input("Ingrese la etiqueta de rastreo (formato AÑO-CATEGORÍA-PAÍS): ")

# Validación de seguridad: entrada vacía o None
if not etiqueta:
    print("Error: La etiqueta de rastreo no puede estar vacía.")
else:
    # Extraer categoría con slicing puro usando find() para ubicar los guiones
    guion1 = etiqueta.find("-")
    guion2 = etiqueta.find("-", guion1 + 1)
    categoria = etiqueta[guion1 + 1:guion2]
    print(f"Categoría: {categoria}")

    # Operador ternario: Ruta Local si termina en SV, sino Ruta Internacional
    ruta = "Ruta Local" if etiqueta[-2:] == "SV" else "Ruta Internacional"
    print(ruta)


Descripción del Ejercicio.

1. Entrada del usuario
Se usa input() para pedir la etiqueta de rastreo.

2. Validación de seguridad
if not etiqueta: verifica si la entrada está vacía. Si es así, muestra error y termina.

3. Encontrar guiones con find()

· guion1 encuentra el primer guion.
· guion2 encuentra el segundo guion empezando después del primero.

4. Extraer categoría con slicing
etiqueta[guion1 + 1:guion2] extrae lo que está entre los dos guiones.

5. Operador ternario para la ruta
etiqueta[-2:] toma las últimas 2 letras. Si es "SV" imprime "Ruta Local", si no "Ruta Internacional".

