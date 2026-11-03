# El pipeline

| Workflow | Cuándo corre |
|---|---|
| ci.yml | En cada push a una rama distinta de main y en cada Pull Request hacia main |
| cd.yml | En cada push a main, en cada tag vX.Y.Z y a mano para revertir |
| dora.yml | Cada lunes o a mano |

## ci.yml

| Job | Qué hace | Umbral que detiene el pipeline |
|---|---|---|
| Build, pruebas, cobertura y arquitectura | Compila, ejecuta las reglas de ArchUnit, las pruebas unitarias y las de integración con PostgreSQL real | No compila, falla una regla o una prueba, o la cobertura del dominio es menor a 80 % |
| SAST (CodeQL) | Analiza el código propio sin ejecutarlo | Un hallazgo con severidad 7.0 o mayor sin tratar |
| SCA (Trivy) | Revisa las librerías del pom.xml contra las CVE conocidas | Una vulnerabilidad HIGH o CRITICAL con corrección disponible |
| Secretos (Gitleaks) | Busca llaves y contraseñas en todo el historial de Git | Un secreto en cualquier commit |
| Imagen Docker y escaneo (Trivy) | Construye la imagen y escanea el sistema operativo y las librerías que contiene | Una vulnerabilidad CRITICAL con corrección disponible |

## cd.yml

| Job | Dónde corre | Qué hace |
|---|---|---|
| CI | GitHub | Repite los cinco jobs de ci.yml |
| Publicar la imagen en GHCR | GitHub | Publica la imagen con las etiquetas de versión y sha del commit, genera el SBOM y firma la imagen con cosign |
| Desplegar y verificar | Runner propio | Verifica la firma, despliega con Docker Compose, ejecuta la prueba de humo y la prueba de carga del SLO; si algo falla, revierte a la versión anterior |
| Reversión manual | Runner propio | Verifica la firma de la imagen indicada, la despliega y ejecuta la prueba de humo |

## Protección de main

| Regla del ruleset proteger-main | Valor |
|---|---|
| Pull Request obligatorio | Sí, con 1 aprobación |
| Checks obligatorios | Los 5 jobs de ci.yml |
| Force push | Bloqueado |
