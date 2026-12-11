---
id: uigenerativa
title: "UI Generativa"
sidebar_label: "📄 UI Generativa"
description: "UI Generativa"
---


## **La UI Generativa**

![UI Generativa](img/ui-info.jpg)

La **UI generativa** representa un cambio estructural en el diseño de productos digitales: en lugar de ofrecer las mismas pantallas fijas para todo el mundo, la interfaz **ensambla dinámicamente su diseño, nivel de profundidad e interacción en tiempo real** según quién es el usuario, qué intenta hacer y en qué contexto se encuentra.

A diferencia de la personalización tradicional —que solo hace ajustes superficiales como cambiar un saludo o mostrar un *banner* de recomendación—, la UI generativa **reestructura la interfaz de forma real**, modificando el orden de los módulos y la complejidad de las funciones visibles.

![UI Generativa](img/ui-generativa.jpg)

### ¿Cómo funciona?
El sistema opera a partir de tres tipos principales de señales:
* **Rol del usuario:** Adapta los *widgets* iniciales y el lenguaje según el perfil (por ejemplo, finanzas, marketing u operaciones).
* **Patrones de comportamiento:** Mide el ritmo de clics (lento o rápido), la frecuencia de uso de funciones y la tasa de errores; si detecta que el usuario se equivoca o se atasca, simplifica el flujo y muestra guías de ayuda.
* **Contexto en tiempo real:** Ajusta prioridades según la hora del día, el dispositivo (móvil o escritorio) y el tiempo transcurrido desde la última visita (mostrando resúmenes de novedades si vuelve tras una pausa).

### Reducción de carga cognitiva
El objetivo principal es que cada persona vea solo lo necesario para su nivel de dominio actual, reduciendo el esfuerzo mental:
* **Para principiantes:** Muestra entre **3 y 5 elementos esenciales**, botones de acción grandes, lenguaje sencillo, barras de progreso y guías integradas.

* **Para usuarios avanzados:** Despliega **más de 15 módulos de datos**, filtros personalizados, funciones avanzadas visibles y paletas de atajos de teclado, ocultando los tutoriales por defecto.

A medida que el usuario gana experiencia, el propio sistema lo promueve gradualmente de una vista simple a una más densa.

### Trabajo de diseño
Con la UI generativa, los diseñadores dejan de entregar maquetas estáticas pantalla por pantalla y pasan a **diseñar las reglas, señales, criterios de evaluación y sistemas de componentes** que la IA utiliza para construir las vistas bajo demanda. Del lado técnico, los equipos mantienen un único sistema adaptativo en lugar de múltiples vistas paralelas.

Este enfoque se apoya en tres capas de herramientas:
1. **Diseño y prototipado:** Herramientas como **Figma Make**, **Galileo AI** y **Uizard**.
2. **Generación en tiempo de ejecución:** Plataformas como **Vercel v0**, **Builder.io** y **Plasmic**.
3. **Orquestación de IA:** *Frameworks* como **LangChain** conectados a modelos de razonamiento (APIs de **OpenAI**, **Claude** o **Gemini**).

### Ejemplos
* **Netflix:** No solo recomienda títulos, sino que genera miniaturas distintas de una misma serie según los elementos visuales que tienen mayor probabilidad de atraer a cada usuario.
* **Notion AI:** Adapta barras laterales, atajos y bloques sugeridos según el comportamiento reciente en el espacio de trabajo.
* **Caso *fintech*:** Un producto de analítica financiera reemplazó seis vistas de reportes diseñadas a mano por una sola vista adaptativa impulsada por IA, logrando una **reducción del 27% en tickets de soporte** sin cambiar los datos subyacentes.
* **Apple (iOS 26):** Con **Liquid Glass**, la capa translúcida adapta profundidad, luz y movimiento según el contexto del usuario a nivel de sistema operativo.

### Beneficios y retos a tener en cuenta
Además de reducir la carga cognitiva y el mantenimiento a largo plazo, las empresas que destacan en personalización con IA generan un **40% más de ingresos**. Sin embargo, las fuentes advierten varios desafíos importantes:
* **Privacidad y vigilancia:** Rastrear el comportamiento exige transparencia y controles claros para no generar rechazo en el usuario.
* **Consistencia y calidad:** Generar interfaces sin validación ("*vibe-coded*") deteriora la experiencia; se necesita un **sistema de diseño semántico** que acote lo que la IA puede crear.
* **Depuración y accesibilidad:** Como cada usuario ve una interfaz distinta, se vuelve obligatorio contar con registros para reproducir errores y con capas de evaluación que aseguren el cumplimiento de estándares como **WCAG**.
* **Cuándo evitarla:** No conviene en flujos lineales simples, productos de bajo volumen o entornos críticos donde la previsibilidad estricta es indispensable.


