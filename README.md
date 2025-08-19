
# 📞 Identificación de Operadores Ineficaces - CallMeMaybe

## Descripción del Proyecto

Este proyecto tiene como objetivo identificar operadores ineficaces del servicio de telefonía virtual CallMeMaybe, evaluando su desempeño en términos de llamadas atendidas, pérdidas, tiempos de espera y productividad.
La motivación principal es mejorar la calidad del servicio al cliente mediante la detección temprana de operadores con bajo rendimiento y proponer medidas correctivas basadas en evidencia.

## Datos Utilizados

Se trabajó con dos fuentes principales:
- telecom_dataset_us.csv → Registros de llamadas (entrantes/salientes, duración, estado, operador, tiempo de espera, etc.).
- telecom_clients_us.csv → Información de clientes (user_id, plan tarifario, fecha de registro).

## Metodología
- Limpieza de datos
  - Eliminación de registros sin operador asignado (~15%).
  - Eliminación de duplicados (~8.5%).
  - Dataset final: 41,546 registros de llamadas y 732 clientes.

- Análisis exploratorio de datos (EDA)
  - Comparación entre llamadas atendidas vs. perdidas.
  - Correlaciones entre duración y tiempo de espera.
  - Identificación de operadores con desempeño extremo (ej. 100% llamadas perdidas).
  - Modelado y segmentación

- Clustering con K-Means en base a:
  - % de llamadas perdidas
  - Tiempo promedio de espera
  - Llamadas salientes promedio

- Validación de diferencias con pruebas estadísticas no paramétricas (Mann-Whitney U).

## 📈 Resultados Clave

- 31% de los operadores fueron clasificados como ineficaces, con altos tiempos de espera y pérdidas de llamadas.
- Las pruebas estadísticas confirmaron diferencias significativas entre grupos de alto rendimiento e ineficaces (p < 0.05).

## Conclusiones y Recomendaciones
- Operadores de alto rendimiento (52%) → buenas prácticas a documentar y replicar.
- Operadores promedio (17%) → requieren optimizar carga laboral y protocolos.
- Operadores ineficaces (31%) → necesitan capacitación, monitoreo y posible redistribución de funciones.

## Tecnologías y Herramientas
- Python (pandas, scikit-learn, scipy, matplotlib, seaborn)
- Métodos estadísticos: Shapiro-Wilk, Levene, Mann-Whitney U
- Machine Learning: K-Means Clustering

## 🔎 Fuentes y Referencias
- telecom_dataset_us.csv — Dataset de llamadas.
- telecom_clients_us.csv — Dataset de clientes.
- Python Documentation
- Scikit-learn Documentation
- Pandas Documentation
