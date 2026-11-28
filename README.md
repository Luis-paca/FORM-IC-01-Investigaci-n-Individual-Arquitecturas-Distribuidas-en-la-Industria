# FORM-IC-01 — Investigación Individual — Arquitecturas Distribuidas en la Industria

## Datos institucionales

- **Universidad:** Universidad Técnica Estatal de Quevedo
- **Facultad:** Facultad de Ciencias de la Computación
- **Carrera:** Ingeniería de Software (Software)
- **Asignatura:** Aplicaciones Distribuidas — `ISR-701`
- **Docente:** Gleiston Cicerón Guerrero Ulloa, PhD
- **Estudiante:** Luis Alberto Paca Pilataza
- **Nivel y paralelo:** Séptimo nivel — Paralelo A
- **Período académico:** SPA 2026–2027
- **Semana y modalidad:** Semana 5 — Individual
- **Actividad:** FORM-IC-01 — Investigación Individual — Arquitecturas Distribuidas en la Industria
- **Caso empresarial:** Datalex
- **Patrón arquitectónico:** API Gateway

---

## Documentos finales compilados

- **Informe principal:** [docs/main.pdf](docs/main.pdf) (generado desde [docs/main.tex](docs/main.tex))
- **Hoja de entrega para el SGA (una sola página):** [docs/entrega_SGA.pdf](docs/entrega_SGA.pdf) (generada desde [docs/entrega_SGA.tex](docs/entrega_SGA.tex))

---

## Descripción y objetivo de la investigación

Esta investigación analiza el caso industrial de **Datalex**, empresa especializada en soluciones de comercio electrónico para aerolíneas, y la migración de su capa de integración basada en API REST hacia **Amazon API Gateway**. El objetivo es examinar las decisiones arquitectónicas, las limitaciones de la solución previa, la estrategia de transición sin interrupciones en dos fases, los beneficios reportados y sus límites de evidencia, fundamentando el patrón **API Gateway** con literatura arbitrada reciente y evaluando su aplicabilidad al Proyecto Fin de Curso (**Bolsa de Empleos UTEQ**).

### Síntesis de los apartados del análisis (A–E)

- **A. Descripción del caso:** contexto empresarial de Datalex, alcance de la migración de API REST en entornos de producción y no producción en aproximadamente dos semanas, criticidad de la interoperabilidad y ausencia de datos de volumen de tráfico y usuarios en la fuente.
- **B. Elección del patrón arquitectónico:** restricciones de la solución anterior (contratos fijos multianuales, creación manual de API y falta de cuotas individuales), motivos de adopción de Amazon API Gateway (*pay-as-you-go*, OpenAPI, planes de uso y *throttling*) y evaluación crítica del riesgo de dependencia tecnológica (*vendor lock-in*).
- **C. Beneficios obtenidos:** reducción reportada de casi el 98 % en el costo operativo de la solución API REST frente al proveedor previo, automatización mediante AWS CloudFormation, control granular por clave API, continuidad inicial reportada y falta de métricas cuantitativas de latencia, rendimiento y tasas de error.
- **D. Desafíos y soluciones:** incompatibilidad del formato heredado de transmisión de claves API, transición en dos fases (autorizador personalizado en AWS Lambda y corte DNS mediante CNAME; posterior despliegue paralelo con CloudFormation usando la cabecera nativa `x-api-key`) y retiro progresivo del autorizador Lambda.
- **E. Aplicación al Proyecto Fin de Curso (Bolsa de Empleos UTEQ):** evaluación técnica sobre el *backend* monolítico en capas de **Bolsa de Empleos UTEQ**, priorizando estandarización con OpenAPI, versionado de interfaces, limitación de solicitudes y fortalecimiento de la seguridad existente; descartando la dependencia prematura de AWS y autorizadores Lambda sin requisitos heredados; y condicionando la adopción de un API Gateway a una futura evolución hacia servicios independientes con necesidades verificables de gestión centralizada del tráfico.

### Ejemplo conocido de primera mano (RapidAPI)

A partir de la experiencia de consumo de API externas en **Bolsa de Empleos UTEQ** y la inspección directa de la clase `JSearchRapidApiService`, se documenta el reconocimiento indirecto del patrón **API Gateway** en la integración con **RapidAPI** (`jsearch.p.rapidapi.com`), mediante el uso de las cabeceras `x-rapidapi-key` y `x-rapidapi-host` para control de acceso y enrutamiento hacia JSearch, diferenciando claramente el consumo indirecto de la implementación o administración de un API Gateway propio.

---

## Estructura del repositorio