La **UI generativa** es un paradigma de ingeniería de software y diseño de interfaces donde un modelo de inteligencia artificial —generalmente un LLM— genera, selecciona o adapta dinámicamente los componentes gráficos de una aplicación en tiempo real según la intención del usuario, en lugar de limitarse a responder con texto plano o depender exclusivamente de pantallas estáticas preprogramadas.

En el desarrollo tradicional, el ingeniero define de antemano cada vista, formulario y flujo de navegación en tiempo de diseño (*design-time*). En la UI generativa, la interfaz pasa a ser una salida más del modelo en tiempo de ejecución (*runtime*): si consultas por el clima, renderiza una tarjeta meteorológica interactiva; si pides comparar métricas clínicas o financieras, construye un gráfico o una tabla filtrable al instante.

### Retos principales

Los principales retos actuales de la **UI generativa** abarcan aspectos técnicos, de experiencia de usuario y de negocio:

* **Privacidad y sensación de vigilancia:** Para adaptar la interfaz, el sistema requiere rastrear el comportamiento del usuario, algo que suele aceptarse en plataformas como Netflix pero que genera rechazo en otros contextos, como los sitios de comercio minorista. Por ello, la transparencia y los controles de privacidad visibles son indispensables.
* **Calidad y riesgo de interfaces sin validación:** Una encuesta de Lyssna de diciembre de 2025 señaló las interfaces generativas lanzadas sin validación (*"vibe-coded"*) como la tendencia más dañina en el diseño de productos. De forma similar, un informe de zeroheight indicó que la calidad es la principal preocupación de los equipos y que el 59% reporta que la IA está generando interfaces fuera del sistema de diseño.
* **Pérdida de consistencia de marca:** Cuando cada usuario ve una interfaz distinta, la coherencia de la marca se erosiona. La solución pasa por contar con un sistema de diseño semántico que acote lo que la IA puede generar, aunque hoy solo el 17% de los equipos considera que su documentación está realmente preparada para que la lean agentes de IA.
* **Confianza del usuario y fricción en los *prompts*:** La confianza es el problema central de diseño en las experiencias con IA, lo que obliga a incluir estados que muchos equipos omiten: fuentes o citas, etiquetas de certeza, una función de deshacer efectiva y tarjetas de fallo con salida manual. A esto se suma la "parálisis de la caja en blanco" cuando se obliga al usuario a redactar su intención desde cero.
* **Complejidad de depuración (*debugging*):** Al reportarse un error, el equipo de ingeniería no puede reproducir fácilmente la interfaz exacta que vio el usuario, por lo que se vuelve obligatorio implementar infraestructura de registro (*logging*) y reproducción (*replay*).
* **Accesibilidad y cumplimiento normativo:** Los diseños adaptativos deben seguir cumpliendo normativas como WCAG y ADA, lo cual exige una capa de evaluación adicional que muchos equipos subestiman. Además, si la documentación de los componentes no especifica explícitamente qué teclas realizan cada acción, los agentes de IA fallan al construir interacciones accesibles.
* **Mayor inversión inicial y límites de aplicación:** Construir la capa de reglas, la infraestructura de señales y los componentes cuesta más que diseñar pantallas estáticas, por lo que el retorno se obtiene a escala y no en un MVP. Tampoco es recomendable en flujos lineales simples, productos de bajo volumen o entornos críticos donde una interfaz estática y predecible resulta más segura.


### Arquitectura y patrones

Desde la ingeniería de frontend y sistemas agénticos, la UI generativa se clasifica en tres niveles según el grado de control que conserva el desarrollador frente a la autonomía del modelo:

| Patrón | Control | Libertad | Mecanismo técnico | Caso de uso ideal |
| --- | --- | --- | --- | --- |
| **1. Estática / Controlada** | **Alto** | **Baja** | El equipo construye un catálogo fijo de componentes (React, Vue, etc.). El modelo usa *Tool Calling* para elegir qué componente mostrar e inyectarle propiedades (`props`) validadas con esquemas (ej. Zod). | Flujos transaccionales críticos, reservas, paneles médicos o financieros donde la consistencia y seguridad son prioritarias. |
| **2. Declarativa** | **Medio** | **Media** | El modelo devuelve una especificación estructurada (JSON/JSONL) que describe la jerarquía de layout, formularios o tarjetas, y el cliente la traduce a sus propios componentes nativos. | Aplicaciones multiplataforma (web y móvil) mediante protocolos como **A2UI** (Google) u **Open-JSON-UI**. |
| **3. Abierta (*Open-Ended*)** | **Bajo** | **Alta** | El modelo sintetiza directamente código ejecutable (`HTML/CSS/JS`, `SVG` o aplicaciones completas) que se renderiza dentro de un contenedor aislado (*sandbox* / `iframe`). | Simulaciones interactivas, visualizaciones de datos a medida, diagramas complejos y exploración libre. |

### Flujo de ejecución

1. **Intención y contexto:** El usuario realiza una solicitud en lenguaje natural o interactúa con el estado actual de la aplicación.
2. **Orquestación y herramientas:** El agente evalúa el contexto, invoca herramientas de backend o servidores MCP para obtener datos reales.
3. **Transmisión (*Streaming*):** Mediante protocolos de transporte como **AG-UI** o *Server-Sent Events*, el servidor transmite de forma incremental tanto el razonamiento textual como los fragmentos estructurados de la interfaz.
4. **Hidratación y renderizado:** El cliente (usando frameworks como **Vercel AI SDK** o **CopilotKit**) valida el esquema recibido y monta los componentes interactivos en el DOM sin recargar la página.

<center>
<figure>
![Flujo UI Generativa](img/ui-flujo.jpg)
<figcaption>Flujo unidireccional de estado y renderizado en React. Fuente: Made with Google AI</figcaption>
</figure>
</center>

## **Protocolos**

Para entender el ecosistema actual de **UI generativa** (*GenUI*), el punto clave es que **A2UI**, **AG-UI** y **MCP Apps** no compiten por exactamente el mismo espacio: operan en **capas distintas de la pila agéntica**. Mientras unos definen *qué* componentes dibujar, otros establecen *cómo* viajan los eventos en tiempo real o *cómo* una herramienta expone su propia interfaz embebida.

En una arquitectura completa, un agente puede utilizar **MCP** para consultar datos en el backend, generar la definición declarativa de la interfaz con **A2UI**, y transmitirla de forma incremental hacia el navegador mediante el canal de eventos de **AG-UI**.


### Arquitecturas

#### **AG-UI (*Agent-User Interaction Protocol*)**

Impulsado por CopilotKit y adoptado ampliamente como estándar de comunicación en tiempo real, **AG-UI es la capa de transporte y ciclo de vida** entre el agente y la aplicación cliente.

* **Rol en la pila:** Actúa como un bus de eventos bidireccional y orientado a *deltas* (cambios incrementales), similar a lo que representa WebSocket o SSE en aplicaciones web tradicionales, pero tipado para agentes.
* **Mecánica:** No dicta qué aspecto tiene la interfaz ni impone un formato visual único. En su lugar, estandariza eventos de ejecución (`RUN_STARTED`, `TOOL_CALL_START`, `STATE_DELTA`, `USER_ACTION`) para sincronizar el estado compartido entre frontend y backend. Puede transportar cargas útiles en formato A2UI, Open-JSON-UI o llamadas a componentes locales.

#### **A2UI (*Agent-to-User Interface*)**

Desarrollado por Google como estándar abierto agnóstico del framework, **A2UI es una especificación declarativa de interfaz**.

* **Rol en la pila:** Define el *qué* se debe renderizar sin enviar código ejecutable (ni HTML ni JavaScript).
* **Mecánica:** La aplicación cliente registra previamente un **catálogo de componentes nativos aprobados** (por ejemplo, `Card`, `DatePicker`, `Chart` en React, Angular, Flutter o SwiftUI). El agente emite un flujo estructurado en JSON/JSONL (`surfaceUpdate`, enlace de datos reactivo) que describe la jerarquía visual y los datos. El cliente hidrata ese árbol usando su propio sistema de diseño, garantizando consistencia visual y aislamiento ante inyección de código.

#### **MCP Apps (Extensión UI del *Model Context Protocol*)**

