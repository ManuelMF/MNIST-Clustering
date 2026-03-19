# MNIST Clustering

## Descripción
Este proyecto aplica técnicas de aprendizaje automático no supervisado (clustering) al conjunto de datos MNIST, el cual contiene 70,000 imágenes de dígitos escritos a mano (del 0 al 9). El objetivo es agrupar las imágenes basándose en la similitud de los píxeles, sin utilizar las etiquetas durante el entrenamiento.

## Características
* Preprocesamiento: Normalización y aplanado de matrices de 28x28 a vectores de 784 dimensiones.
* Reducción de dimensionalidad: PCA y t-SNE.
* Algoritmos de clustering: K-Means, Gaussian Mixture Models (GMM) y clustering jerárquico.
* Evaluación: Silhouette Score y cálculo de pureza de los clústeres frente a las etiquetas reales.

## Tecnologías
* Python 3
* scikit-learn
* numpy, pandas
* matplotlib, seaborn

## Instalación

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/USUARIO/mnist-clustering.git](https://github.com/USUARIO/mnist-clustering.git)
   cd mnist-clustering
