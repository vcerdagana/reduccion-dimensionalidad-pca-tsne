# Reducción de dimensionalidad: PCA vs. t-SNE

Comparación de dos técnicas de reducción de dimensionalidad aplicadas a datos de desempeño de estudiantes (10 estudiantes simulados, 5 variables: edad, horas de estudio, evaluaciones aprobadas, participación en foro y tareas entregadas).

Proyecto de la especialidad *Ciencia de Datos* de Talento Digital para Chile (2026).

## Resultados

- **PCA:** dos componentes retienen el 98.8% de la varianza (PC1: 85.1%, PC2: 13.7%). PC1 resume el compromiso académico del estudiante.
- **t-SNE:** se probó con perplexity 2, 3, 5 y 7. Con tan pocas muestras, los resultados cambian mucho según el parámetro, por lo que no se recomienda para este caso.
- El notebook termina con una tabla comparativa de ambas técnicas: tipo, ventajas, desventajas y casos de uso.

## Herramientas

Python · pandas · scikit-learn (`PCA`, `TSNE`, `StandardScaler`) · matplotlib · seaborn

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook
```

## Autora

**Valentina Paz Cerda Gana**: enfermera con especialidad en Ciencia de Datos (Talento Digital para Chile, 2026).
[LinkedIn](https://www.linkedin.com/in/valentina-paz-cerda-gana-73a887364/) · [GitHub](https://github.com/vcerdagana)