Construido sobre el estándar MCP (Anthropic / Linux Foundation), **MCP Apps permite que un servidor de herramientas entregue su propia interfaz interactiva autocontenida** al cliente anfitrión (*host*).

* **Rol en la pila:** Extiende el protocolo servidor-herramienta para incluir vistas enriquecidas ligadas a recursos (`ui://`).
* **Mecánica:** Cuando el agente invoca una herramienta MCP, el servidor devuelve referencias a paquetes web estándar (`HTML + CSS + JS`) que la aplicación anfitriona monta dentro de un entorno aislado (**`iframe` con *sandbox***). La interfaz embebida se comunica de vuelta con el agente y el servidor MCP mediante mensajes JSON-RPC sobre el canal del propio protocolo.



### Comparativa técnica

| Dimensión | **AG-UI** | **A2UI** | **MCP Apps** |
| --- | --- | --- | --- |
| **Capa arquitectónica** | Transporte de runtime y sincronización de estado. | Especificación declarativa de UI. | Empaquetado de UI acoplado a herramientas MCP. |
| **Formato de carga (*Payload*)** | Flujo de eventos tipados (`STATE_DELTA`, `USER_ACTION`). | Árbol JSON declarativo + vinculación de datos. | Código web estándar (`HTML`, `CSS`, `JavaScript`). |
| **Motor de renderizado** | Agnostico (delega en el cliente o en A2UI). | Componentes nativos del host (React, Flutter, SwiftUI, etc.). | `iframe` aislado (*sandboxed*) dentro de la app anfitriona. |
| **Consistencia visual** | Depende del renderizador acoplado. | **Alta:** hereda automáticamente el sistema de diseño del cliente. | **Baja/Media:** estilos propios del servidor MCP (riesgo de desajuste visual). |
| **Portabilidad** | Web y móvil mediante clientes de eventos. | **Multiplataforma nativa** (*write-once, render-natively*). | Limitada a entornos web o *WebViews*. |
| **Modelo de seguridad** | Validación de esquemas de eventos y estado. | Basado en capacidades: solo renderiza componentes del catálogo permitido. | Aislamiento por navegador mediante políticas CSP y atributos `sandbox` en `iframe`. |


### Como elegir 
**(y cómo combinarlos)**

* **Usa AG-UI + A2UI** cuando desarrolles una aplicación propia (por ejemplo, una plataforma clínica, financiera o un SaaS empresarial) donde necesitas **latencia mínima, tipado estricto, cumplimiento de seguridad** y que cada formulario o tabla generada luzca exactamente igual que el resto de tu sistema de diseño.

* **Usa MCP Apps** cuando quieras distribuir o consumir herramientas de terceros con interfaces altamente especializadas (como editores visuales, lienzos 2D/3D, reproductores o visores complejos) que deben funcionar dentro de múltiples clientes agénticos sin que cada cliente tenga que programar esos componentes desde cero.

* **Patrón híbrido:** En arquitecturas modernas es posible incrustar una vista de **MCP App** dentro de una superficie **A2UI** para casos que exigen un lienzo libre, manteniendo el resto de la aplicación bajo componentes nativos declarativos transportados por **AG-UI**.


## **Preparacion con IA**

Para que un sistema de diseño funcione con agentes de inteligencia artificial, el reto principal no está solo en la infraestructura técnica (como servidores MCP, archivos `llms.txt` o *pipelines* de *tokens*), sino en **cómo está escrita la documentación**. A diferencia de un humano, un agente de IA lee la página de forma literal y no puede rellenar huecos por intuición ni preguntar al equipo por chat.


### Acciones claves

Estas son las acciones clave para preparar tu sistema de diseño para la IA:

#### 1. Publica la API y los *tokens* como texto legible
* **Datos explícitos en la página:** Los *props*, tipos, valores por defecto y *tokens* deben existir como texto plano en la documentación —idealmente generados directo desde el código mediante estándares como *Custom Elements Manifest* o el formato de *Design Tokens*. Si esa información está oculta tras pestañas interactivas o solo en otro sitio sin texto accesible, el agente reportará que no existe o alucinará la respuesta.
* **Semántica sobre estética:** Los componentes deben documentar su significado y reglas de uso estructuradas, no solo sus especificaciones visuales, para que la IA pueda ensamblar interfaces respetando la marca.

