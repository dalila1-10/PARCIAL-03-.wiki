Ejercicio 3 
lecturas = []

# Solicitar 5 lecturas
for i in range(5):
    temp = int(input(f"Ingrese la lectura {i+1}: "))
    lecturas.append(temp)

# Evaluar cada lectura con match-case
for temp in lecturas:
    match temp:
        case 0:
            print("Alerta: Punto de Congelación")
        case 100:
            print("Alerta: Punto de Ebullición")
        case _:
            print("Estado: Estable" if 10 <= temp <= 30 else "Estado: Crítico")

Descripción del Ejercicio 

1. Crear lista vacía
lecturas = [] guarda todas las temperaturas que ingrese el usuario.

2. Bucle para pedir 5 lecturas
for i in range(5): repite 5 veces la pregunta. Cada valor se convierte a entero con int() y se agrega a la lista con append().

3. Evaluar con match-case
match temp: revisa cada temperatura una por una.

4. Caso 0
Si la temperatura es 0, imprime "Alerta: Punto de Congelación".

5. Caso 100
Si es 100, imprime "Alerta: Punto de Ebullición".

6. Caso por defecto (_)
Para cualquier otro valor, usa un operador ternario:

· Si está entre 10 y 30 → "Estado: Estable"
· Si está fuera de ese rango → "Estado: Crítico"
