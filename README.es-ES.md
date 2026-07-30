

# TaintSQL: Seguimiento Dinámico de Flujos Implícitos de Granularidad Fina para Sentencias SQL

## Autores
**Wei Lin, Lu Zhang, Haotian Zhang, Kailai Shao, Mingming Zhang y Tao Xie.**

## Información General
**Este trabajo se publicará en las Actas de la 33.ª Conferencia Internacional IEEE sobre Ingeniería de Software de Confiabilidad (ISSRE 2022), Charlotte, NC, octubre de 2022.**

## Requisitos del Entorno

1. MutaIF: JDK 1.8 o 11, desarrollado con IntelliJ IDEA.
2. MockIF: .NET Framework 2.0, desarrollado con Visual Studio 2010.

## Ejecutar las demos

1. MutaIF: La función principal se encuentra en MutaSQL.java.
2. MockIF: La función principal se encuentra en MockSimpleDBTest.cs.

***Nota: Debido a la política de protección de datos de la empresa, el código fuente publicado aquí se considera como ejemplos de demostración del seguimiento de propagación de taint, no como el código real de nivel industrial interno de la empresa, y es solo para referencia.***

## Resumen del Artículo
Para abordar tareas de ingeniería de software como la evaluación de riesgos de seguridad, la gobernanza de cambios de software y el control de acceso en aplicaciones de bases de datos, los enfoques de análisis de taint para sentencias SQL se han adoptado comúnmente para realizar el seguimiento de flujos de información en estas aplicaciones.
Sin embargo, los enfoques existentes de análisis de taint no pueden realizar el seguimiento de flujos implícitos (es decir, dependencias de control entre fuentes y sumideros) para sentencias SQL, enfrentando los desafíos del código nativo/no administrado y la complejidad de los sistemas de gestión de bases de datos (DBMS).
Para abordar estos desafíos, en este artículo proponemos TaintSQL, un marco de análisis dinámico de taint (DTA) a nivel de celda (que mantiene una etiqueta de taint para cada celda de tabla) para realizar el seguimiento de flujos implícitos de granularidad fina en sentencias SQL.
Nuestro marco TaintSQL incluye dos técnicas novedosas, a saber, MutaIF y MockIF.
MutaIF tiene como objetivo realizar el seguimiento de flujos implícitos con relaciones causales, mientras que MockIF busca realizar el seguimiento dinámico de flujos implícitos en tiempo de ejecución.
Implementamos ambas técnicas de TaintSQL y las evaluamos en un conjunto de sujetos de prueba para determinar su efectividad y eficiencia.
Los resultados de la evaluación muestran que ambas técnicas realizan efectivamente el seguimiento de flujos implícitos de granularidad fina para sentencias SQL con una sobrecarga de tiempo de ejecución razonable.
Las puntuaciones F1 de MutaIF y MockIF son del 96.2% y 97.9%, respectivamente.
También llevamos a cabo un estudio industrial de MutaIF en una empresa internacional de TI (que da servicio a más de 1 000 millones de usuarios en todo el mundo y 80 millones de comerciantes).
La retroalimentación positiva de los ingenieros de software también demuestra la viabilidad del marco TaintSQL y la técnica MutaIF en entornos industriales.

## Características SQL compatibles

SELECT FROM, UPDATE SET, INSERT INTO, WHERE, AND, OR, NOT, funciones de agregación, etc.
