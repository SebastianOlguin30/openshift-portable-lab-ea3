# Laboratorio Portable Red Hat OpenShift Local — Portal de Entrega Final (EA3)

**Autor:** Sebastián Ignacio Olguín Cordero (`18.666.406-K`)  
**Carrera:** Ingeniería en Informática — Instituto Profesional San Sebastián (IPSS)  
**Asignatura:** Taller de Integración Profesional (`IF406IINF` / Rúbrica `TIP-INF-401`)  
**Organización:** Grupo Datco Chile — Unidad de Negocio Focus  
**Docente Evaluador:** Juan Manuel Martínez Morales  

---

## Navegación Directa de Entregables (Acceso Rápido)

Este repositorio centraliza toda la documentación, diagramas arquitectónicos, modelo de datos, acceso al video de defensa y enlaces directos a los 4 repositorios de código del proyecto:

| Recurso / Carpeta | Contenido | Acceso Directo |
| :--- | :--- | :--- |
| **Diagramas de Arquitectura** | Diagrama C4 de Contexto, Arquitectura OpenShift Local (Contenedores) y Arquitectura SOLID de las 3 Demos | [Ir a `diagramas/`](./diagramas/README.md) |
| **Modelo Entidad-Relación** | Diagrama ER físico (`PostgreSQL / PVC 30 GiB`), diccionario de datos, SQL DDL y contratos DTO/Records | [Ver Modelo ER](./diagramas/modelo-entidad-relacion.md) |
| **Documentación Formal** | Informe Final Técnico (`EVA03`), Informe Ejecutivo (2 páginas) y Manual de Usuario ilustrado | [Ir a `documentacion/`](./documentacion/README.md) |
| **Video de Defensa (18–22 min)** | Enlace directo al video de presentación y demostración en vivo + índice por marca de tiempo | [Ir a `video/`](./video/README.md) |

---

## Repositorios de Código Fuente y Automatización (GitFlow + CI/CD)

| Componente | Stack Tecnológico | Cobertura / Calidad | Repositorio GitHub |
| :--- | :--- | :--- | :--- |
| **Demo 1 — Stateless** | Node.js 22 + Express (`v2.0.0`, 3 réplicas) | `97,04 %` líneas (`9/9` `node:test`) | [SebastianOlguin30/openshift-stateless-demo](https://github.com/SebastianOlguin30/openshift-stateless-demo) |
| **Demo 2 — Stateful** | Python 3.12 (Flask/Gunicorn) + PostgreSQL (`PVC 30 GiB`) | `74 %` global / `98 %` lógica (`8/8` `pytest`) | [SebastianOlguin30/openshift-stateful-demo](https://github.com/SebastianOlguin30/openshift-stateful-demo) |
| **Demo 3 — Cloud-Native** | Quarkus 3.40 LTS (Java 21) + UBI 9 Multi-Etapa | `95 %` global / `98 %` lógica (`14/14` JaCoCo) | [SebastianOlguin30/openshift-quarkus-demo](https://github.com/SebastianOlguin30/openshift-quarkus-demo) |
| **Automatización (Ops)** | Bash modular (`lib/common.sh`, `status-check.sh`, `reset-demos.sh`) | `0` errores / `0` warnings (`ShellCheck` CI) | [SebastianOlguin30/openshift-lab-ops](https://github.com/SebastianOlguin30/openshift-lab-ops) |

---

## Indicadores Clave Verificados (Resumen Ejecutivo)

* **Tiempo de disponibilidad del entorno:** `< 12 minutos` *(antes: 3 a 4 días hábiles en la nube del fabricante)*.
* **Operatividad sin conexión a internet (RNF-03):** `100 % Offline` *(Wildcard DNS `*.apps-crc.testing -> 127.0.0.1` + imágenes en registro interno OCI)*.
* **Reseteo completo entre reuniones (RNF-04):** `62 segundos` *(meta: `< 180 segundos` / 3 minutos)*.
* **Eficiencia Cloud-Native Quarkus (RF-05):** arranque en `1,147 segundos` (`< 2 s`) y consumo real de `7–8 MB RAM` (`< 80 MB`).
* **Resiliencia Stateful (RF-04 / RF-06):** auto-recuperación de PostgreSQL en `< 16 segundos` ante `oc delete pod` con `0 %` pérdida de datos.

---

## Estructura de este Repositorio

```text
openshift-portable-lab-ea3/
├── README.md                                                  # Portal maestro con enlaces directos
├── diagramas/
│   ├── README.md                                              # Índice visual de todos los diagramas
│   ├── 01-arquitectura-contexto-c4.png                        # Diagrama C4 - Nivel de Contexto
│   ├── 02-arquitectura-openshift-local-c4.png                 # Diagrama C4 - OpenShift Local e Infraestructura
│   ├── 03-arquitectura-demos-solid.png                        # Arquitectura modular SOLID de las 3 Demos
│   ├── 04-modelo-entidad-relacion.png                         # Diagrama ER (PostgreSQL) y Modelos de Dominio
│   └── modelo-entidad-relacion.md                             # Modelo ER en Mermaid, DDL SQL y Diccionario
├── documentacion/
│   ├── README.md                                              # Índice de entregables documentales
│   ├── EA_FINAL_OLGUIN_SEBASTIAN.docx                            # Informe Técnico Final EA3
│   ├── Informe_Ejecutivo_EA3.docx                             # Informe Ejecutivo (2 páginas, audiencia gerencial)
│   └── Manual_Usuario_Laboratorio_OpenShift_Local.docx        # Manual de Usuario y Guía Rápida Comercial
└── video/
    └── README.md                                              # Enlace directo al video (18-22 min) e índice
```