```text
FORM-IC-01-Investigaci-n-Individual-Arquitecturas-Distribuidas-en-la-Industria/
├── .gitignore
├── README.md
└── docs/
    ├── main.tex
    ├── main.pdf
    ├── referencias.bib
    ├── entrega_SGA.tex
    ├── entrega_SGA.pdf
    └── img/
        ├── .gitkeep
        ├── evidencia_01_intro_considerations.jpg
        ├── evidencia_02_fase1_lambda_cname.jpg
        ├── evidencia_03_fase2_cloudformation.jpg
        ├── evidencia_04_resultados_costos_voz.jpg
        ├── evidencia_05_rapidapi_configuracion.png
        └── evidencia_06_rapidapi_consumo.png
```

---

## Evidencias incorporadas (`docs/img/`)

1. **`evidencia_01_intro_considerations.jpg`:** captura subrayada de la introducción del artículo oficial de AWS (renovación contractual, requisito de migración invisible, plazo de dos semanas y ahorro reportado de casi el 98 %).
2. **`evidencia_02_fase1_lambda_cname.jpg`:** captura subrayada de la primera fase (*Facilitating the invisible swap*), uso de `apiKeySource: AUTHORIZER`, autorizador personalizado en AWS Lambda (`usageIdentifierKey`), diagrama original y cambio DNS CNAME.
3. **`evidencia_03_fase2_cloudformation.jpg`:** captura subrayada de la segunda fase (*Thinking long term*), transición hacia la cabecera nativa `x-api-key`, clonación paralela mediante AWS CloudFormation y eliminación del *stack* inicial.
4. **`evidencia_04_resultados_costos_voz.jpg`:** captura subrayada de *Business outcomes* (*Cost savings* y *Payment model*) y testimonio de Daniel Morrow (*Voice of the customer*).
5. **`evidencia_05_rapidapi_configuracion.png`:** inspección del código fuente en `JSearchRapidApiService.java` (configuración de `baseUrl`, `rapidApiHost`, `rapidApiKey`, `ObjectMapper`, `HttpClient` y validación previa de la clave API sin exposición de credenciales).
6. **`evidencia_06_rapidapi_consumo.png`:** inspección de la construcción y envío de la solicitud HTTP `GET` en `JSearchRapidApiService.java` (cabeceras `x-rapidapi-key` y `x-rapidapi-host`, verificación de códigos HTTP y procesamiento JSON).

---

## Referencias utilizadas (`docs/referencias.bib`)

1. **Fuente empresarial primaria (`prenty2020datalex`):** R. Prenty, D. Morrow y A. Galan, *Migrating to Amazon API Gateway: A Datalex success story*, AWS Cloud Operations Blog, Amazon Web Services, publicado el 27 de diciembre de 2020. URL: https://aws.amazon.com/blogs/mt/migrating-to-amazon-apigateway-datalex/
2. **Referencia académica 1 (`aydemir2025apigateway`):** F. Aydemir y F. Başçiftçi, «Performance and Availability Analysis of API Design Techniques for API Gateways», *Arabian Journal for Science and Engineering*, vol. 50, n.º 15, págs. 11485–11498, ago. de 2025. DOI: https://doi.org/10.1007/s13369-024-09474-9
3. **Referencia académica 2 (`moreira2023age`):** P. Moreira, A. Ribeiro y J. M. Silva, «AGE: Automatic Performance Evaluation of API Gateways», en *2023 IEEE Symposium on Computers and Communications (ISCC)*, Gammarth, Tunisia: IEEE, jul. de 2023, págs. 405–410. DOI: https://doi.org/10.1109/ISCC58397.2023.10218286
4. **Referencia técnica complementaria (`rapidapi2025security`):** RapidAPI, *Configuring API Security*, última actualización: 22 de junio de 2025. URL: https://docs.rapidapi.com/docs/configuring-api-security

---

## Compilación reproducible

### Requisitos y dependencias

- **Distribución LaTeX:** TeX Live o MiKTeX (verificado con MiKTeX-pdfTeX 4.23 / MiKTeX 25.12).
- **Compilador principal:** `pdflatex`.
- **Procesador bibliográfico:** `biber` (verificado con Biber 2.21, backend de `biblatex` con estilo `ieee`).
- **Archivos principales:** `docs/main.tex` (con `docs/referencias.bib`) y `docs/entrega_SGA.tex`.
- **Paquetes LaTeX requeridos:** `inputenc`, `fontenc`, `babel` (`spanish`), `csquotes`, `geometry`, `graphicx`, `hyperref`, `biblatex`, `biblatex-ieee` (para `docs/main.tex`) y `booktabs` (para `docs/entrega_SGA.tex`).

### Instrucciones de compilación (desde la carpeta `docs/`)

Para regenerar el informe principal (`docs/main.pdf`):

```bash
cd docs
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Para regenerar la hoja de entrega de una sola página para el SGA (`docs/entrega_SGA.pdf`):

```bash
cd docs
pdflatex -interaction=nonstopmode -halt-on-error entrega_SGA.tex
pdflatex -interaction=nonstopmode -halt-on-error entrega_SGA.tex
```
