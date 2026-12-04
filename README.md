# TP PySpark : de l'installation à l'exécution

Ce dépôt contient le travail pratique ainsi que le compte-rendu réalisés dans le cadre du module **BigData** (Master DevOps & Cloud Computing — Département Informatique).

- **Réalisé par :** AZZEDDINE SALMOUN
- **Responsable du module :** Prof. Essaid EL HAJI

## Contenu du dépôt

- `TP_PySpark_Azzeddine.ipynb` : Notebook Jupyter contenant les deux implémentations Word Count (à partir d'une liste Python et à partir d'un fichier texte).
- `donnees.txt` : Fichier texte source utilisé pour l'Exemple 2.
- `rapport_tp_pyspark.pdf` : Compte-rendu détaillé (installation sous Windows 11, explication du code, résultats et analyse de la Spark UI).

## Pré-requis

- **Java (JDK 17)**
- **Python 3.11**
- **PySpark 3.5.0**
- **Jupyter Notebook**

## Exécution rapide

1. Créer et activer un environnement virtuel :
   ```cmd
   py -3.11 -m venv venv_spark
   venv_spark\Scripts\activate
   ```
2. Installer les dépendances :
   ```cmd
   pip install pyspark==3.5.0 jupyter
   ```
3. Lancer Jupyter Notebook :
   ```cmd
   jupyter notebook
   ```
4. Ouvrir `TP_PySpark_Azzeddine.ipynb` et exécuter les cellules. L'interface **Spark UI** est accessible sur `http://localhost:4040` pendant l'exécution d'une session Spark.
