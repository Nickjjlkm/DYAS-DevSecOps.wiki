# Reversión

| Tipo | Ejecución | Qué pasó | Resultado |
|---|---|---|---|
| Automática | https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41573633447 | La versión del ejercicio 5 pasó las pruebas y la prueba de humo, pero incumplió el SLO con p95 de 603.9 ms. El paso Reversión automática volvió a desplegar la versión anterior y su prueba de humo pasó | Pipeline en rojo, producción en la versión anterior |
| Revert del commit | https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41574253228 | Se revirtió el commit del ejercicio 5 en main | Verde |
| Manual | https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41574866976 | Run workflow con el tag 1.1.0: verificó la firma, desplegó esa versión y ejecutó la prueba de humo | Verde |
