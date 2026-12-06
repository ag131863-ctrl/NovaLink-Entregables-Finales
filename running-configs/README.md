# Configuraciones en ejecución (running-configs)

Esta carpeta reúne **respaldos reales de `show running-config`**, separados por dispositivo y fecha, y **sanitizados** para no publicar credenciales.

## Respaldo disponible

- [R1-CORE_running-config_2026-12-05_SANITIZADO.txt](R1-CORE_running-config_2026-12-05_SANITIZADO.txt) — configuración de R1-CORE capturada el **5 de diciembre de 2026**. Incluye la salida de configuración desde `version 15.4` hasta `end`, con usuarios, secretos y claves precompartidas eliminados. **No sirve para restaurar credenciales directamente.**

**Origen:** respaldo SSH del equipo `R1-CORE_2026-12-05_19-29-40_COMPARTIR_SIN_SECRETOS.txt`, que también contenía consultas de interfaces, rutas y vecinos OSPF. La configuración se extrajo de esa evidencia, sin inventar comandos.

## Pendientes

- Respaldos completos sanitizados de los demás routers y switches.
- Nueva captura de R1-CORE después de los cambios del **6 de diciembre de 2026**.

Los archivos parciales y los fragmentos se mantienen en `../configs/`; **no deben presentarse como running-configs completos**.
