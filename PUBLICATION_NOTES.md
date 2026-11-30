# Publicación y reproducibilidad

El paquete original de Colab se conserva sin cambios (40 archivos). Su SHA-256 es `bc5110abf74b648b0022e69a6d59a750c409e8d1f60cec4146393092cd864085`. `MANIFEST_SHA256.json` verifica exclusivamente los 39 archivos originales distintos del manifiesto, no los archivos adicionales de esta preparación.

El [notebook](notebooks/M5_Reto_OpenHands_Evaluation.ipynb) conserva el código, sin outputs ni metadatos de celdas. Requiere credenciales privadas de Colab (`CF_ACCOUNT_ID`, `CF_API_TOKEN`, `CF_GATEWAY_ID`). No ejecutar todas las celdas sin revisar cuota y costos; la fase de consolidación incluye transcripción manual de resultados históricos, no extracción automática de nuevas ejecuciones. La celda inicial instala dependencias sin fijar versiones; para comparar resultados, usar las versiones de `requirements.txt` y verificar compatibilidad. Los conflictos de dependencias de Colab y el reinicio se documentaron como limitaciones. Las nuevas ejecuciones pueden diferir.

Los registros de exportación seleccionados en `evidence/` no reemplazan los logs completos privados. Se excluyen capturas originales, logs detallados y el entregable académico Word de esta publicación. Git no conserva directorios vacíos, incluido el workspace adicional de EXP-03 documentado en el manifiesto.

La revisión automatizada no constituye garantía absoluta de ausencia de secretos. No se ha asignado una licencia de redistribución nueva al proyecto.
