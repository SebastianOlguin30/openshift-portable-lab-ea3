# Modelo Entidad-Relación y Contratos de Dominio

[← Volver a Diagramas](./README.md) | [← Volver al Portal Principal](../README.md)

---

## 1. Vista Gráfica Consolidada

![Modelo Entidad-Relación](./04-modelo-entidad-relacion.png)

---

## 2. Diagrama Entidad-Relación en Mermaid (Demo 2 — PostgreSQL)

La persistencia relacional del laboratorio se implementa en el espacio de nombres `demo-stateful` sobre **PostgreSQL** (base de datos `openshift_demo`, puerto `5432`, servicio `postgresql-stateful`), respaldada por un `PersistentVolumeClaim` (`postgresql-pvc`, `30 GiB`, `ReadWriteOnce`) con estrategia de despliegue `Recreate` para garantizar *Self-Healing* sin bloqueos *Multi-Attach*.

```mermaid
erDiagram
    REGISTROS_PERSISTENCIA {
        serial id PK "Identificador autoincremental"
        varchar cliente_escenario "Nombre del cliente o escenario comercial (NOT NULL)"
        text nota_tecnica "Observación técnica de la demostración (NOT NULL)"
        varchar pod_origen "Hostname del Pod web-stateful que procesó la escritura"
        timestamp fecha_creacion "Marca temporal UTC de creación"
    }

    OPENSHIFT_PVC_STORAGE {
        varchar pvc_name PK "postgresql-pvc (Estado: Bound)"
        varchar capacity "30 GiB"
        varchar access_mode "ReadWriteOnce (RWO)"
        varchar storage_class "crc-csi-hostpath-provisioner"
        varchar mount_path "/var/lib/pgsql/data"
        varchar deploy_strategy "Recreate"
    }

    REGISTROS_PERSISTENCIA ||--|| OPENSHIFT_PVC_STORAGE : "persiste en volumen desacoplado"
```

---

## 3. Definición DDL (PostgreSQL)

```sql
CREATE TABLE IF NOT EXISTS registros_persistencia (
    id SERIAL PRIMARY KEY,
    cliente_escenario VARCHAR(120) NOT NULL,
    nota_tecnica TEXT NOT NULL,
    pod_origen VARCHAR(128) NOT NULL,
    fecha_creacion TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

---

## 4. Diccionario de Datos (`registros_persistencia`)

| Columna | Tipo SQL | Restricciones | Descripción Funcional |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY`, `NOT NULL` | Identificador único autoincremental de cada registro de prueba. |
| `cliente_escenario` | `VARCHAR(120)` | `NOT NULL` | Nombre del cliente corporativo o escenario comercial evaluado en la reunión. |
| `nota_tecnica` | `TEXT` | `NOT NULL` | Detalle técnico o requerimiento levantado durante la demostración en vivo. |
| `pod_origen` | `VARCHAR(128)` | `NOT NULL` | Hostname real del Pod `web-stateful` que atendió la transacción `POST`. |
| `fecha_creacion` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Marca temporal UTC verificable antes y después de destruir el Pod PostgreSQL (`oc delete pod`). |

---

## 5. Contratos de Dominio en Memoria (Escenarios Stateless: Demo 1 y Demo 3)

Por diseño arquitectónico, **Demo 1** (`demo-stateless`) y **Demo 3** (`demo-quarkus`) son intencionalmente **Stateless** (sin base de datos relacional) para demostrar escalabilidad horizontal multi-réplica (3 Pods) y mínima huella de memoria (`7–8 MB RAM`). Sus entidades se modelan como contratos inmutables en memoria:

### Demo 1 — Node.js (`src/domain/assessmentModels.js`)
* **`AssessmentInput`:** `{ usesContainers: boolean, automatedDeploy: boolean, hasMonitoring: boolean, airGappedRequired: boolean, provisioningDays: number }`
* **`AssessmentResult`:** `{ score: number (0..100), maturityLevel: string, breakdown: Array<RuleScore>, recommendations: Array<string>, evaluatedAt: ISO-8601 }`

### Demo 3 — Quarkus Java 21 (`cl.datco.focus.domain`)
* **`SizingRequest` (Record):** `(String clientName, int microservicesCount, boolean requiresHighAvailability, boolean legacyJavaMigration)`
* **`SizingEstimate` (Record):** `(String recommendedTier, int estimatedWorkerNodes, int estimatedRamSavingsPercent, List<String> recommendations)`
* **`RuntimeMetrics` (Record):** `(String podHostname, String runtimeName, long usedMemoryMb, long maxMemoryMb, long uptimeMs, String version, boolean withinMemoryBudget)`
* **`RedHatSolution` (Record):** `(String id, String name, String category, String valueProposition, String targetUseCase)`
