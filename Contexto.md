# 🧬 Proyecto de Genómica para Clasificación de Pureza

## 🎯 Objetivo

Elaborar un software que clasifique un experimento de cultivo y secuenciación genómica como:
- **Puro** 🧫
- **Mezcla de al menos dos** 🧬🔬
- **Impuro** 💀

## 📊 Datos

El resultado de cada experimento se presenta en un archivo CSV que contiene 5 columnas que especifican características de los Contigs (o Scaffolds) ensamblados en un experimento de secuenciación genómica de una bacteria cultivada:

- **Scaffold**: nombre del Contig. El ensamblador genera el nombre dándole un número y la profundidad media de este, de la siguiente manera: `Contig_Numero_ProfundidadMedia`.
- **Length**: Longitud total del contig.
- **GC**: Característica que se obtiene de contar el número de Cs y Gs de la secuencia, y dividiendo por el número total de bases del Contig.
- **Depth**: Profundidad media, obtenida del nombre.
- **AltAllels**: Número de alelos alternativos en el Contig. Después de ensamblar, se mapean los reads originales de la secuenciación al ensamblaje y se encuentran las posiciones en el contig que soportan una base diferente a la ensamblada.

| Scaffold   | Length   | GC   | Depth | AltAllels |
|------------|----------|------|-------|-----------|
| Contig_1_187.699 | 269 | 0.643123 | 187.699 | 0 |
| Contig_409_341.426 | 61252 | 0.672892 | 341.426 | 1 |

> [!NOTE]  
> Este ejemplo se sacó de la primera y última fila del archivo `LengthDepth.csv`

> Se observa una gran discrepancia entre la longitud de ambos experimentos, pero ambos poseen un GS similar.

# 🧬 Características de los Ensamblajes

Los genomas de las bacterias son **circulares** 🔵 y típicamente constan de entre **2 y 5 millones** de bases. En un experimento de cultivo y secuenciación genómica de una bacteria se desearía tener un solo **Contig** con el número total de bases del genoma, pero esto no se logra con las técnicas actuales de secuenciación, por varias razones, tales como:

1. En los experimentos es posible que la muestra que se espera sea de una sola bacteria, sea de más de una bacteria dominante o puedan existir algunas bacterias residuales que también estén presentes en el cultivo. 🦠
2. Al aislar y secuenciar, puede añadirse porciones de secuencias que no hacen parte del experimento. Ya sea por contaminación de los que generan la secuencias o por la máquina que secuenciamiento. 🧫
3. Los genomas tienen partes de la secuencia que se repite en diferentes partes del genoma. Los ensambladores separan estas partes de las zonas no repetitivas y son ensamblados en **Contigs** pequeños que tienen profundidad 2, 3 o más veces las zonas no repetitivas. 🔁
4. Las técnicas de extracción del ADN para secuenciación no enriquecen por igual todo el genoma, por lo que no se espera una profundidad uniforme a lo largo de toda la secuencia. 🧬

En un experimento bien hecho, controlado y limpio, se obtienen pocas secuencias de entre **10,000 y 1 millón** de bases, la mayoría centradas alrededor de la profundidad de la secuencia más larga y algunas secuencias de profundidad 2, 3, etc., de esta.

Cuando hay más de una bacteria dominante de diferentes especies, es poco común que estén a la misma profundidad, por lo que normalmente se verán **2 picos** a 2 profundidades diferentes. 🧫🔬

Cuando hay contaminación de bacterias poco dominantes, lo que se observa normalmente es una aglomeración de muchos **contigs pequeños** a profundidades menores al pico de la profundidad del Contig más grande.

# 📊 Clasificación Esperada

- **Puro** ✅: Existe poca contaminación y se puede considerar que solo hay una bacteria.
- **Mezcla de al menos dos** 🔄: Existe claramente más de 1 bacteria secuenciada y ensamblada, y se puede distinguir esto.
- **Impuro** ⚠️: Hay una sola bacteria principal secuenciada, pero se detectan restos significativos de otras secuencias que pueden distorsionar los resultados del experimento.

Se busca desarrollar un software que, a partir del archivo que describe un experimento, lo clasifique en una de estas categorías. Es deseable que arroje una medida de la **certeza** en la clasificación. Como parte del diagnóstico, el software puede entregar **métricas** y **gráficas** 📉 que expliquen la clasificación.