#### 2. Elimina la ambigüedad y define la fuerza de cada regla
* **Usa niveles de obligación claros:** La prosa ambigua (como *"evita usar más de un botón primario cuando sea posible"*) hace que la IA trate la instrucción como opcional o absoluta al azar, generando inconsistencias. Siguiendo especificaciones como la *Design System Documentation Spec* (DSDS), clasifica cada regla explícitamente como **`must`** (obligatorio), **`must-not`** (prohibido), **`should`** (recomendado) o **`should-not`** (desaconsejado).
* **Documenta lo que NO está permitido:** No cubras únicamente el caso de uso ideal. Si no se debe combinar una variante *ghost* con un tono *destructive*, escríbelo de forma explícita; de lo contrario, el agente creará esa combinación si alguien se la pide.

#### 3. Especifica la accesibilidad tecla por tecla
* Decir que un componente es *"accesible por teclado"* no le sirve a un agente.
* Detalla exactamente **qué hace cada tecla** (`Enter`, `Space`, `Escape`, `Tab` y las flechas), qué ocurre con los elementos deshabilitados y adónde debe moverse el foco al cerrar un diálogo o menú.

#### 4. Automatiza la sincronización con criterio
* **Genera lo técnico, redacta el criterio:** Automatiza la actualización de tablas de *props* y valores de *tokens* directamente desde el código, y reserva la escritura humana para explicar *cuándo*, *por qué* y *qué no hacer* con cada componente.
* **Detén la automatización si hay desfase:** Si el diseño en Figma cambia pero el código aún no (o viceversa), un agente automatizado debe marcar esa discrepancia (*drift*) y detenerse para no documentar información errónea.

#### 5. Prueba rápida para auditar tus guías hoy mismo
Antes de reestructurar toda tu documentación, puedes hacer estas comprobaciones manuales en una página de componente:
1. **Desactiva JavaScript** y recarga la página: ¿sigue viéndose el contenido?
2. **Copia los datos:** ¿puedes seleccionar y copiar los *props*, tipos y valores por defecto como texto?
3. **Revisa las menciones de accesibilidad:** ¿indican qué tecla ejecuta cada acción?
4. **Busca palabras vagas** como *"evitar"* o *"en lo posible"*: ¿queda claro si es un `must` o un `should`?
5. **Piensa en una combinación inválida** de *props*: ¿está escrita en alguna parte?
6. **Haz la misma pregunta 5 veces** a un agente sobre tu documentación: si te da respuestas distintas, hay ambigüedad en el texto.


### Herramientas

La UI generativa se apoya en **tres capas de herramientas**: herramientas de diseño que producen componentes adaptativos, motores de IA que deciden qué mostrar y *frameworks* que ensamblan la interfaz en tiempo de ejecución.

#### 1. Diseño y prototipado
* **Figma Make:** Genera componentes, diseños e interfaces completas a partir de indicaciones en lenguaje natural; los equipos que la utilizan logran lanzar entre un 40% y un 60% más rápido.
* **Galileo AI:** Convierte *prompts* en interfaces de usuario y se usa para prototipar variantes adaptativas rápidamente antes de pasar a desarrollo.
* **Uizard:** Permite prototipar UI generativa sin necesidad de ser diseñador, resultando útil para demostraciones ante *stakeholders* y pruebas de flujos adaptativos.

#### 2. Generación de UI en tiempo de ejecución (*runtime*)
* **Vercel v0:** Transforma lenguaje natural en componentes de React, por lo que los equipos de ingeniería la emplean para construir la biblioteca de componentes que el sistema adaptativo ensambla en tiempo real.
* **Builder.io:** Es un CMS visual *headless* con personalización impulsada por IA que adapta los diseños según el segmento de audiencia sin requerir intervención de ingeniería.
* **Plasmic:** Constructor visual que permite llevar componentes adaptativos directamente a producción en aplicaciones de React, Vue o Next.js.

#### 3. Orquestación de IA y señales
* **LangChain:** *Frameworks* utilizados para construir la capa lógica de IA que lee las señales de comportamiento del usuario y decide qué elementos renderizar.
* **APIs de OpenAI, Claude y Gemini:** Actúan como la capa de razonamiento que interpreta el contexto y genera la respuesta adecuada en tiempo real.

Además, para asegurar que los agentes de IA no rompan la consistencia de marca al construir estas interfaces, también se utilizan herramientas como **DS ARC**, que audita la documentación de los sistemas de diseño para verificar qué tan legible es para las máquinas.



