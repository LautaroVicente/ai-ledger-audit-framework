[English](README.md) | [Español](README.es.md)

# Framework IA de Auditoría de Cuentas Corrientes (`ai-ledger-audit-framework`)

Especificación estructurada y prompt operativo para auditar cuentas corrientes de **clientes, proveedores e internas**, reconstruyendo saldos desde movimientos crudos y conciliando diferencias bilaterales sin confiar ciegamente en el saldo del ERP.

---

## 1. Contexto y Problema
Los resúmenes de cuenta corriente en ERP suelen ocultar anticipos sin imputar, recibos faltantes, órdenes de pago sin contrapartida, extractos truncados o compensaciones de cheques rechazados entre sucursales. Auditar manualmente cada cuenta contra el extracto del proveedor llevaba alrededor de **2 horas por cuenta**.

---

## 2. Solución e Implementación
Se diseñó una especificación estricta anti-alucinación (`framework/AUDIT_FRAMEWORK_ES.md`, `framework/AUDIT_PROMPT_ES.txt`, `framework/AUDIT_FRAMEWORK_EN.md`) basada en reglas contables determinísticas:

- **Reconstrucción Obligatoria:** $\text{Saldo Inicial} + \text{Débitos} - \text{Créditos} = \text{Saldo Final}$.
- **Semántica por Tipo de Cuenta:** Reglas diferenciadas para Clientes (remitos facturados, retenciones, NC), Proveedores (OP, recibos, anticipos) y Cuentas Internas.
- **Waterfall de Brechas Bilaterales:** Explica el 100% de la diferencia entre ERP propio y extracto externo sin inventar asientos ni forzar cierres, emitiendo un dictamen estandarizado de 8 secciones.

---

## 3. Impacto y Resultados
- **Tiempo ahorrado:** Ahorro de **~2 horas por cuenta auditada**.
- **Uso real comprobado:** Aplicado sobre **7 cuentas de proveedores en 23 ejecuciones acumuladas**, detectando recibos no cargados, órdenes de pago sin envío de comprobante, pagos/anticipos pendientes de imputación y compensaciones pendientes por cheques rechazados entre cuentas vinculadas.

---

## 4. Cómo Usar

1. Cargar `framework/AUDIT_PROMPT_ES.txt` o `framework/AUDIT_FRAMEWORK_EN.md` como instrucciones de agente.
2. Proveer el extracto del ERP y el de la contraparte (ver ejemplo sintético en `sample_data/sample_vendor_ledger.md`).
3. Revisar el dictamen de 8 secciones y el waterfall de brechas antes de imputar ajustes.
