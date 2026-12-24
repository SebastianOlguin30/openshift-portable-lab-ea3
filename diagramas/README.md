# Diagramas de Arquitectura y Modelo de Datos

[← Volver al Portal Principal](../README.md)

Esta carpeta reúne las vistas arquitectónicas completas del **Laboratorio Portable Red Hat OpenShift Local (CRC v5.0.0)**, la arquitectura interna modular bajo principios **SOLID** de los tres prototipos y el **Modelo Entidad-Relación**.

---

## 1. Arquitectura de Contexto (Modelo C4 — Nivel 1)

Delimita los actores del negocio (Cliente Corporativo, Equipo de Preventa y Fuerza Comercial) y la frontera autónoma 100 % *offline* del hardware anfitrión (`Lenovo ThinkPad X13`).

![Diagrama C4 Nivel de Contexto](./01-arquitectura-contexto-c4.png)

---

## 2. Arquitectura de OpenShift Local e Infraestructura (Modelo C4 — Nivel 2)

Detalla la distribución estricta de recursos (`10,5 GB RAM` para la VM CRC v5.0.0 y reserva segura para `RHEL 9.6`), el hipervisor `KVM/libvirt`, el servicio Wildcard DNS local (`*.apps-crc.testing -> 127.0.0.1`), el plano de control Single-Node OpenShift, la suite `openshift-lab-ops` y los tres espacios de nombres aislados.

![Arquitectura OpenShift Local](./02-arquitectura-openshift-local-c4.png)

---

## 3. Arquitectura Interna de las 3 Demos (Principios SOLID y Puertos/Adaptadores)

Muestra la separación por capas aplicada de manera consistente en **Demo 1 (Node.js 22)**, **Demo 2 (Python 3.12 + PostgreSQL)** y **Demo 3 (Quarkus 3.40 + Java 21)**, junto con la capa transversal de automatización y CI/CD.

![Arquitectura Interna SOLID de las 3 Demos](./03-arquitectura-demos-solid.png)

---

## 4. Modelo Entidad-Relación (PostgreSQL) y Modelos de Dominio

* **Ver especificación completa (Mermaid + DDL SQL + Diccionario de Datos):** [`modelo-entidad-relacion.md`](./modelo-entidad-relacion.md)

![Modelo Entidad-Relación y Contratos de Dominio](./04-modelo-entidad-relacion.png)
