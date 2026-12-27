# Road Safety Intelligence with Augmented LLMs

**Break Through Tech AI at MIT | Michelin Mobility Intelligence (MMI)**

This project was completed as a part of my experience with Break Through Tech AI at MIT, during which my group worked with Michelin Mobility Intelligence on the application of large language models (LLMs) to geospatial road safety data.

I created this fork retrospectively to document my individual contributions to the project, as well as the technical skills I developed throughout our work as a group.

## 💻 Skills Demonstrated

The following encompasses both my individual contributions and the technical experience I gained through collaborative development and testing.

| Area | Skills & Technologies |
| --- | --- |
| Programming | Python, SQL |
| Artificial Intelligence & NLP | Large language models (LLMs), prompt engineering, contextual prompting, natural language querying, model response processing |
| LLM Integration | LLaMA 3.2, Ollama, LangChain, dynamic prompt templates, local LLM integration |
| Data Engineering | pandas, CSV parsing, data cleaning, preprocessing, validation, data summarization |
| Database Querying | SQLAlchemy, structured data querying, natural language to SQL |
| Geospatial Analysis | GeoPandas, GeoDataFrames, geographic coordinate mapping, spatial data visualization |
| Data Visualization | Matplotlib, Kepler.gl, LLM-driven visualization selection |
| Application Development | Streamlit, interactive data exploration, user input handling |
| Software Engineering | Modular programming, functional decomposition, component integration, exception handling, prototyping, testing and debugging |
| Version Control | Git, GitHub, collaborative branch-based development |
| Project Coordination | Task organization, collaborative planning, team communication, technical coordination |

## 📑 Index

- [Skills Demonstrated](#-skills-demonstrated)
- [Project Overview](#-project-overview)
- [My Contributions](#-my-contributions)
- [Repository Index](#-repository-index)
- [Acknowledgements](#-acknowledgements)

## 📖 Project Overview

The objective of this project was to explore how LLMs could be used to make geospatial road safety data more accessible to users with varying levels of technical expertise. Our group worked on developing an application through which users could upload datasets, ask questions in natural language, and explore patterns pertaining to road safety without needing prior knowledge of SQL or geospatial analysis tools.

The project encompassed the following components:

- **Data ingestion and preprocessing:** Preparing uploaded datasets for querying, analysis, and interaction with an LLM.
- **LLM integration:** Incorporating structured data into model prompts and exploring natural language querying.
- **Database querying:** Using SQL-based approaches to retrieve relevant information from datasets.
- **Geospatial analysis and visualization:** Exploring geographic patterns in road safety data through maps and other visualizations.
- **Application development:** Integrating these components into an interactive Streamlit interface.

## 🛠️ My Contributions

My individual development work was primarily focused on LLM integration, data preparation, and the initial development of our visualization workflow. I was also involved in coordinating our group's work and integrating the different components of the application.

### LLM Integration & Prompt Engineering

- Set up and experimented with LLaMA 3.2 using the Ollama Python library, including conversational prompts and model response extraction.
- Transitioned from direct Ollama integration to a modular implementation using LangChain, with reusable model initialization functions and dynamic prompt templates.
- Developed a prototype that provided dataset summaries to the LLM and used its responses to recommend an appropriate visualization type.
- Explored approaches to keyword extraction and structured model responses to support subsequent data querying.

### Data Processing & Visualization

- Prototyped CSV parsing and data summarization functions using pandas to prepare structured data for LLM input.
- Developed the initial structure of a visualization module that used model recommendations to select between map, bar chart, and scatter plot functions.
- Prototyped geographic coordinate mapping using GeoPandas, converting latitude and longitude data into spatial point geometries, and worked with Matplotlib for visualization.
- Explored SQL-based querying and worked with the integration and testing of data processing, LLM, and visualization components within Streamlit.

### Project Coordination

In addition to my technical work, I helped coordinate our group's development efforts, organize tasks, facilitate communication between team members, and work through dependencies between the different components of our application.

## 📂 Repository Index

The `main` branch contains the broader collaborative project. Much of my individual development work can be found in the [`maryam`](https://github.com/maryam-choudhury/road-safety-intelligence-with-llms/tree/maryam) branch, including the following files:

| File | Description |
| --- | --- |
| [`modelSetUp.py`](https://github.com/maryam-choudhury/road-safety-intelligence-with-llms/blob/maryam/modelSetUp.py) | Initial LLaMA 3.2 setup and experimentation using Ollama. |
| [`query_llama.py`](https://github.com/maryam-choudhury/road-safety-intelligence-with-llms/blob/maryam/query_llama.py) | LangChain-based model initialization, contextual prompting, and visualization recommendations. |
| [`parse_csv.py`](https://github.com/maryam-choudhury/road-safety-intelligence-with-llms/blob/maryam/parse_csv.py) | Preliminary CSV parsing and data summarization functions. |
| [`visualization.py`](https://github.com/maryam-choudhury/road-safety-intelligence-with-llms/blob/maryam/visualization.py) | Initial visualization module with map, bar chart, and scatter plot functions. |
| [`streamlit_app.py`](https://github.com/maryam-choudhury/road-safety-intelligence-with-llms/blob/maryam/streamlit_app.py) | Prototype interface connecting data ingestion, LLM querying, and visualization components. |

The code in this branch reflects an intermediate stage of project development and has been preserved as a record of my original work.

## 🤝 Acknowledgements

This was a collaborative project completed through Break Through Tech AI at MIT in partnership with Michelin Mobility Intelligence. For more information about the project and its collaborators, please refer to the [original repository](https://github.com/mtong1/michelin_group_16).
