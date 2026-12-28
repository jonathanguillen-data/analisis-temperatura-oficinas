# ¿Por qué se calientan las oficinas?

Analicé 120 lecturas de sensores en tres sucursales de Lima para saber cuál tiene más calor, a qué hora y cuánto influye el aire acondicionado. Lo hice en Python con pandas y matplotlib.

## Qué encontré

- Surco está en alerta de calor (28 °C o más) en el 52.5 % de sus lecturas, y es donde el aire acondicionado está encendido menos veces.
- La hora más crítica es las 14:00.
- A primera vista la temperatura de afuera casi no influía en la de adentro, con una correlación de 0.32. Al separar las lecturas con el aire apagado y encendido subió a 0.96 y 0.90. Estaba mezclando dos grupos distintos.

![Temperatura exterior e interior](grafico_2.png)

## Cómo ejecutarlo

```
pip install -r requirements.txt
jupyter notebook analisis.ipynb
```

## Origen

Nació como trabajo del curso de Fundamentos de Ciencia de Datos en ISIL, con datos de práctica del curso.

Jonathan Guillen, estudiante de Ciencia de Datos e IA
