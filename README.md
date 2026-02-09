# Análisis de Evasión de Clientes (Churn) - Telecom X

## Introducción
Este proyecto tiene como objetivo analizar el **churn (evasión de clientes)** en Telecom X.  
La evasión de clientes es un desafío crítico para las empresas de telecomunicaciones, ya que implica pérdida de ingresos y mayores costos de adquisición de nuevos clientes.  
El análisis busca identificar patrones y factores que influyen en la decisión de los clientes de cancelar el servicio, con el fin de proponer estrategias de retención.

## Dataset
- Fuente: TelecomX_Data.json
- Contiene información demográfica, tipo de contrato, método de pago, cargos mensuales, cargos totales y estado de evasión (`Churn`).

## Limpieza y Tratamiento de Datos
1. **Importación de datos** desde la API en formato JSON.  
2. **Revisión de calidad**: detección de valores nulos, duplicados e inconsistencias.  
3. **Transformaciones aplicadas**:
   - Conversión de variables categóricas (`Yes/No` → `1/0`).  
   - Normalización de texto en variables categóricas.  
   - Renombrado de columnas para mayor claridad.  
   - Creación de la columna **`Cuentas_Diarias`** a partir de la facturación mensual.  

## Análisis Exploratorio de Datos
- **Distribución de Churn**: proporción de clientes que permanecieron vs. los que se dieron de baja.  
- **Variables categóricas**:
  - Mayor evasión en contratos mensuales.  
  - Diferencias según método de pago (ej. efectivo vs. automático).  
- **Variables numéricas**:
  - Clientes con menor tiempo de contrato (`tenure`) muestran mayor evasión.  
  - Cargos mensuales altos se asocian con mayor churn.  
  - Total gastado bajo indica clientes nuevos con mayor riesgo de cancelación.  

*(El notebook incluye gráficos de barras, pie charts y boxplots para visualizar estos hallazgos.)*

## Conclusiones e Insights
- La evasión está más asociada a **contratos cortos** y **cargos mensuales elevados**.  
- Los clientes con mayor antigüedad tienden a ser más fieles.  
- El método de pago puede ser un indicador de riesgo.  
- La variable **`Cuentas_Diarias`** aporta una visión granular del gasto diario.  

## Recomendaciones Estratégicas
1. Incentivar contratos de largo plazo con beneficios adicionales.  
2. Implementar programas de fidelización para clientes nuevos.  
3. Revisar la estructura de precios y ofrecer planes más flexibles.  
4. Promover métodos de pago automáticos para reducir la evasión.  
5. Desarrollar modelos predictivos de churn para identificar clientes en riesgo.  

## Tecnologías Utilizadas
- **Python**  
- **Pandas** para manipulación y limpieza de datos  
- **Matplotlib / Seaborn** para visualización  
- **Jupyter Notebook** para documentación y análisis interactivo  

## Cómo usar este proyecto
1. Clonar el repositorio:  
   ```bash
   git clone https://github.com/cosayco/alura_telecomx.git