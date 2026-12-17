# Sonic · Conversaciones sobre fauna colombiana

## Semana 2 - IA

Sonic es un asistente conversacional web enfocado en la fauna colombiana, implementado en un archivo HTML autocontenido (`index.html`). Este documento describe el análisis de **impactos y responsabilidades** en el diseño, despliegue y uso de sistemas de Inteligencia Artificial, junto con la **lista de decisiones de uso responsable** aplicadas al proyecto.

## 1. Impactos y responsabilidades en el ciclo de vida de la IA

El desarrollo de asistentes basados en IA implica evaluar cómo las decisiones técnicas y de diseño afectan a los usuarios, a la información y al entorno en cada etapa:

| Etapa | Impactos potenciales | Responsabilidades clave |
| :--- | :--- | :--- |
| **Diseño** | Sesgos en los datos sobre biodiversidad local, alucinaciones (datos biológicos incorrectos) o tono inadecuado para el público objetivo. | Definir un alcance claro (fauna colombiana), establecer prompts y límites estrictos, y diseñar una interfaz transparente que no engañe al usuario sobre la naturaleza del asistente. |
| **Despliegue** | Costos computacionales y huella ambiental según el modelo elegido, exposición de claves API si se gestionan en el cliente, o falta de accesibilidad en dispositivos de bajos recursos. | Seleccionar modelos eficientes en tokens y costo, optimizar el rendimiento del frontend (archivo ligero y responsivo), proteger la privacidad y evitar la recolección innecesaria de datos. |
| **Uso** | Dependencia excesiva de la IA, difusión de desinformación sobre especies o uso del asistente fuera de su dominio (por ejemplo, asesoría veterinaria o legal sobre fauna silvestre). | Educar al usuario sobre las limitaciones del sistema, incentivar la verificación con fuentes científicas oficiales y ofrecer rutas claras cuando una consulta excede el alcance de Sonic. |

## 2. Decisiones de uso responsable aplicadas a Sonic (`index.html`)

Para mitigar los riesgos anteriores, en el diseño e implementación de **Sonic** se han tomado las siguientes decisiones concretas:

1. **Delimitación clara de dominio y propósito:** El asistente está especializado exclusivamente en conversaciones sobre fauna colombiana, evitando responder o improvisar sobre temas sensibles o fuera de su ámbito de conocimiento.
2. **Transparencia en la interfaz:** La identidad visual (`Sonic · Conversaciones sobre fauna colombiana`) comunica de forma directa el tema y propósito del sistema, con una estética natural y legible (`--selva`, `--papel`, tipografías del sistema) que facilita la lectura sin distraer ni confundir al usuario.
3. **Eficiencia y sostenibilidad (selección de modelo):** Al optimizar las respuestas para ser concisas y directas (evitando saludos innecesarios y exceso de tokens), se reduce tanto el consumo energético asociado a la inferencia como el costo operativo del servicio.
4. **Minimización de datos y privacidad:** Al operar como una interfaz web ligera y autocontenida en HTML/CSS/JS, no exige registros ni recopila datos personales sensibles del usuario para funcionar.
5. **Accesibilidad y compatibilidad:** El `index.html` incluye metadatos de viewport (`width=device-width,initial-scale=1`), idioma localizado (`lang="es-CO"`) y contraste definido en variables CSS para garantizar que sea accesible desde distintos dispositivos y pantallas.
6. **Prevención de desinformación:** El flujo del asistente contempla la importancia de mantener respuestas precisas y acotadas sobre las especies, reconociendo los límites del modelo frente a información científica especializada o actualizada.

## 3. Cómo visualizar el proyecto

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador web moderno (no requiere servidor ni instalación de dependencias adicionales).