## **Backend con FastAPI**

Para implementar un servidor en **Python con FastAPI** que combine **AG-UI** y **A2UI**, se separa la responsabilidad en dos niveles: **AG-UI** actúa como el canal de transporte de eventos en tiempo real mediante SSE, mientras que **A2UI** define la carga útil JSON declarativa que describe qué componentes nativos debe renderizar el cliente.

En lugar de enviar HTML crudo, el backend transmite eventos tipados (`RUN_STARTED`, `CUSTOM` o `STATE_SNAPSHOT`, `RUN_FINISHED`) con el esquema visual (`surfaceUpdate` y `dataModelUpdate`) para que el frontend lo hidrate de forma segura usando su propio catálogo de componentes.


### Estructura del proyecto

Organiza el servidor separando los contratos de datos (Pydantic), el generador de superficies A2UI y el punto de entrada asíncrono en FastAPI:

```text
genui_backend/
├── pyproject.toml
└── app/
    ├── __init__.py
    ├── schemas.py      # Modelos tipados de eventos AG-UI y mensajes A2UI
    ├── ui_builder.py   # Constructor de superficies declarativas A2UI
    └── main.py         # Endpoint FastAPI con StreamingResponse (SSE)

```


### Guía de implementación

1. **Inicializar el entorno y dependencias:** Requiere Python 3.11+ y gestor uv.
Crea el proyecto e instala `fastapi`, `uvicorn` y `pydantic` para validar estrictamente la salida estructurada antes de transmitirla al cliente.

```bash
uv init genui_backend
cd genui_backend
uv add fastapi uvicorn pydantic

```

2. **Definir los modelos tipados AG-UI y A2UI:** Garantiza contratos estrictos en app/schemas.py.
Modela los sobres de eventos del ciclo de vida **AG-UI** y las operaciones declarativas de **A2UI** (`surfaceUpdate` para la estructura del árbol de componentes y `dataModelUpdate` para enlazar los valores reactivos).

```python
# app/schemas.py
from typing import Any, Literal
from pydantic import BaseModel, Field

class AgentRunInput(BaseModel):
    thread_id: str
    run_id: str
    prompt: str

class A2UIComponent(BaseModel):
    id: str
    component: dict[str, Any]

class A2UISurfaceUpdate(BaseModel):
    surfaceId: str
    components: list[A2UIComponent]

class A2UIDataModelUpdate(BaseModel):
    surfaceId: str
    contents: dict[str, Any]

class AGUIEvent(BaseModel):
    type: Literal[
        "RUN_STARTED",
        "TEXT_MESSAGE_CONTENT",
        "CUSTOM",
        "RUN_FINISHED",
        "RUN_ERROR",
    ]
    threadId: str | None = None
    runId: str | None = None
    name: str | None = None
    value: dict[str, Any] | None = None
    delta: str | None = None

```

3. **Construir el generador declarativo A2UI:** Separación entre estructura visual y datos en app/ui_builder.py.
Define una función que traduzca el resultado de negocio o de un LLM hacia componentes del catálogo permitido en el cliente (por ejemplo, `Card`, `Text`, `MetricBadge`, `ActionButton`), utilizando JSON Pointer para vincular datos dinámicos.

```python
# app/ui_builder.py
from app.schemas import A2UIComponent, A2UISurfaceUpdate, A2UIDataModelUpdate

def build_clinical_summary_surface(
    surface_id: str, patient_name: str, risk_score: float, recommendation: str
) -> list[dict]:
    # 1. Definición de la jerarquía visual (sin código ejecutable)
    surface = A2UISurfaceUpdate(
        surfaceId=surface_id,
        components=[
            A2UIComponent(
                id="root_card",
                component={
                    "Card": {
                        "title": {"path": "/header/title"},
                        "children": ["metric_row", "advice_text", "confirm_btn"],
                    }
                },
            ),
            A2UIComponent(
                id="metric_row",
                component={
                    "MetricBadge": {
                        "label": "Índice de Riesgo",
                        "value": {"path": "/metrics/riskScore"},
                    }
                },
            ),
            A2UIComponent(
                id="advice_text",
                component={"Text": {"text": {"path": "/clinical/recommendation"}}},
            ),
            A2UIComponent(
                id="confirm_btn",
                component={
                    "Button": {
                        "label": "Registrar en ficha",
                        "action": {"name": "SAVE_ASSESSMENT"},
                    }
                },
            ),
        ],
    )

    # 2. Enlace de datos reactivo (Data Model)
    data_model = A2UIDataModelUpdate(
        surfaceId=surface_id,
        contents={
            "header": {"title": f"Evaluación: {patient_name}"},
            "metrics": {"riskScore": f"{risk_score:.1f}%"},
            "clinical": {"recommendation": recommendation},
        },
    )

    return [
        {"surfaceUpdate": surface.model_dump()},
        {"dataModelUpdate": data_model.model_dump()},
    ]

```

