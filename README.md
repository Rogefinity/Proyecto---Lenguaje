# Proyecto-Lenguaje
# Proyecto Integrador: Lenguajes de Computación
**Estudiante:** 
*Rogelio Sotomayor Carrasco - 195721*
*Carlos Jesús Graniel González - 200871*
*Carlos Andrés Hernández Díaz - 200711*
*Nico Trujillo Beristain - 200408*
**Materia:** Lenguajes de Computación — IBERO Puebla  
**Profesor:** Paulo Daniel Vázquez Mora  

## Descripción General
Repositorio unificado en **FastAPI** que integra los backends, endpoints y visualizaciones de las **Actividades 3, 6, 11, 12 y 13**, acompañando cada resultado con su explicación del proceso y sustento teórico.

## Módulos y Endpoints Integrados

1. **Módulo de Lenguajes y Autómatas (Actividades 3 y 6)**
   - `POST /api/lenguajes/operar`: Evalúa operaciones de lenguajes formales (Unión, Intersección, Diferencia, Concatenación, Potencia, Cerradura de Kleene e Inverso).
   - `POST /api/automata/evaluar-matriz`: Evalúa matrices de transición propuestas por el usuario para determinar la pertenencia de una palabra mediante un **AFD, AFND o AFND-ε**.
   - `POST /api/automata/analizar`: Analizador léxico por expresiones regulares.

2. **Módulo de Complejidad Algorítmica (Actividad 11)**
   - `POST /api/complejidad/big-o`: Analiza un archivo de código fuente línea por línea calculando su cota superior asintótica $O(g(n))$.
   - `POST /api/complejidad/big-omega`: Calcula la cota inferior asintótica $\Omega(g(n))$.

3. **Módulo de Grafos y Búsqueda Informada/No Informada (Actividad 12)**
   - `POST /search/greedy`: Algoritmo Voraz (Greedy Best-First Search).
   - `POST /search/star`: Algoritmo $A^*$ con función $f(n) = g(n) + h(n)$.
   - `POST /search/comparar-grafos`: Evalúa múltiples algoritmos (BFS, Greedy, $A^*$) sobre el mismo grafo, renderizando gráficamente el grafo ponderado con la ruta resaltada en color contrastante y tabla comparativa de camino, costo y tiempo.

4. **Módulo de Ordenamiento y Performance (Actividad 13)**
   - `POST /api/ordenamiento/comparar`: Permite seleccionar al menos 2 algoritmos de un catálogo (*Bubble Sort, Insertion Sort, Selection Sort, Merge Sort, Quick Sort*), devolviendo el conjunto ordenado, tiempo de ejecución, memoria consumida y gráfica comparativa de performance.

# Checkpoint 2. Implementación de frontend

## Descripción General
Este repositorio contiene la implementación unificada del Reto Integrador. Se integra un **Backend** desarrollado en FastAPI con una arquitectura modular para las Actividades 3, 6, 11, 12 y 13, y un **Frontend** interactivo (GUI) que permite al usuario evaluar los tres apartados principales del sistema de manera visual y funcional.

## Arquitectura del Proyecto

### 1. Backend (FastAPI)
El backend está construido con Python y utiliza `pydantic` para la validación estricta de datos. Se divide en módulos independientes:
*   `modulos/act3_lenguajes.py`: Operaciones formales de conjuntos (Unión, Intersección, Kleene, etc.).
*   `modulos/act6_automatas.py`: Evaluación de palabras mediante matrices de transición para AFD, AFND y AFND-ε.
*   `modulos/act11_complejidad.py`: Analizador léxico y cálculo asintótico de Big-O / Big-Omega.
*   `modulos/act12_grafos.py`: Búsquedas en grafos ponderados implementando BFS (no informada) y algoritmos heurísticos (Greedy Best-First Search y A*).
*   `modulos/act13_ordenamiento.py`: Catálogo de algoritmos de ordenamiento evaluando complejidad espacial y temporal.

### 2. Frontend (Interfaz Gráfica)
El frontend (`static/index.html`) está diseñado para consumir la API de forma asíncrona mediante `fetch`. Utiliza las siguientes tecnologías:
*   **TailwindCSS:** Para un diseño responsivo, limpio y estructurado.
*   **Vis-network (vis.js):** Para la renderización dinámica de los grafos ponderados, resaltando la ruta de solución encontrada por los algoritmos (BFS, Greedy o A*).
*   **Chart.js:** Para la graficación de barras que compara visualmente el tiempo de ejecución (performance) de los distintos algoritmos de ordenamiento.

