Ejercicio 5.

nombre = input("Ingrese su nombre completo (Nombre Apellido): ")

# Convertir a lista y luego invertir con slicing
lista = nombre.split()
invertida = lista[::-1]

# Bucle anidado para formatear con puntos
for palabra in invertida:
    for letra in palabra:
        print(letra, end=".")
    print()

Descripción del Ejercicio.

1. Pedir el nombre
El usuario escribe su nombre y apellido, por ejemplo: Ana Lopez.

2. Separar en lista
split() divide el nombre en partes donde hay espacios. Queda así: ["Ana", "Lopez"].

3. Invertir el orden
[::-1] le da la vuelta a la lista. Queda: ["Lopez", "Ana"]. El apellido aparece primero por privacidad.

4. Primer bucle: recorre cada palabra
Primero toma "Lopez", luego "Ana".

5. Segundo bucle: recorre cada letra
Va letra por letra y las imprime separadas por un punto con end=".".

6. Salto de línea
print() vacío al final de cada palabra para separar apellido y nombre.