4. **Implementar el endpoint SSE con FastAPI:** Transmisión asíncrona incremental en app/main.py.
Expón una ruta `POST /agent/run` que retorne un `StreamingResponse` con tipo MIME `text/event-stream`. Cada evento AG-UI se serializa como una línea `data: <json>\n\n`.

```python
# app/main.py
import asyncio
from collections.abc import AsyncGenerator
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import StreamingResponse

from app.schemas import AGUIEvent, AgentRunInput
from app.ui_builder import build_clinical_summary_surface

app = FastAPI(title="AG-UI + A2UI Server")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

def format_sse(event: AGUIEvent) -> str:
    return f"data: {event.model_dump_json(exclude_none=True)}\n\n"

async def agent_event_stream(payload: AgentRunInput) -> AsyncGenerator[str, None]:
    # 1. Inicio de ejecución AG-UI
    yield format_sse(
        AGUIEvent(type="RUN_STARTED", threadId=payload.thread_id, runId=payload.run_id)
    )
    await asyncio.sleep(0.2)

    # 2. Mensaje textual progresivo opcional
    yield format_sse(
        AGUIEvent(
            type="TEXT_MESSAGE_CONTENT",
            delta="Analizando parámetros clínicos y generando vista interactiva...",
        )
    )
    await asyncio.sleep(0.3)

    # 3. Emisión de mensajes declarativos A2UI encapsulados en evento CUSTOM AG-UI
    a2ui_messages = build_clinical_summary_surface(
        surface_id="clinical_card_01",
        patient_name="Paciente #408",
        risk_score=18.4,
        recommendation="Control preventivo en 30 días y revisión de biomarcadores.",
    )

    for msg in a2ui_messages:
        yield format_sse(
            AGUIEvent(type="CUSTOM", name="a2ui_message", value=msg)
        )

    # 4. Cierre limpio del ciclo de vida
    yield format_sse(
        AGUIEvent(type="RUN_FINISHED", threadId=payload.thread_id, runId=payload.run_id)
    )

@app.post("/agent/run")
async def run_agent(payload: AgentRunInput) -> StreamingResponse:
    return StreamingResponse(
        agent_event_stream(payload),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            "X-Accel-Buffering": "no",  # Evita buffering en proxies inversos como Nginx
        },
    )

```


5. **Ejecutar y verificar el flujo de eventos:** Prueba local con Uvicorn y cURL.
Inicia el servidor ASGI y valida con `curl -N` que los eventos se emitan de forma incremental sin esperar al cierre de la conexión.

```bash
# Terminal 1: levantar servidor
uv run uvicorn app.main:app --reload --port 8000

# Terminal 2: consumir flujo SSE en tiempo real
curl -N -X POST http://localhost:8000/agent/run \
  -H "Content-Type: application/json" \
  -d '{"thread_id": "th_01", "run_id": "run_01", "prompt": "Evaluar riesgo"}'

```


---

### Detalles clave de producción

* **Integración con LLMs (*Structured Outputs*):** En lugar de construir el árbol manualmente como en `ui_builder.py`, puedes pasar los esquemas Pydantic (`A2UISurfaceUpdate`) directamente al parámetro `response_format` de un LLM o agente (PydanticAI, LangGraph) para que el modelo seleccione los componentes dinámicamente garantizando 100% de validez sintáctica.
* **Desacoplamiento de acciones del usuario:** Cuando el usuario presiona el botón `confirm_btn` en el frontend, el cliente envía un nuevo `POST` con el evento `USER_ACTION` (`name: "SAVE_ASSESSMENT"`), permitiendo que FastAPI ejecute la transacción en base de datos y devuelva únicamente un `dataModelUpdate` parcial sin redibujar toda la interfaz.