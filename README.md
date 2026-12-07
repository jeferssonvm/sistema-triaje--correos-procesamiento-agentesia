# Triaje de correos con agentes de IA (n8n + Gemini)

Flujo en **n8n** que lee los correos que llegan a una bandeja de Gmail, los clasifica en el área correcta (Ventas, Soporte, Facturación o RRHH), revisa si traen la información necesaria (también dentro de los PDF adjuntos) y responde automáticamente con un correo en HTML.

> **Tipo:** proyecto personal / prueba de concepto sobre una empresa ficticia, *Soluciones Tec*.

![Flujo en n8n](docs/img/flujo-n8n.png)

---

## Problema

Lo hice para **aprender a construir agentes de IA** con un caso que se parezca a una empresa real. Busqué uno con varios pasos: entender un texto libre, leer un PDF, consultar reglas externas, tomar una decisión y responder.

El caso elegido es la bandeja de entrada compartida de una empresa. Alguien tiene que leer cada correo, decidir a qué área va y, muchas veces, contestar pidiendo los datos que faltan. Es un trabajo repetitivo, lento y propenso a errores.

**Pregunta:** ¿puede un flujo con agentes de IA clasificar un correo, validar si trae la información mínima para atenderlo y dar la primera respuesta sin intervención humana?

## Datos

- **Entrada:** correos que llegan a una cuenta de Gmail de pruebas, con o sin un PDF adjunto (facturas, hojas de vida, reportes de error).
- **Reglas de negocio:** una hoja de Google Sheets con una fila por área y las columnas `Categoria`, `Campos_Obligatorios` y `Campos_Opcionales`. Así se cambian las reglas sin tocar el flujo.
- **Casos de prueba:** 4 correos iniciales, uno por área, y 40 correos para la evaluación ([`evaluacion/correos_prueba.csv`](evaluacion/correos_prueba.csv)).

## Enfoque

El flujo usa **tres agentes con tareas separadas**, cada uno con su propio prompt:

| Agente | Qué hace |
|---|---|
| **Clasificador y extractor documental** | Si el correo trae un PDF, lee su texto y lo clasifica (factura o cobro, hoja de vida, documento fiscal, reporte de error, contrato u otro). Extrae los datos clave según el tipo: emisor, NIT y total en una factura; nombre, contacto y experiencia en una hoja de vida. |
| **Reglas de negocio** | Junta el texto del correo con lo extraído del PDF, consulta la hoja de Google Sheets con las reglas de cada área, decide la categoría y revisa qué campos obligatorios y opcionales se recibieron y cuáles faltan. |
| **Redactor asistido** | Si faltan datos obligatorios, escribe un correo cordial en HTML que muestra lo recibido y pide exactamente lo que falta. |

### Recorrido de un correo

```mermaid
flowchart LR
    A[Gmail Trigger<br/>revisa cada minuto] --> B{¿Trae PDF?}
    B -- Sí --> C[Descargar y extraer texto] --> D[Agente: clasificador<br/>documental]
    B -- No --> E
    D --> E[Agente: reglas de negocio<br/>+ Google Sheets]
    E --> F{Enrutador por área}
    F --> V[Ventas]
    F --> S[Soporte]
    F --> FA[Facturación]
    F --> R[RRHH]
    V & S & FA & R --> G{¿Obligatorios completos?}
    G -- Sí --> H[Respuesta HTML del área]
    G -- No --> I[Agente: redactor<br/>pide datos faltantes]
```

### Salida estructurada

Para que el flujo no dependa de texto libre, el agente de reglas de negocio responde con un **JSON validado por esquema** (`Structured Output Parser`). La categoría solo puede tomar 4 valores, así que los nodos `Switch` e `If` pueden decidir sin ambigüedad:

```json
{
  "categoria": "Facturacion",
  "tiene_adjunto": true,
  "tipo_adjunto": "FACTURA",
  "resumen": "...",
  "obligatorios_completos": false,
  "obligatorios_obtenidos": [{ "campo": "NIT", "valor": "..." }],
  "obligatorios_faltantes": ["Total"],
  "opcionales_obtenidos": [],
  "opcionales_faltantes": ["Concepto"]
}
```

### Respuesta de cada área

| Área | Si los datos están completos, responde con… |
|---|---|
| Ventas | Confirmación y botón para agendar reunión en Google Meet |
| Soporte | Ticket con tiempo de atención prioritaria (< 15 min) |
| Facturación | Constancia de radicación, con respuesta en 3 días hábiles |
| RRHH | Confirmación de ingreso a la base de talento |

## Resultados

- En la primera prueba, con **4 correos, uno por área**, cada uno llegó al área esperada y recibió su respuesta automática, incluidos los que traían PDF adjunto.
- El esquema JSON evitó que el modelo respondiera con formatos inesperados: el enrutamiento siempre recibió una categoría válida.
- Sacar las reglas a Google Sheets permite agregar o cambiar campos obligatorios sin editar el flujo.

## Evaluación con 40 correos

### Cómo se probó

Se probaron 40 correos escritos a mano, cada uno con su área correcta, con el fin de tener variedad: Ventas (9), Soporte (9), Facturación (8), RRHH (8) y 6 correos que no pertenecen a ninguna área (spam, saludos e invitaciones). Además, se incluyeron correos de distintos tipos: totalmente claros, incompletos, en inglés (por si la empresa es internacional), ambiguos entre dos áreas y fuera de área, para comprobar que el flujo los clasifica como "Ninguna".

