# 2 Bacterias: 🦠🦠

$$
P = \sum_{j=2}^{7} \sqrt{L_1 \cdot L_j} \cdot \left| D(L_1, L_j) \right|
$$

📌 Objetivo: Penalizar casos donde los contigs tienen picos de longitudes a profundidades muy diferentes.

**Calcula la raíz cuadrada del producto de las longitudes $L_1 * L_j$:** penalización más grande si ambos contigs son largos que si uno es largo y el otro no, la raíz cuadrada permite suavizar la métrica y que no saque valores tan grandes.

**Multiplica por la diferencia absoluta en profundidad de secuenciación:** más penalización si la profundidad de la longitud j $L_j$ está muy alejada en profundidad de $L_1$ (el contig más largo).

**Suma esta penalización para las primeras longitudes mayores:** una métrica acumulativa para los 6 configs más largos.

**Multiplica por 100 para ajustar la escala**.

Cuanto mayor sea P, más probable es que el experimento sea una mezcla de bacterias, en lugar de una población pura.

---

# Contaminación ⚠️

$$
C = \frac{\sum \text{Length} \times \left( \frac{\text{A}_\text{alt}}{N} + 0.1 \right)}{\text{N50}}
$$

📌 Objetivo: Penalizar los ensamblajes que presentan:

**Mucha cantidad de ADN ensamblado** ($\sum \text{Length}$).

**Alta variabilidad genética** (muchos alelos alternativos por contig). Se suma 0.1 en la fórmula ya que algunos experimentos no presentan alelos alternativos y deseamos evitar que la métrica sea 0.

**Baja calidad del ensamblaje** (N50 bajo).

Valor bajo : Muestra pura, ensamblaje limpio.

Valor alto : Muestra con posible contaminación o mezcla de especies.