# 🧾 Primac Claims & Payments Service

Bienvenido al microservicio de **pagos y siniestros** de **Primac**, la segunda mejor aseguradora ficticia del Perú.
¿Por qué segunda? Bueno… digamos que hay otra compañía cuyo nombre empieza con **R** y termina en **…imac** 👀, de la que *casualmente* tomamos algo de inspiración.

---

## 🚀 ¿Qué hace este microservicio?

* Gestiona **reclamos** (siniestros de pólizas).
* Procesa **pagos** relacionados a dichos reclamos.
* Mantiene un **transaction audit**, un historial de todos los movimientos importantes (porque en los seguros todo deja huella 💾).

---

## 🧩 Relación con otros servicios de Primac

Este es el **tercer microservicio** dentro del ecosistema Primac:

* 📄 `primac-policies-service` → pólizas.
* 👥 `primac-clients-service` → clientes.
* 💰 `primac-claims-service` (este repo) → pagos + siniestros + auditoría.
* 📊 `primac-analytics-service` → analítica y reportes.

---

## 🛠️ Tecnologías

* ⚡ Rust + Axum (para la API).
* 🗃️ Apache Cassandra (como base de datos NoSQL).
* 🌀 Contenedores listos para el ecosistema de microservicios.

---

## 🤝 Disclaimer

Este proyecto es **ficticio**.
Cualquier parecido con cierta empresa **R\_\_\_\_c** es pura coincidencia… o quizá no tanto 🙃.