Los correos se pasaron por el agente de reglas de negocio con un flujo de evaluación aparte en n8n, que no envía respuestas, y los resultados se analizaron con pandas en [`evaluacion/analisis_evaluacion.ipynb`](evaluacion/analisis_evaluacion.ipynb).

### Errores encontrados

Al analizar los resultados se encontró un error en la configuración: el agente de reglas de negocio solo recibía la información del PDF adjunto y no el texto del correo. Por lo cual, cuando el correo llegaba sin PDF, el agente no tenía con qué clasificarlo y casi siempre lo enviaba a Soporte (36 de 40 correos).

### Correcciones y resultados

Antes de las correcciones, el flujo acertó solo 9 de los 40 correos (22.5 %). Se realizaron los siguientes cambios:

- El agente recibe el asunto y el texto del correo, además de la información del PDF.
- Se agregó la categoría "Ninguna" para los correos que no pertenecen a ningún área, los cuales no reciben respuesta.
- Se ajustó el prompt para que los correos muy cortos de posibles clientes (por ejemplo, "¿Están contratando?") se clasifiquen en su área y no queden como "Ninguna".
- Se corrigió el nodo que une el texto del correo con el PDF, ya que hacía que el agente se ejecutara dos veces.

| Versión | Aciertos |
|---|---|
| Original | 9 de 40 (22.5 %) |
| Con el texto del correo | 34 de 40 (85 %) |
| Con la categoría "Ninguna" | 37 de 40 (92.5 %) |
| Final | 39 de 40 (97.5 %) |


Con las correcciones, el flujo mejoró considerablemente: ya detecta correctamente 39 de los 40 correos. El único error es el correo "¿Podemos agendar una reunión la próxima semana para hablar de un proyecto?", que quedó como "Ninguna".

### Prueba de punta a punta con 10 correos

Después de las correcciones se activó el flujo y se enviaron 10 correos desde otra cuenta de Gmail a la cuenta de triaje, con el fin de probar el camino completo: lectura del correo, lectura del PDF, clasificación y respuesta. Los 10 quedaron en el área correcta, el PDF de la factura se leyó bien y los correos de publicidad y saludo no se respondieron.

En esta prueba aparecieron fallas que no se veían en la evaluación anterior, ya que esa no enviaba respuestas: el nodo de respuesta perdía el ID del correo después del agente y el saludo de algunas respuestas salía como texto de código. Ambas se corrigieron. Los correos, las respuestas y las observaciones están en [`evaluacion/prueba_10_correos/`](evaluacion/prueba_10_correos/).

### Limitaciones

Falta probar con una mayor cantidad de correos, ya que una cosa son los correos de prueba escritos a mano y otra la manera en que escribe una gran cantidad de personas. Además, los correos los escribió la misma persona que ajustó el prompt, por lo cual el resultado puede ser optimista. Por consiguiente, el siguiente paso es implementarlo con correos reales, guardar la información de lo que se respondió y compararla para saber qué hay que mejorar.

## Tecnologías

- **n8n** (autoalojado con Docker): orquestación del flujo
- **Google Gemini** (`gemini-3.5-flash-lite`): modelo de los tres agentes
- **Gmail API** (OAuth2): lectura de correos, descarga de adjuntos y respuestas
- **Google Sheets**: reglas de negocio por área
- **Extract from File**: texto de los PDF
- **Structured Output Parser**: validación de la salida con JSON Schema
- **HTML + CSS en línea**: plantillas de respuesta

## Cómo ejecutarlo

1. **Levantar n8n con Docker:**
   ```bash
   docker volume create n8n_data
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
   Abrir `http://localhost:5678`.
2. **Importar el flujo:** *Workflows → Import from File →* `CorreoIA.json`.
3. **Crear las credenciales** en n8n:
   - Gmail OAuth2 (cuenta de pruebas, no una personal)
   - Google Sheets OAuth2
   - API key de Google Gemini (Google AI Studio)
4. **Crear la hoja de reglas** en Google Sheets con las columnas `Categoria`, `Campos_Obligatorios` y `Campos_Opcionales` (una fila por área) y seleccionarla en el nodo *Get row(s) in sheet*.
5. **Activar el flujo** y enviar un correo de prueba a la cuenta configurada.

## Estructura

```text
├── CorreoIA.json                # Flujo de n8n para importar
├── proyecto_triaje_ia_n8n.md    # Documentación técnica detallada
├── evaluacion/                  # 40 correos de prueba, resultados, notebook y prueba con 10 correos
├── docs/img/                    # Captura del flujo
└── README.md
```

Las respuestas de prueba originales no se publican porque contienen correos y teléfonos reales.

## Próximos pasos

- [x] Armar un conjunto de 40 correos variados (ambiguos, sin datos, en otro idioma) y medir el % de aciertos por área
- [x] Probar el flujo completo con 10 correos enviados a la cuenta de triaje
- [ ] Probar con correos reales de clientes y comparar lo que se respondió
- [ ] Responder en el idioma del correo y no pedir datos que ya vienen en el PDF
- [ ] Guardar cada correo procesado en una hoja de registro para tener métricas (volumen por área, % con datos incompletos, tiempo de respuesta)
- [x] Manejar correos que no pertenecen a ninguna área
- [ ] Probar el mismo flujo con la API de Claude y comparar resultados
