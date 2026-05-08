# FarmaStock AI · Proyecto Master IA Evolve

![FarmaStock AI cover](assets/cover.png)

## Descripción breve

**FarmaStock AI** es un proyecto académico de IA Generativa enfocado en la optimización y análisis de stock en farmacia comunitaria.

El proyecto explora cómo aplicar una arquitectura **RAG (Retrieval-Augmented Generation)** a un caso de uso realista del ámbito farmacéutico: interpretar lógica de stock, movimientos de ventas, compras, modificaciones manuales, reposición, cobertura y análisis de inventario.

El objetivo no es sustituir un programa de gestión de farmacia, sino construir un **prototipo profesional de asistente especializado** capaz de recuperar contexto documental y generar respuestas fundamentadas sobre el proyecto y su lógica analítica.

> Proyecto académico desarrollado durante el Máster en Inteligencia Artificial de Evolve.

---

## Enlaces principales

- **Repositorio principal de desarrollo:**  
  https://github.com/dalvaromartinez/farmastock-ai-rag-agent

- **Artículo técnico en Dev.to:**  
  https://dev.to/domingo_alvaro/building-a-rag-agent-for-pharmacy-stock-optimization-with-gemini-chromadb-and-langgraph-24ic

- **Landing del proyecto en portfolio:**  
  https://dalvaromartinez.github.io/alvaromartinez-portfolio/projects/evolve-farmastock-ai.html

---

## Problema y contexto

En una farmacia comunitaria, la información de stock puede estar repartida entre distintos tipos de registros: ventas, compras, movimientos, recuentos, modificaciones manuales y fotografías o informes exportados desde el sistema de gestión.

Esto plantea varios retos:

- entender por qué cambia el stock de un producto;
- diferenciar ventas reales, compras, ajustes y modificaciones manuales;
- reconstruir lógica de inventario a partir de movimientos;
- explicar decisiones de reposición y cobertura;
- comunicar el proceso analítico de forma clara.

FarmaStock AI aborda este contexto desde una perspectiva académica y técnica, combinando conocimiento del dominio farmacéutico con herramientas modernas de IA Generativa.

---

## Tecnologías utilizadas

- **Python**
- **Streamlit**
- **LangGraph**
- **ChromaDB**
- **Gemini**
- **Retrieval-Augmented Generation (RAG)**
- **Pandas**
- **Markdown / documentación técnica**
- **GitHub**

---

## Arquitectura

![RAG architecture](assets/architecture.png)

El flujo principal del sistema es:

1. El usuario realiza una pregunta desde la interfaz de Streamlit.
2. El sistema recupera contexto relevante de la documentación del proyecto usando ChromaDB.
3. LangGraph organiza el flujo de interacción.
4. Gemini genera una respuesta apoyada en el contexto recuperado.
5. La respuesta final se muestra al usuario en la aplicación.

Esta arquitectura evita construir un chatbot genérico y permite orientar el asistente hacia un dominio concreto: análisis de stock en farmacia.

---

## Demo visual

![Streamlit demo](assets/streamlit-demo.png)

La interfaz permite probar el asistente de forma interactiva y presentar el proyecto como un prototipo usable, no únicamente como un notebook técnico.

---

## Estructura del repositorio académico

```text
Proyecto-Master-IA-Evolve-AlvaroMartinez/
├── README.md
├── links.md
├── assets/
│   ├── cover.png
│   ├── architecture.png
│   └── streamlit-demo.png
└── docs/
    └── devto-article.md
```

Este repositorio funciona como **showcase académico para Evolve**. La implementación completa se mantiene en el repositorio principal de desarrollo.

---

## Resultados principales

- Asistente RAG funcional aplicado a un caso de uso farmacéutico.
- Interfaz Streamlit para demostrar el proyecto.
- Workflow estructurado con LangGraph.
- Recuperación de contexto con ChromaDB.
- Generación de respuestas con Gemini.
- Publicación técnica en Dev.to.
- Landing específica dentro del portfolio profesional.

---

## Reflexión crítica

El proyecto me ha servido para entender la diferencia entre construir un notebook y presentar un prototipo de IA usable.

Una parte importante del aprendizaje ha sido comprobar que un proyecto de IA Generativa no depende solo del modelo utilizado, sino también de:

- la calidad del contexto documental;
- la claridad del flujo de trabajo;
- la separación entre recuperación, razonamiento y generación;
- la presentación del producto final;
- la conexión con un problema real.

Como siguientes pasos, el proyecto podría evolucionar hacia:

- conexión con exportaciones reales de Nixfarma u otro sistema de gestión;
- evaluación con un conjunto de preguntas de dominio;
- visualización de los fragmentos recuperados;
- integración de forecasting de demanda;
- recomendaciones de reposición basadas en stock, rotación y cobertura.

---

## Publicaciones asociadas

El proyecto se ha publicado como pieza profesional en diferentes plataformas:

- GitHub como repositorio técnico.
- Dev.to como artículo técnico.
- Portfolio personal como landing visual del proyecto.
- LinkedIn como publicación de difusión profesional.

---

## Autor

**Álvaro Martínez**  
Farmacia · Data Science · Inteligencia Artificial Generativa

Portfolio:  
https://dalvaromartinez.github.io/alvaromartinez-portfolio

GitHub:  
https://github.com/dalvaromartinez

---

Proyecto académico desarrollado durante el Máster en Inteligencia Artificial de Evolve.
