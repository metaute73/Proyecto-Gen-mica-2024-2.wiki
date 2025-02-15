# Reunión con Felipe Cabarcas Jaramillo 31/01/2025
[Grabación de la reunión](https://drive.google.com/file/d/14-pKatcQmwFmfi32KW-t4wKZMBqqwjsc/view?usp=drive_link)

# Ideas

* Cada experimento cuenta con una secuencia de scaffolds (cada fila del dataset).
* Eliminar los outliers descritos en las notas.
* Realizar el análisis estadístico con los datos limpios para cada experimento.
* Investigar más recursos.
* ¿Cómo vamos a medir la certeza de la clasificación?

# Expectativas

* El profesor Felipe nos va a enviar material de un canal de Youtube sobre ensamblajes para contextualizarnos más.
* Agendar más asesorías con el profesor Felipe para mostrar avances y comentar obstáculos e incovenientes.
* Incluso reuniones presenciales con un experto en genómica.

# Notas

* La secuenciación genómica de las bacterias puede compararse con un rompecabezas, donde cada fragmento representa una secuencia de bases nitrogenadas (A, G, C, T). En un dataset de secuenciación, la longitud del ensamblaje corresponde a la cantidad total de bases en cada scaffold. Sin embargo, cuando la longitud de un ensamblaje es inferior a 1000 bases, la información obtenida se vuelve poco representativa para una clasificación confiable.

* Adicionalmente, la profundidad de secuenciación es un factor clave en el análisis. Si la profundidad de ciertos scaffolds es demasiado alta, pueden considerarse como outliers, lo que indica posibles problemas en la calidad del ensamblaje. Para mejorar la calidad del análisis, podemos eliminar los scaffolds con una longitud inferior a 1000 bases y aquellos cuya profundidad sea considerada un outlier. Un criterio adecuado para identificar outliers en la profundidad es detectar los scaffolds cuya profundidad supere tres desviaciones estándar de la media.

* Otra variable relevante en el análisis es el número de altallels. Si en una muestra se detectan más de 80 altallels en total, esto podría indicar contaminación, la presencia de más de dos especies bacterianas, o una posible mutación en la bacteria en estudio. En general, un menor número de altallels es deseable para una clasificación precisa.

>[!NOTE] 
>Para complementar este análisis, debemos revisar el recurso sobre "Secuenciación y ensamblajes de bacterias" que nos proporcionará el profesor Felipe. Este documento podría aportar información clave sobre las mejores prácticas y metodologías en el ensamblaje de genomas bacterianos.

* Cada **read** obtenido en el proceso de secuenciación contribuye al ensamblaje final y es fundamental para determinar la estadística de profundidad. Una estrategia visual útil consiste en graficar la profundidad (depth) frente a la longitud (length) de los scaffolds. Si en esta representación observamos dos o más picos en los scaffolds de mayor longitud, es probable que estemos analizando más de una especie bacteriana en la muestra.