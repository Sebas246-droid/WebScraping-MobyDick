# 📚 Web Scraping & Procesamiento del Lenguaje Natural (NLP)  

Este proyecto consiste en **construir una canalización de datos mediante Web Scraping** para luego aplicar **técnicas de Procesamiento del Lenguaje Natural (NLP)** con la librería **NLTK**.  

La meta principal fue **extraer, limpiar y analizar texto** del libro **Moby Dick- Hernan Melvillle**🐳 del **Project Gutenberg** 📖, y obtener insights a través de un análisis de **frecuencia de palabras**.  

---

## 🎯 Objetivo del Proyecto  
- 🌐 Obtener datos no estructurados mediante **web scraping**.  
- 🧹 Procesar y limpiar texto (tokenización, normalización, eliminación de *stopwords*).  
- 📊 Analizar y visualizar la distribución de palabras más frecuentes.  
- 🤖 Aplicar conceptos básicos de **ciencia de datos aplicada al lenguaje**.  

---

## 🔧 Tecnologías y Librerías Usadas  

- **Python 3** 🐍  
- **Requests** → solicitudes HTTP.  
- **BeautifulSoup (bs4)** → procesamiento de HTML y extracción de texto.  
- **NLTK (Natural Language Toolkit)** → tokenización, normalización y filtrado de *stopwords*.  
- **Pandas** → manipulación de datos.  
- **Matplotlib & Seaborn** → visualización de datos.  

---

## 📂 Flujo del Proyecto  

1. **Web Scraping**  
   - Extracción de texto desde **Project Gutenberg**.  
   - URL utilizada: [Moby Dick – Herman Melville](https://www.gutenberg.org/files/2701/2701-h/2701-h.htm).  

2. **Procesamiento del Lenguaje Natural (NLP)**  
   - Tokenización con **RegexpTokenizer**.  
   - Normalización (minúsculas).  
   - Eliminación de *stopwords* en inglés.  

3. **Análisis de Frecuencias**  
   - Obtención de la frecuencia de aparición de palabras.  
   - Visualización de las **25 palabras más frecuentes**.  

---

## 📊 Resultados  

Top 25 palabras más frecuentes después de la limpieza y filtrado:  

![Frecuencia de Palabras](./freq_plot.png)

