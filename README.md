# -S4-D4-Autoaprendizaje-documentado-con-tecnolog-a-nueva

# ⚙️ Automatización con n8n: De Cero a un Flujo Real con IA, Airtable y Email

> **Bootcamp AI Developer — Sprint 4, Día 4**
> Autoaprendizaje documentado con tecnología nueva

---

## ¿Por qué n8n?

Cuando el proyecto requiere conectar herramientas, APIs y flujos automatizados sin construir todo desde cero, aparece una pregunta inevitable: *¿uso Zapier, Make, o algo más técnico que me dé control real?*

La respuesta que encontré fue **n8n** — una plataforma de automatización de flujos open source que puedes correr en tu propio servidor, conectar a prácticamente cualquier API, y que además soporta nodos de IA de forma nativa. No es solo "if this then that"; es un orquestador visual de lógica compleja.

Mi objetivo para este sprint: **construir un flujo funcional de extremo a extremo**, entender cómo funciona n8n por dentro y documentar el proceso honestamente, incluyendo los tropiezos.

---

## Lo que construí: Flujo de Captura → IA → Almacenamiento → Email

El proyecto fue un **workflow completo de procesamiento de formularios con IA** que sigue este recorrido:

```
Form Trigger → LLM via OpenRouter → Airtable → Email
```

Un usuario llena un formulario, n8n captura la respuesta, la envía a un modelo de lenguaje para procesarla o enriquecerla, guarda el resultado en Airtable y finalmente envía un email de confirmación automatizado.

### Stack técnico:

| Componente | Tecnología |
|---|---|
| Plataforma | n8n (self-hosted / cloud) |
| Trigger | Form Trigger nativo de n8n |
| LLM | OpenRouter API (modelo configurable) |
| Base de datos | Airtable |
| Notificación | Email (SMTP / nodo Email de n8n) |

### Arquitectura del flujo

```
[Form Trigger]
      ↓
  Captura campos del formulario (nombre, consulta, email)
      ↓
[HTTP Request → OpenRouter]
  Envía la consulta del usuario al LLM
  Recibe respuesta procesada
      ↓
[Airtable Node]
  Crea un nuevo registro con:
  - Datos del usuario
  - Respuesta del LLM
  - Timestamp
      ↓
[Email Node]
  Envía confirmación al usuario
  con la respuesta generada
```

### Nodos utilizados:

- **Form Trigger** — Genera un formulario web público directamente desde n8n sin código adicional
- **HTTP Request** — Para llamar a la API de OpenRouter con el payload del LLM
- **Airtable** — Conexión nativa para crear registros en una base de datos visual
- **Send Email** — Envío de email con contenido dinámico usando expresiones `{{ $json.campo }}`

---

## Cómo lo estudié

Mi proceso de aprendizaje fue completamente **orientado al flujo real**, no a tutoriales abstractos:

1. **Exploré la interfaz de n8n primero** sin leer documentación — quería entender la curva de aprendizaje "de cero". El editor visual es bastante intuitivo si ya tienes experiencia con herramientas como Figma o diagramas de flujo.

2. **Identifiqué el caso de uso antes de abrir un nodo** — el flujo Form → LLM → Airtable → Email lo planteé en papel antes de tocarlo en la herramienta.

3. **Usé la documentación de cada nodo específico** cuando llegué a él, no antes. n8n tiene documentación inline en cada nodo que es suficientemente clara para el uso básico.

4. **Debuggeé con el panel de ejecuciones** — n8n muestra el input y output de cada nodo en cada ejecución, lo cual acelera muchísimo identificar dónde falla algo.

---

## Dificultades reales que encontré

### 1. Las expresiones de n8n tienen su propia sintaxis

n8n usa `{{ $json.campo }}` para referenciar datos de nodos anteriores, pero la sintaxis puede volverse compleja cuando necesitas datos de nodos específicos (no solo el anterior). La notación `{{ $('NombreDelNodo').item.json.campo }}` no es obvia al principio y causó varios errores silenciosos — el campo aparecía vacío sin explicación clara.

**Lección:** Entender el modelo de datos de n8n (items, json, binary) es fundamental antes de construir flujos complejos. No asumir que `$json` siempre apunta a donde crees.

### 2. La llamada a OpenRouter vía HTTP Request requiere configuración manual

n8n no tiene un nodo nativo de OpenRouter, así que hay que usar el nodo **HTTP Request** y construir el payload manualmente en formato JSON. El header `Authorization: Bearer YOUR_KEY` y el `Content-Type: application/json` tienen que configurarse explícitamente, y el body del request tiene que seguir exactamente el formato de la API de OpenAI (que OpenRouter replica).

**Lección:** Cuando no hay nodo nativo, HTTP Request es tu mejor amigo — pero requiere leer la documentación de la API externa con cuidado.

### 3. Airtable y los tipos de campo

Al intentar guardar datos en Airtable, n8n enviaba los valores correctos pero Airtable los rechazaba porque el tipo de campo no coincidía — por ejemplo, intentar guardar texto en un campo de tipo "Number" o fecha en formato incorrecto en un campo "Date".

El error que devuelve Airtable es genérico ("Invalid value") y no indica cuál campo está fallando, lo que complica el debug.

**Lección:** Configurar Airtable primero con los tipos de campo correctos antes de conectarlo a n8n. La fuente de verdad es el schema de Airtable, no el flujo de n8n.

### 4. El nodo Email requiere configuración SMTP externa

Asumí que n8n tendría alguna forma de enviar emails sin configurar un servidor SMTP propio. No es el caso en la versión self-hosted. Tuve que configurar una cuenta de Gmail con contraseña de aplicación (App Password) para que funcionara, lo cual requiere activar la verificación en dos pasos primero.

**Lección:** En entornos self-hosted, cada integración "de infraestructura" (email, almacenamiento) requiere su propia configuración. No hay magia gratuita.

---

## Qué aprendí (más allá de los nodos)

n8n me enseñó que **la automatización bien hecha es diseño de sistemas**. Antes de tocar la herramienta, tienes que entender: ¿cuál es el trigger? ¿Qué datos fluyen? ¿Dónde pueden fallar? ¿Cómo manejas el error?

El panel de ejecuciones de n8n es probablemente su feature más subestimada. Ver exactamente qué entró y qué salió de cada nodo en cada ejecución convierte el debugging de "adivinar" a "leer".

También aprendí a valorar la **separación entre lógica y configuración** que n8n promueve. Los valores sensibles (API keys, credenciales) van en el sistema de credenciales de n8n, no hardcodeados en los nodos. Es una práctica que debería ser estándar en cualquier proyecto.

El modelo de **items** de n8n — donde cada nodo recibe y emite arrays de items — es un concepto que, una vez que lo entiendes, hace que todo el resto tenga sentido. Antes de entenderlo, muchos comportamientos parecen arbitrarios.

---

## Próximos pasos

- Agregar manejo de errores con nodos **Error Trigger** y rutas alternativas
- Explorar **webhooks** como trigger en lugar de formularios
- Integrar n8n con **Salesforce** para automatizar creación de casos desde flujos externos
- Implementar **sub-workflows** para reutilizar lógica común entre flujos
- Explorar el nodo **AI Agent** nativo de n8n para flujos más complejos

---

## Recursos que usé

- [Documentación oficial de n8n](https://docs.n8n.io/)
- [n8n Community Forum](https://community.n8n.io/)
- [OpenRouter API Docs](https://openrouter.ai/docs)
- [Airtable API Reference](https://airtable.com/developers/web/api/introduction)
