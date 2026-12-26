# 📊 Rúbrica de Evaluación — Semana 06: Estimación de Costos

> **Versión**: Cadena de Formación · Tecnólogo ADSO · Semana 6 de 9  
> **Puntaje total**: 100% distribuido en tres tipos de evidencia

---

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## 🧠 Conocimiento (30%)

*Evalúa la comprensión conceptual de los fundamentos de estimación de costos en proyectos de software.*

| Criterio | Excelente (100%) | Satisfactorio (75%) | En proceso (50%) | Insuficiente (0%) |
|----------|-----------------|--------------------|-----------------|--------------------|
| **Categorías de costo** | Identifica y explica correctamente las 4 categorías principales (RH, infraestructura, licencias, contingencia) con ejemplos aplicados al sector TI | Identifica 3 de 4 categorías con explicación parcial | Identifica 2 categorías pero confunde costo directo/indirecto | No identifica las categorías o las confunde con los módulos del sistema |
| **Diferencia costo vs. cotización** | Explica con claridad que el presupuesto es el costo real interno y la cotización incluye el margen para el cliente | Distingue los conceptos pero no explica el margen de ganancia | Confunde presupuesto con cotización o no sabe cuál se presenta al cliente | No diferencia los conceptos |
| **Tarifas del mercado TI Colombia** | Menciona rangos actualizados para al menos 3 perfiles (junior, semi-senior, senior) en COP y justifica la variación por experiencia | Menciona rangos para 2 perfiles con valores en rango correcto | Menciona un perfil o usa valores muy alejados del mercado real | No conoce las tarifas del mercado TI colombiano |
| **Contingencia y margen** | Explica qué es la contingencia, por qué se incluye (10–15%) y diferencia margen de ganancia de contingencia | Explica uno de los dos conceptos correctamente | Confunde contingencia con margen de ganancia | No menciona contingencia ni margen |

---

## 💪 Desempeño (40%)

*Evalúa la capacidad de construir el presupuesto de FerreMax con los datos del caso de estudio.*

| Criterio | Excelente (100%) | Satisfactorio (75%) | En proceso (50%) | Insuficiente (0%) |
|----------|-----------------|--------------------|-----------------|--------------------|
| **Cálculo de recurso humano** | Calcula correctamente el costo de Dev A y Dev B usando tarifa × horas × días con los datos de S04–S05 de FerreMax; el resultado es coherente (±5%) | Cálculo correcto con error menor de redondeo (±10%) | Usa días-persona correctamente pero aplica tarifa incorrecta o aplica una tarifa única a ambos roles | No calcula RH o usa valores arbitrarios sin justificación |
| **Categorías completas** | Incluye RH, infraestructura, licencias y contingencia con valores justificados para el caso FerreMax | Incluye 3 de 4 categorías con valores razonables | Incluye solo RH, omite infraestructura y contingencia | Solo incluye una categoría o no diferencia las categorías |
| **Aplicación de contingencia** | Aplica correctamente el 10–15% sobre el subtotal de costos directos y justifica el porcentaje elegido | Aplica contingencia pero sobre una base incorrecta (ej: solo sobre RH) | Incluye contingencia pero el porcentaje no es razonable (<5% o >30%) | No incluye contingencia |
| **Presentación del presupuesto** | La tabla está ordenada: subtotales por categoría, total sin margen, margen (%) y total final; los números son coherentes entre sí | La tabla tiene subtotales y total final pero le falta el margen | La tabla tiene los números pero sin subtotales ni estructura clara | Los números no tienen estructura de tabla o están incongruentes |

---

## 📦 Producto (30%)

*Evalúa el documento de presupuesto aplicado al proyecto real del aprendiz.*

| Criterio | Excelente (100%) | Satisfactorio (75%) | En proceso (50%) | Insuficiente (0%) |
|----------|-----------------|--------------------|-----------------|--------------------|
| **Coherencia con S04 y S05** | Los días-persona del presupuesto coinciden exactamente con los estimados en S04; la duración en semanas coincide con S05 | Los días coinciden pero hay pequeñas diferencias de redondeo (±5 días) | Los días-persona son diferentes a S04 sin justificación | El presupuesto no guarda ninguna relación con los entregables anteriores |
| **Tarifas justificadas** | Las tarifas usadas están dentro del rango del mercado TI colombiano actual y se justifica la elección (ej: "junior porque es proyecto de formación") | Las tarifas están en rango razonable pero no se justifica su elección | Las tarifas son muy bajas (<$15,000/h) o muy altas (>$200,000/h) sin justificación | No hay tarifas o son valores ficticios sin ninguna base |
| **Infraestructura y servicios** | Incluye al menos 2 ítems de infraestructura (servidor/hosting, dominio, SSL o similar) con costos reales en COP | Incluye 1 ítem de infraestructura con costo razonable | Menciona infraestructura pero sin costos o con costos simbólicos ($0) | No incluye infraestructura o servicios en el presupuesto |
| **Supuestos del presupuesto** | Lista al menos 3 supuestos específicos del presupuesto (ej: tarifa fija, sin cambio de alcance, precio de servidor en USD estable) | Lista 2 supuestos relevantes | Lista 1 supuesto o los supuestos son muy genéricos | No lista supuestos del presupuesto |

---

## 📋 Criterio de Aprobación

- Mínimo **70%** en cada tipo de evidencia (Conocimiento, Desempeño, Producto)
- El entregable debe estar en `3-proyecto/starter/entregable-s06-presupuesto.md`
- Los valores del presupuesto deben ser coherentes con los entregables S04 y S05
- Los costos deben estar expresados en **pesos colombianos (COP)**

---

*Cadena de Formación · Tecnólogo ADSO · Semana 6 de 9*
