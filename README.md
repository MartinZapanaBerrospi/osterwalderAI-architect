# OsterwalderAI Architect

Asistente RAG que corre en tu propia PC: lee un documento de negocio en PDF y propone cinco modelos con la metodología de Alexander Osterwalder. Usa un modelo de lenguaje pequeño (Llama 3.2 de 1B) y, una vez descargados los modelos, no necesita internet ni envía el documento a ningún servicio.

Proyecto del curso Sistemas Analíticos (Universidad Nacional de Ingeniería, 2026-I).

## Qué hace

| Sección | Función |
|---|---|
| Consultar IA | Responde preguntas usando como contexto los fragmentos más parecidos a la consulta |
| Analizar Documento | Indexa un PDF y genera los cinco modelos, cada uno con su diagrama |
| Comparativa | Contrasta lo generado con un resumen de la propuesta original y comenta su factibilidad |
| Exportar PDF | Reúne los resultados en un reporte |

Los cinco modelos: Business Model Canvas (9 bloques), mapa de empatía (6), persona o cliente (6), lienzo de propuesta de valor (6) y customer journey (8).

## Cómo funciona

```mermaid
flowchart LR
    A[PDF subido] --> B[Fragmentos de 1000 caracteres]
    L[PDF de metodología] --> B
    B --> C[Embeddings<br/>all-MiniLM-L6-v2]
    C --> D[(Chroma)]
    D --> E[Fragmentos más parecidos]
    E --> F[Llama 3.2 1B<br/>GPT4All]
    F --> G[Un bloque a la vez]
    G --> H[Interfaz web y PDF]
```

Decisiones de diseño:

- **Un prompt por bloque.** Un modelo de 1B pierde el formato si se le pide el canvas completo. Cada bloque se genera con una instrucción corta y luego se limpian las viñetas.
- **El documento subido tiene prioridad.** Se indexa aparte, y la base de metodología solo completa los resultados que falten.
- **Todo es local.** Los modelos se ejecutan con GPT4All y la interfaz no carga nada desde un CDN.

## Tecnologías

Python, FastAPI, LangChain, Chroma, GPT4All, pypdf y fpdf2. La interfaz es HTML, CSS y JavaScript sin framework, con Mermaid para los diagramas.

## Cómo ejecutarlo

Requisitos: Windows, Python 3.12 y unos 820 MB libres para los modelos, además de las dependencias.

```powershell
git clone https://github.com/MartinZapanaBerrospi/osterwalderAI-architect.git
cd osterwalderAI-architect
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

La primera vez se descargan dos modelos en `models/`: `Llama-3.2-1B-Instruct-Q4_0.gguf` (773 MB) y `all-MiniLM-L6-v2.gguf2.f16.gguf` (46 MB). Cuando el indicador muestra que el sistema está listo, la aplicación queda en `http://127.0.0.1:8000`.

Opcional: antes del primer arranque, coloca en `knowledge_base/` tus PDF sobre la metodología. El repositorio no los incluye por derechos de autor. Si agregas otros después, borra `chroma_db/` para que se vuelva a indexar.

## Estructura

```
app.py                   API, RAG, prompts y exportación a PDF
static/                  Interfaz web
generar_entregables.py   Genera los documentos Word del curso
entregables/             Informes y manual del curso
```

## API

| Ruta | Uso |
|---|---|
| `GET /api/status` | Estado de la carga de modelos |
| `POST /api/upload` | Sube e indexa un PDF |
| `POST /api/generate-model` | Genera un modelo: `bmc`, `empathy`, `persona`, `value` o `journey` |
| `POST /api/chat` | Consulta libre |
| `POST /api/compare` | Comparación con la propuesta original |
| `POST /api/export-pdf` | Reporte en PDF |

## Límites

- **Calidad.** Con 1B de parámetros, las respuestas suelen ser genéricas y a veces dejan frases sueltas o fuera de lugar. En una prueba con una tesis sobre factoring, el canvas casi no recogió el negocio concreto. Sirve como borrador para revisar, no como análisis terminado.
- **Contexto corto.** Para generar cada modelo solo se usan los primeros 600 caracteres del contexto recuperado, así que buena parte del documento no influye en el resultado.
- **Velocidad.** Sin GPU es lento. En una laptop con Intel Core i5-7200U, indexar un PDF de 122 páginas tomó cerca de minuto y medio, y generar los 9 bloques del canvas, unos 6 minutos y medio.
- **Un documento a la vez.** Subir otro PDF reemplaza al anterior, y ese índice se pierde al cerrar la aplicación.
- **Factibilidad.** La comparación es un texto redactado por el modelo, no un cálculo financiero ni técnico.
- **Sin evaluación.** No hay pruebas automáticas ni una medición de la calidad de las respuestas.

## Autor

**Martín Zapana Berrospi** — Estudiante de Ingeniería de Sistemas y Bachiller en Ciencias con mención en Matemática, Universidad Nacional de Ingeniería (UNI).

[Portafolio](https://www.martinzapana.com) · [LinkedIn](https://www.linkedin.com/in/martin-eduardo-zapana-berrospi/) · [GitHub](https://github.com/MartinZapanaBerrospi)
