# Despliegue

| Runner | Valor |
|---|---|
| Nombre | dyas-wsl |
| Etiquetas | self-hosted, linux, dyas |
| Máquina | Windows con WSL2 Ubuntu y Docker Engine |
| Usuario | Sin privilegios de administrador, en el grupo docker |

| Environment produccion | Valor |
|---|---|
| Ramas permitidas | main y tags v* |
| Secretos | POSTGRES_PASSWORD, GESTOR_CLAVE, CONSULTA_CLAVE |
| Variables | POSTGRES_DB, POSTGRES_USER, GESTOR_USUARIO, CONSULTA_USUARIO, APP_URL |

| Imagen en GHCR | Valor |
|---|---|
| Nombre | ghcr.io/nickjjlkm/dyas-devsecops |
| Etiquetas | 1.1.0 y sha del commit |
| Despliegue | Por digest, nunca con latest |

| Ejecución de CD | Origen | Resultado |
|---|---|---|
| https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41572313972 | Push a main, versión 1.1.0 | Verde: firma, despliegue, prueba de humo y SLO |
| https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41573005500 | Tag v1.1.0 | Verde |

| Prueba de humo | Verifica |
|---|---|
| Salud | /actuator/health responde UP |
| Versión | /actuator/info muestra la versión desplegada |
| Seguridad | Sin credenciales responde 401 |
| Flujo principal | Crear, consultar y cancelar una reserva |
