
## Descripcion 

Este programa calcula cuanto pesaria una persona en  Marte.
El usuario pone su peso en la Tierra en kg,
y el programa lo multiplica por 0.378 (la gravedad de Marte
es el 37.8% de la gravedad terrestre).

## Codigo

```python
peso_tierra = float(input("Ingresa tu peso en la Tierra (kg): "))
peso_marte = peso_tierra * 0.378
print(f"Tu peso en Marte es: {peso_marte:.2f} kg")