## Apartados de la GUI
La interfaz muestra 3 secciones principales:
1.  **Lenguajes y Autómatas:** Formularios para evaluar la pertenencia de cadenas dadas matrices de transición en formato JSON.
2.  **Búsqueda en Grafos:** Ingreso de listas de adyacencia y nodos origen/destino para comparar rutas. Muestra el grafo renderizado y una tabla con costos, tiempos y nodos visitados.
3.  **Algoritmos de Ordenamiento:** Selección interactiva de algoritmos (Bubble, Merge, Quick, etc.) para ordenar un conjunto de datos, visualizando los tiempos de procesamiento en una gráfica en pantalla.

# EduLang v2.0 - Sistema Integrador de Algoritmos y Lenguajes

EduLang es una plataforma interactiva diseñada para la evaluación empírica y didáctica de algoritmos avanzados, lenguajes formales y teoría de la computación. 

Esta herramienta permite auditar la complejidad, memoria y tiempo de ejecución de diversos problemas clásicos mediante un backend de alto rendimiento en **FastAPI** y una interfaz interactiva con **Chart.js** y **Vis.js**.

## 👥 Equipo de Desarrollo (Identificación)
* **Proyecto:** EduLang (Sistema Integrador de Algoritmos)
* **Integrantes:**
  * Rogelio Sotomayor Carrasco
  * [Nombre de tu compañero 2 - BORRAR SI ESTÁS SOLO]
  * [Nombre de tu compañero 3 - BORRAR SI ESTÁS SOLO]

---

## 🛠️ Arquitectura y Tecnologías (Categoría 1)
* **Backend:** FastAPI (Python 3.9+) con controladores REST completamente desacoplados.
* **Validación de Datos:** Uso estricto de **Pydantic** (`schemas.py`) para la sanitización de payloads JSON de entrada y salida, garantizando el rechazo automático de tipos inválidos (Errores 422).
* **Instrumentación y Métricas:** Medición empírica en todos los endpoints utilizando `time.perf_counter` para milisegundos exactos y `tracemalloc` para la huella de memoria en KB.
* **Auditoría Estática:** Integración del módulo nativo `ast` de Python para el análisis sintáctico de profundidad de bucles.
* **Frontend:** HTML5, TailwindCSS, renderizado de grafos y autómatas con **Vis.js** y gráficas de rendimiento con **Chart.js**.

---

## 🧩 Módulos Algorítmicos Base y Avanzados (Categorías 2 y 3)

El sistema integra 5 módulos de evaluación determinista:
1. **Autómatas (Regex → AFN-ε → AFD):** Conversión simulada y validación de cadenas con traza interactiva de estados paso a paso.
2. **Búsqueda en Grafos (A*, Dijkstra, BFS, DFS):** Benchmark en tiempo real evaluando el impacto de heurísticas vs. costo acumulado en un mismo grafo.
3. **Auditoría de Complejidad y TSP (P vs NP):** Estimación de la cota asintótica mediante AST y evaluación empírica del Problema del Agente Viajero (Exacto $O(n!)$ vs Voraz $O(n^2)$).
4. **Corte de Varillas:** Optimización mediante Programación Dinámica (Tabulación $O(n^2)$) con reconstrucción de cortes, superando la limitación de la recursión pura ($O(2^n)$).
5. **Algoritmos Probabilistas:** Test de primalidad de Miller-Rabin (Monte Carlo evaluando certeza teórica) frente a Quicksort Aleatorizado (Las Vegas garantizando solución exacta).

---

## 🤖 Capa de Explicabilidad Asistida por IA (Categoría 4)
Para garantizar la continuidad operativa ante fallas de red o indisponibilidad de la API del LLM, EduLang implementa un robusto **Mecanismo de Respaldo (Fallback)**. 
Ante una desconexión simulada, el sistema genera automáticamente plantillas explicativas deterministas y didácticas, extrayendo las métricas directamente del JSON de salida para explicar el comportamiento algorítmico a estudiantes sin incurrir en alucinaciones.

---

## 🚀 Instrucciones Explícitas de Despliegue (Local en macOS/Linux)

1. **Clonar el repositorio:**
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd ProyectoLenguaje
   ```

2. **Crear y activar entorno virtual:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Instalar dependencias requeridas:**
   ```bash
   pip install fastapi uvicorn pydantic
   ```

4. **Ejecutar el servidor Uvicorn:**
   ```bash
   uvicorn main:app --reload --port 8001
   ```

5. **Acceder a la aplicación:**
   * **Interfaz Interactiva UI:** Abre `http://127.0.0.1:8001` en tu navegador (Safari/Chrome).
   * **Documentación Técnica API:** Accede a `http://127.0.0.1:8001/docs` para visualizar los esquemas en Swagger UI.
