# Experimental Summary

## Evaluacion critica de OpenHands SDK

Generated UTC: 2026-11-30T06:49:42.070098+00:00

## 1. Experimental Environment

- OpenHands SDK: 1.64.1
- Python: 3.13.18
- Provider: Cloudflare Workers AI
- Model: Llama 4 Scout 17B-16E Instruct
- Temperature: 0.0
- Maximum iterations per run: 15
- Environment: Google Colab CPU

## 2. Global Experimental Metrics

| Metric | Result |
|---|---:|
| Experiments | 5 |
| Documented executions | 18 |
| Planned executions | 15 |
| Complementary executions | 2 |
| Operational incidents | 1 |
| Functionally evaluable executions | 17 |
| Planned artifact success | 66.67% |
| Planned functional success | 60.00% |
| Evaluable functional success | 58.82% |
| End-to-end success | 55.56% |
| Recovery success | 0.00% |
| Total registered tokens | 405,494 |
| Total execution time | 960.6238 seconds |
| Documented findings | 24 |

## 3. Results by Experiment

| Experiment | Artifact success | Functional success | Mean time (s) | Tokens |
|---|---:|---:|---:|---:|
| EXP-01 | 66.67% | 66.67% | 17.0415 | 32,968 |
| EXP-02 | 66.67% | 66.67% | 25.4973 | 41,262 |
| EXP-03 | 100.00% | 66.67% | 20.7352 | 46,049 |
| EXP-04 | 100.00% | 100.00% | 14.3210 | 40,321 |
| EXP-05 | 0.00% | 0.00% | 117.3538 | 175,470 |

## 4. Hypothesis Evaluation

| Hypothesis | Assessment | Evidence |
|---|---|---|
| H01 - Low complexity task execution | Partially supported | EXP-01: 2/3 functional successes |
| H02 - Explicit tool instructions | Preliminarily supported | EXP-04: 3/3 functional successes |
| H03 - Independent validation | Supported in observed cases | EXP-01, EXP-02, EXP-03 and EXP-05 |
| H04 - Validation and corrective feedback | Partially supported | Effective detection; no successful recovery |

## 5. Main Conclusions

OpenHands SDK demostro capacidad para ejecutar tareas autonomas de baja y media complejidad.

Sin embargo, la confiabilidad funcional observada en las pruebas planificadas fue inferior al umbral experimental del 90%.

Las instrucciones explicitas mejoraron los resultados funcionales en la muestra evaluada, pero no garantizaron el procedimiento estricto.

La validacion independiente detecto resultados incorrectos, aunque la retroalimentacion generica no consiguio reparar los defectos de EXP-05.

## 6. Adoption Recommendation

**Conditional adoption - Human-in-the-loop.**

- Comenzar con tareas de bajo riesgo.
- Utilizar ambientes aislados.
- Validar artefactos y eventos de herramientas.
- Aplicar orquestacion determinista.
- Establecer presupuestos de tokens.
- Limitar reintentos y aplicar circuit breakers.
- Escalar errores persistentes a revision humana.
- Proteger credenciales y datos empresariales.
- Reevaluar nuevas versiones mediante benchmarks.

## 7. Methodological Limitations

- Muestra reducida: tres ejecuciones planificadas por experimento.
- Un solo modelo y proveedor de inferencia.
- Reinicio del runtime durante la investigacion.
- Datos de entrada variables en algunos experimentos.
- Auditoria manual de eventos agénticos.
- Tokens aproximados y costo monetario no verificado.
- Causa raiz de las anomalias no confirmada.
- Comparaciones descriptivas, no inferencia estadistica.
- Integridad comprobada en checkpoints, no monitoreo continuo.
- Los resultados agregados incluyen escenarios heterogeneos de diferente complejidad.

## 8. Experimental Figures

- [FIG_01_Experimental_Reliability](../charts/FIG_01_Experimental_Reliability.png)
- [FIG_02_Global_Results_Distribution](../charts/FIG_02_Global_Results_Distribution.png)
- [FIG_03_Mean_Execution_Time](../charts/FIG_03_Mean_Execution_Time.png)
- [FIG_04_Token_Consumption](../charts/FIG_04_Token_Consumption.png)
- [FIG_05_Mitigation_Strategy_Comparison](../charts/FIG_05_Mitigation_Strategy_Comparison.png)
- [FIG_06_Error_Recovery_Performance](../charts/FIG_06_Error_Recovery_Performance.png)

## 9. Experimental Data Sources

- [Artifact inventory](../results/artifact_inventory.csv)
- [Execution dataset](../results/experimental_results.csv)
- [Experiment summary](../results/experiment_summary.csv)
- [Global metrics](../results/summary_metrics.json)
- [Experimental findings](EXPERIMENTAL_FINDINGS.md)
