# Predicción de Respuesta Patológica Completa (pCR) en Cáncer de Mama usando Transcriptómica y Machine Learning

Este repositorio contiene el análisis bioinformático completo del dataset GSE25066, incluyendo control de calidad, normalización, análisis diferencial, enriquecimiento funcional, GSVA y modelos de machine learning para predecir respuesta patológica completa (pCR) a quimioterapia neoadyuvante.

## Objetivo General

Evaluar si la expresión génica basal de tumores de mama permite identificar biomarcadores y predecir respuesta patológica completa (pCR) a quimioterapia basada en taxanos + antraciclinas, combinando estadística transcriptómica, análisis funcional y machine learning.

## Dataset: GSE25066

Fuente: Gene Expression Omnibus

Plataforma: Affymetrix U133A (GPL96)

Tamaño: 508 muestras tumorales

Fenotipo: pCR vs no_pCR

Estudio original:
Hatzis, C. et al. (2011). Journal of Clinical Oncology
DOI: https://doi.org/10.1200/JCO.2010.31.0315

## Pipeline de Análisis
### 1) Descarga y alineamiento

GEOquery

Unión expresión + metadatos

Exclusión de muestras sin etiqueta pCR

### 2) Normalización y anotación

Normalización por cuantiles (limma)

Mapeo Affymetrix → símbolos de genes (hgu133a.db)

Agregación de sondas por gen

### 3) Análisis diferencial

Modelo lineal limma

Criterios: |log2FC| ≥ 1 y FDR < 0.05

PCA, t-SNE y UMAP

### 4) Enriquecimiento funcional

clusterProfiler

GO Biological Process

KEGG Pathways

### 5) GSVA (Gene Set Variation Analysis)

Conversión KEGG → símbolos

Actividad por vía en cada paciente

Comparación pCR vs no_pCR (Wilcoxon)

### 6) Machine Learning

Features = DEGs significativos

Random Forest

SVM (RBF)

Comparación ROC-AUC y Precision–Recall

## Principales Resultados
🔹 Biomarcadores

DEK: sobreexpresado en pCR

ELF5: asociado a menor respuesta, regulador luminal/basal

🔹 Enriquecimiento funcional

pCR muestra mayor actividad de:

Cell Cycle

Estrogen Signaling

🔹 GSVA

pCR exhibe puntajes significativamente más altos en vías de proliferación y señalización hormonal, consistente con literatura sobre sensibilidad a taxanos/antraciclinas.

🔹 Machine Learning

SVM (RBF) → mejor desempeño (mayor AUC)

Random Forest muestra peor discriminación por:

Probabilidades discretas

Menor capacidad para separar fronteras complejas

## Instalación y Dependencias
required <- c(
  "GEOquery","tidyverse","limma","annotate","hgu133a.db",
  "Rtsne","uwot","caret","randomForest","e1071","pROC",
  "clusterProfiler","org.Hs.eg.db","enrichplot","pheatmap",
  "GSVA","precrec"
)

## Referencias
### Dataset principal

Hatzis, C. et al. Predicting Response to Neoadjuvant Therapy in Breast Cancer. JCO, 2011.
https://doi.org/10.1200/JCO.2010.31.0315

### Métodos / Paquetes

Hänzelmann S, Castelo R, Guinney J. GSVA: gene set variation analysis. BMC Bioinformatics 2013.
https://doi.org/10.1186/1471-2105-14-7

Smyth G. limma.
https://bioconductor.org/packages/limma/

Yu G. clusterProfiler.
https://doi.org/10.1089/omi.2011.0118

## Autor

Fátima Annelyz Guerrero Dextre

Curso: Bioinformática
