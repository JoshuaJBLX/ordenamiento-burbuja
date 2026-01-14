# Ordenamiento Burbuja (POO)

Este proyecto es una implementación del algoritmo de ordenamiento de burbuja utilizando el paradigma de Programación Orientada a Objetos (POO) en Python.

## Estructura del Proyecto

- `ordenamiento-burbuja.py`: Contiene la clase `BubbleSorter` y un ejemplo de uso.

## Clase `BubbleSorter`

La clase `BubbleSorter` encapsula la lógica necesaria para ordenar una lista de números.

### Métodos
- `__init__(data)`: Inicializa el objeto con una lista de datos.
- `sort()`: Ejecuta el algoritmo de ordenamiento burbuja sobre los datos.
- `_swap(left_pos, right_pos)`: Método interno para intercambiar elementos.

## Cómo ejecutar

Para ejecutar la aplicación, asegúrate de tener Python instalado y corre el siguiente comando:

```bash
python ordenamiento-burbuja.py
```

## Ejemplo de Salida

```text
Lista original:
[64, 34, 25, 12, 22, 11, 90]
Lista ordenada:
[11, 12, 22, 25, 34, 64, 90]
```
