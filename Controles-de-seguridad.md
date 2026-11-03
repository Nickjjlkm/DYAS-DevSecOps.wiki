# Controles de seguridad

| Ejercicio | Pull Request | Ejecución | Control que falló | Motivo |
|---|---|---|---|---|
| 1. Dependencia vulnerable | #1 | https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41572014723 | SCA e Imagen | commons-text 1.9 tiene la CVE-2022-42889, CRITICAL, corregida en 1.10.0 |
| 2. Llave en la configuración | #2 | https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41571670359 | Secretos | Gitleaks encontró la llave en el historial aunque se borró en el commit siguiente |
| 3. Regla de arquitectura rota | #3 | https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41572036508 | Build | El dominio dependía de Spring |
| 4. Hallazgo de SAST sin tratar | #4 | https://github.com/Nickjjlkm/DYAS-DevSecOps/actions/runs/41572026923 | SAST | Se quitó la excepción de H-01 (CSRF deshabilitado, severidad 8.8) y quedó 1 hallazgo sin tratar |

Los cuatro Pull Requests se cerraron sin fusionar.

| Hallazgo | Explicación |
|---|---|
| CVE-2022-42889 | Permite ejecutar código remoto por interpolación de variables. Se corrige subiendo commons-text a 1.10.0 |
| Llave en el historial | Borrar la línea no elimina el secreto del historial. Un secreto real se debe rotar |
| Llave en otra rama | Mientras existió la rama ej2-secretos también falló Secretos en main, porque Gitleaks revisa todas las ramas descargadas |
| H-01 CSRF | Es un riesgo aceptado y registrado en docs/seguridad.md: la API no usa sesiones ni cookies y solo acepta JSON |

| Función de GitHub | Estado |
|---|---|
| Dependabot alerts | Activo |
| Dependabot security updates | Activo |
