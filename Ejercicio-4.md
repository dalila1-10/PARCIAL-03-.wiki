Ejercicio 4.
for i in range(1, 51):
    if i == 42:
        break
    if i % 3 == 0:
        continue
    print(f"Procesando registro ID: {i}")

Descripción del Ejercicio.

1. Bucle del 1 al 50
range(1, 51) recorre los números del 1 al 50 uno por uno.

2. Protocolo de parada
if i == 42: break si el número llega a 42, detiene todo el proceso. Simula una brecha de seguridad.

3. Filtro de omisión
if i % 3 == 0: continue si el número es múltiplo de 3, lo salta sin imprimir nada. Simula un registro corrupto.

4. Mostrar registros válidos
print(f"Procesando registro ID: {i}") imprime solo los números que pasaron los filtros.

