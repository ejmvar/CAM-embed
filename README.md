Este proyecto propone:
Analizar contenidos de camaras (video, termicas, termograficas)
Analizar secuencias de audio y vibraciones (subsonicas, audio y ultrasonicas, por intensidad y fft)

## La intencion es:
producir material de auditoria a partir de mediciones reales
Aumentar el set de datos de forma sintetica agregando:
- ruido de video
- ruido de temperatura
- variaciones de amplitud e intensidad en las senales
- variaciones y ruido en las composiciones fft

Introducir el universo de datos de mantenimiento
- conocimiento de partes
- fechas de mantenimiento y operacion realizada



Tests:
- verificar que un dato se evalua y embebe
- verificar la repetibilidad para mismos valores
- verificar la variabilidad del vectorizado del embedding, la distancia entre valores reales y sinteticos segun la alteracion introducida


Evaluar resultados de las posibles "distancias" a calcular:
de postgresql pgvector:
- L2 (euclidea)
- inner product
- cosine distance
- Hamming
- Jaccard

Analizar que otras mediciones de distancia existen;
- que evaluan
- para que aplicaciones estan pensadas
- buscar mecanismos de evaluacion de los casos concretos bajo estudio

Verifications:
- use different models
- use different chunks for texts, resolutions for measurements, number of freqs in fft

Evaluation for RAG
- preguntas
- retrieved vectors and distance
- save queries demonstrating good retrieved values (metrics: recall and precision, false positives, failures)

Mejoramiento: Improvement, Enhancement
- use data obtained from "Evaluation for RAG" to change the model, or how we prepare data, to gain better results


Analizar que metricas permiten obtener resultados:
- evaluar cuando una consulta entrega respuestas cercanas a la realidad
- evaluar que mediciones de datos de campo aportan a la identificacion de issues reales (evaluar las distancias vectoriales para conocer que modelo/s proveen un grado de causalidad)





References:
[Dame 30 Minutos y te enseño a implementar un RAG con Embeddings -- BettaTech](https://www.youtube.com/watch?v=lBimeKh88OU)







