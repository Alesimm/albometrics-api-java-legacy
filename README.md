# AlboMetrics — API Java (Legacy)

> **Nota:** Este repositorio corresponde a una arquitectura experimental previa en microservicios **Java / Spring Boot** para **AlboMetrics** (plataforma de gestión y analítica deportiva para Colo-Colo). La implementación activa del backend vive en [`albometrics-api`](https://github.com/Alesimm/albometrics-api).

## Arquitectura de Microservicios (Referencia Legacy)

El proyecto está organizado en microservicios independientes con Spring Boot, MariaDB, Flyway y comunicación directa entre servicios mediante `WebClient`, aplicando el patrón Controller–Service–Repository (CSR), DTOs y manejo centralizado de errores (`GlobalExceptionHandler`):

- **`auth-service`**: Validación de credenciales contra `usuarios-service` y emisión de tokens de acceso.
- **`usuarios-service`**: Gestión de perfiles, roles (`ADMIN`, `DT`, `MEDICO`) y estados (`ACTIVO`, `INACTIVO`).
- **`jugadores-service`**: CRUD del plantel con validaciones de edad y unicidad de dorsal, migraciones con Flyway y búsquedas por ID/posición.
- **`formaciones-service`**: Registro y consulta de alineaciones tácticas con carga inicial mediante Flyway.
- **`estadisticas-service`**: Métricas de partido por jugador (goles, asistencias, minutos, recuperaciones) con validaciones de coherencia.
- **`rendimiento-service`**: Cálculo de calificaciones cruzando posición y estadísticas mediante `WebClient`.
- **`lesiones-service`**: Módulo clínico del plantel con reglas de negocio para bajas activas y altas médicas.
- **`partidos-service`**: Calendario deportivo con validación de duplicados y migraciones Flyway.
- **`reportes-service`**: Orquestador con tolerancia a fallos que consolida plantel, lesiones y rendimiento promedio.
- **`recomendaciones-service`**: Motor analítico de sugerencias tácticas con prioridades (`ALTA`, `MEDIA`, `BAJA`) y tolerancia a fallos.
