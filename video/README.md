# Video de Presentación y Demostración en Vivo (18 a 22 minutos)

[← Volver al Portal Principal](../README.md)

> **Nota técnica sobre alojamiento del video:** GitHub impone un límite estricto de `100 MB` por archivo dentro del árbol Git. Dado que la grabación en resolución `1080p` (30 FPS) de 20 minutos supera dicho umbral para preservar la legibilidad de terminales y consolas, el acceso directo al video en alta definición se publica mediante el enlace oficial a continuación.

---

## Enlace Directo al Video

* **Ver Video de Defensa EA3 (Full HD 1080p):** `[PEGAR AQUÍ ENLACE DE YOUTUBE OCULTO / GOOGLE DRIVE / GITHUB RELEASE]`
* **Duración:** `[ej. 20:15 minutos]`
* **Fecha de grabación:** `24 de diciembre de 2026`
* **Formato:** `MP4 (H.264 / AAC — 1920x1080 @ 30 FPS)`

---

## Índice de Contenidos del Video (Marcas de Tiempo)

| Marca de Tiempo | Bloque Presentado | Evidencia Demostrada en Vivo |
| :--- | :--- | :--- |
| `00:00 – 02:30` | Contexto de negocio y Arquitectura C4 | Problema en Grupo Datco Chile, KPIs y Diagrama C4 de Contenedores |
| `02:30 – 04:30` | Prueba 100 % Offline y Diagnóstico | `ping 8.8.8.8` fallido sin red + `./status-check.sh` 100 % en verde |
| `04:30 – 08:30` | Demo 1: Stateless Node.js 22 + SOLID | Topología 3 réplicas, balanceo HAProxy (`curl`), Evaluador Cloud-Native y cobertura `97,04 %` |
| `08:30 – 13:00` | Demo 2: Stateful Python + PostgreSQL | Escritura en vivo, `oc delete pod` sobre PostgreSQL, *Self-Healing* `< 16 s` y cobertura `98 %` lógica |
| `13:00 – 17:00` | Demo 3: Quarkus Java 21 + UBI 9 + JaCoCo | `8 MB RAM`, arranque `1,147 s`, `/deployments` endurecido, Estimador Focus y reporte JaCoCo (`95 %`) |
| `17:00 – 19:30` | Reseteo `< 3 min` + GitFlow y GitHub Actions | `./reset-demos.sh --all` (`~62 s`) + recorrido por los 4 repositorios y pipelines CI en verde |
| `19:30 – 21:00` | Validación UAT, Impacto y Cierre | Resultados de sesión UAT comercial, comparativa Antes vs. Después y proyección futura |
