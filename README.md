# Clasificador de tickets de soporte con LLM local

Automatización que toma tickets de soporte en texto libre y devuelve área, categoría y urgencia en JSON estructurado — corriendo 100% local, sin API keys, costo cero por inferencia.

## Por qué

Clasificar tickets a mano es repetitivo y no escala. La alternativa obvia es "pegarle a la API de OpenAI", pero eso significa mandar datos de soporte (potencialmente sensibles) a un tercero y pagar por token. Este proyecto prueba que se puede resolver el mismo problema con un modelo corriendo en la propia GPU, con el mismo cuidado de seguridad que se aplica en infraestructura productiva.

## Arquitectura

```
Trigger manual
   │
   ▼
Code node (tickets de entrada)
   │
   ▼
Basic LLM Chain ──── Ollama Chat Model (qwen2.5:7b, temperatura 0, num_ctx 16384)
   │
   ▼
Code node (parseo defensivo de la salida)
   │
   ▼
JSON estructurado: { area, categoria, urgencia }
```

**Stack:** n8n self-hosted (Docker) + Ollama (GPU local) + qwen2.5:7b.

## Decisiones técnicas y por qué

**Parseo defensivo en vez de Structured Output Parser.** La primera versión usaba el parser rígido de n8n. Funcionaba con 1 ticket y fallaba con 5: el modelo a veces envolvía la salida en `{"output": {...}}`, y además se quedaba sin contexto (8192 tokens por default, insuficiente para prompt + schema + ticket). Se probó el modo Auto-Fix, que resolvía el formato pero a costa de reintentos: 11 llamadas para 5 tickets, 2,2x de sobrecosto.

La solución fue abandonar el parser rígido y reemplazarlo por un nodo Code con `JSON.parse` tolerante: limpia fences de markdown, desenvuelve la capa `output` si aparece. Veinte líneas, cero reintentos, un llamado por ticket. Bajó el tiempo de corrida de 26s a 9,8s.

**Lección:** ante un componente no determinista, no le exijas salida perfecta — hacé tolerante al consumidor.

## Evals

Metodología: 5 tickets fijos, mismo set en las tres rondas, para que las mejoras sean comparables.

| Ronda | Parseo | Área | Categoría | Urgencia |
|---|---|---|---|---|
| 1 | 5/5 (100%) | 5/5 (100%) | 3/5 (60%) | 2/5 (40%) |
| 2 | 5/5 (100%) | 5/5 (100%) | 3/5 (60%) | **5/5 (100%)** |
| 3 | 5/5 (100%) | 5/5 (100%) | **5/5 (100%)** | 5/5 (100%) |

**Ronda 2 — urgencia:** el modelo nunca usaba `critica` ni `baja`, colapsaba todo en alta/media. El prompt listaba los niveles sin definir el criterio de cada uno. Se agregaron criterios explícitos (crítica = negocio parado, alta = una persona sin poder trabajar + presión de tiempo, media = degrada pero se puede seguir, baja = el usuario dice explícitamente que no corre apuro). Resultado: 40% → 100%.

**Ronda 3 — categoría:** antes de tocar el prompt, error analysis de los 2 fallos. Uno era el problema de siempre (categorías sin criterio). El otro —un ticket de "mouse lento" clasificado Hardware vs. la etiqueta esperada Software— resultó ser una **etiqueta ambigua propia**, no un error del modelo: el caso podía leerse de las dos formas. Se agregaron criterios con prioridad explícita entre las 6 categorías (Impresión > Acceso > Red > Hardware > Software > Otro, con regla de exclusión mutua). Resultado: 60% → 100%.

**Lección de evals:** antes de "arreglar" un fallo, verificar si la etiqueta esperada es en sí ambigua. No todo desacuerdo modelo-vs-esperado es un error del modelo.

## Lección general

Nombrar las opciones no alcanza. Un LLM necesita el criterio bajo el cual se elige cada opción, no solo la lista de opciones — esto se repitió en cada eval de este proyecto.

## Cómo correrlo

1. Docker Desktop con backend WSL2.
2. n8n self-hosted (`docker run` con volumen persistente, puerto 5678).
3. Ollama instalado con `qwen2.5:7b` descargado, `OLLAMA_HOST=0.0.0.0` para exponerlo al contenedor.
4. Importar el workflow (`workflow.json` en este repo).
5. Ejecutar el trigger manual.

## Estado actual

Validado sobre 5 tickets de prueba con las cuatro métricas al 100%. Próximo paso: escalar a una muestra real de 20-30 tickets.
