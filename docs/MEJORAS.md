# Ideas y límites que podrían abordarse

Este documento anota ideas para evaluar más adelante. **No son compromisos ni tienen plazos**: ninguna está implementada ni medida. Se revisan a medida que haya retroalimentación de personas que usen la herramienta.

Última revisión: 2026-12-03.

## 1. Verificar el significado clínico de lo que propone el modelo

**Hoy.** En el camino opcional con modelo de lenguaje, el modelo propone los datos clínicos de la ficha (códigos como LOINC, unidades, componentes, valores de ejemplo). La herramienta comprueba que sean válidos (por ejemplo, que el código exista en el catálogo de CL Core), pero **no comprueba que sean correctos** para lo que describe la especificación. Esa verificación la hace siempre una persona.

**Idea a evaluar.** Ver si la herramienta puede ayudar a esa verificación, sin sustituirla:
- Marcar en el informe cada dato clínico como «propuesto por el modelo, sin verificar».
- Mostrar, junto a cada código, su nombre oficial y la fuente, para que la persona lo contraste de un vistazo.
- Medir, sobre un conjunto de casos con respuesta conocida, cuántas propuestas del modelo coinciden con la respuesta correcta y de qué tipo son los errores.

**Qué habría que resolver antes.** Qué catálogos se pueden consultar y bajo qué licencias; cómo evitar que una verificación automática dé una falsa sensación de seguridad; y que la decisión final siga siendo de una persona.

## 2. Usos de IA a explorar

Todos son hipótesis. Cualquier uso nuevo debería cumplir, como mínimo: resultado comprobable por las herramientas deterministas (`revisar`, SUSHI, IG Publisher), revisión humana antes de usarlo, datos sintéticos en las pruebas y una medición antes de afirmar que funciona.

- Proponer filas del libro de Excel a partir de un texto, usando `revisar` como control.
- Resumir en lenguaje claro las diferencias entre dos versiones de una guía (la comparación en sí sería determinista).
- Redactar borradores de las páginas explicativas, siempre marcados como borrador.

## 3. Control de cambios entre versiones de una guía

Un comando que compare dos versiones de una guía (por ejemplo, dos versiones de CL Core) e informe qué perfiles, reglas o códigos cambiaron. Sería determinista, sin modelo.

## 4. Límites actuales que podrían ampliarse

- Solo FHIR R4 y CL Core 1.9.3.
- El camino con modelo cubre solo observaciones de signos vitales.
- No cubre modelos lógicos ni StructureMap.
- Al importar un paquete no se traen las páginas ni los textos explicativos.
- La validación con Docker no se probó en macOS.
- Aún no se probó con usuarios ajenos al desarrollo.
- El backend `anthropic` no está incluido en las mediciones de `docs/EXPERIMENTOS.md`.
- No hay integración continua (pruebas automáticas en cada cambio del repositorio).
