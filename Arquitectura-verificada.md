# Arquitectura verificada

## Reglas de ArchUnit

| Regla | Qué verifica |
|---|---|
| dominioNoDependeDeCapasExternas | El dominio no conoce aplicacion, adaptadores ni configuracion |
| dominioNoDependeDeFrameworks | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson |
| aplicacionSoloDependeDelDominioYDeSusPuertos | Los casos de uso hablan con el exterior solo por puertos |
| adaptadoresAisladosEntreSi | Los adaptadores web y de persistencia no se conocen entre sí |

| Ejecución | Cambio | Resultado |
|---|---|---|
| https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41572031155 | Reserva.java usa StringUtils de Spring | Rojo: falla dominioNoDependeDeFrameworks |
| https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41572309356 | Se quita StringUtils, el dominio vuelve a ser Java puro | Verde |

## SLO con k6

| Umbral en perf/slo.js | Valor |
|---|---|
| Percentil 95 del tiempo de respuesta | Menor a 500 ms |
| Peticiones fallidas | Menos del 1 % |
| Carga | 20 iteraciones por segundo durante 30 segundos |

| Ejecución | Versión | p95 | Resultado |
|---|---|---|---|
| https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41572313972 | 1.1.0 | Menor a 500 ms | Verde |
| https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41573633447 | Ejercicio 5, con una demora de 600 ms | 603.9 ms | Rojo y reversión automática |

El reporte de cada prueba queda en el artefacto reporte-slo.
