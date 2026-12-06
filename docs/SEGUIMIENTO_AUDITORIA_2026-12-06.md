# Seguimiento de auditoría de entregables — 06-12-2026

## Estado comprobado en GitHub
- `capturas/`: solo `README.md`. Falta publicar las 28 capturas individuales; el índice en `docs/INDICE_EXPEDIENTE_CAPTURAS.md` ya describe su clasificación.
- `automatizacion/`: se conserva el script Python de R1-CORE. En esta rama se corrigió la secuencia de saltos de línea al enviar comandos SSH. Falta adjuntar la salida TXT original sanitizada y el informe PDF de automatización.
- `configs/R1-CORE_respaldo_SSH_completo_05-12-2026_SANITIZADO.txt`: pese al nombre, contiene únicamente una nota explicativa. No presentarlo como respaldo completo.
- `running-configs/`: respaldo de R1-CORE presente; los demás dispositivos no tienen respaldos integrales verificados.
- `laboratorio/`: exportaciones disponibles sin configuraciones sensibles; resta probar reimportación y persistencia del servidor.
- `comandos/`: evidencia NAT/PAT presente; agregar solo salidas verificadas de OSPF, HSRP, VLAN, STP/EtherChannel, ACL y conectividad cuando se recuperen.
- `docs/`: corregida la referencia rota en `00-arquitectura.md` para enlazar el archivo real `08-pruebas-y-evidencias.md`.
- `docs/sprints/`: PDF Scrum presente; no afirmar la existencia de actas históricas sin respaldo documental.

## Siguientes pasos
1. Recuperar el paquete de 28 imágenes del equipo y publicar archivos originales, sin generar capturas ficticias.
2. Recuperar el respaldo SSH TXT original de R1-CORE, eliminar contraseñas y material sensible, y publicarlo con nombre que refleje exactamente su contenido.
3. Publicar el informe PDF de automatización si el original está disponible.
4. Solicitar los `show running-config` faltantes a cada responsable, sanearlos y comprobar su procedencia.
5. Verificar que el script corregido funciona en el entorno real. El arreglo textual por sí solo no acredita un respaldo exitoso.
6. Comprobar reimportación PNETLab y restauración persistente del contenedor antes de declarar el laboratorio reproducible.

**Criterio de evidencia:** no fabricar capturas, registros, configuraciones ni resultados de pruebas; conservar fecha y alcance de cada observación.
