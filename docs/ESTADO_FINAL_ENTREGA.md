# Estado de entrega y alcance técnico — NovaLink

**Actualizado:** 06-12-2026  
**Repositorio:** [NovaLink-Entregables-Finales](https://github.com/ag131863-ctrl/NovaLink-Entregables-Finales)  
**Rama verificada:** `main`

## Entregables publicados y verificados en el repositorio
- Informe ejecutivo APA 7.
- Documentación empresarial, cotización y documentación Scrum.
- Expediente Word con 28 capturas incrustadas.
- **28 capturas individuales** organizadas en siete carpetas dentro de [`capturas/`](https://github.com/ag131863-ctrl/NovaLink-Entregables-Finales/tree/main/capturas). **Pendiente cerrado.**
- `capturas/GUIA_EVIDENCIAS_28.md` e `capturas/INDICE_CARGA.txt`.
- Diagrama y captura de topología.
- Exportaciones sanitizadas del laboratorio PNETLab.
- Script de automatización SSH y su informe técnico en `automatizacion/`.
- **Respaldo histórico SSH completo y sanitizado de R1-CORE:** [`configs/R1-CORE_respaldo_SSH_completo_2026-12-05_SANITIZADO.txt`](https://github.com/ag131863-ctrl/NovaLink-Entregables-Finales/blob/main/configs/R1-CORE_respaldo_SSH_completo_2026-12-05_SANITIZADO.txt). Incluye `show ip interface brief`, `show ip route`, `show ip ospf neighbor` y `show running-config`; no contiene las claves VPN ni el hash de contraseña presentes en el original. **Pendiente cerrado.**
- Configuración sanitizada de R1-CORE, fragmentos de otros dispositivos y evidencia textual de NAT/PAT.

## Elementos pendientes o sin validación final
- Obtener configuraciones completas y actuales de R2, ISP-R1, routers de Santiago y La Romana y switches. Los fragmentos publicados no equivalen a respaldos integrales.
- Comprobar reimportación funcional del laboratorio PNETLab y persistencia del contenedor del servidor.
- Verificar IPv6 extremo a extremo y cerrar las incidencias de conectividad entre sedes, incluida Santiago.
- Completar o confirmar pruebas de servicios DNS, web y correo; failover, OSPF, ACL y seguridad de capa 2.
- Adjuntar evidencia fechada de las pruebas que se ejecuten posteriormente.
- Incorporar actas históricas Scrum únicamente cuando exista una fuente verificable.

## Criterio de interpretación
La presencia de archivos, capturas o configuraciones en el repositorio acredita su publicación, **no** demuestra por sí sola que toda la topología funcione ni que se cumplan todos los requisitos técnicos. Se distinguen las pruebas documentadas, las configuraciones reportadas, las incidencias y los pendientes. No se inventan pruebas ni resultados.

## Material de evidencia
- [Carpeta de 28 capturas](https://github.com/ag131863-ctrl/NovaLink-Entregables-Finales/tree/main/capturas)
- `docs/Expediente_Evidencias_Tecnicas_NovaLink_Equipo6_Con_28_Capturas.docx`
- `docs/INDICE_EXPEDIENTE_CAPTURAS.md`
- `automatizacion/INFORME_AUTOMATIZACION_SSH.md`
