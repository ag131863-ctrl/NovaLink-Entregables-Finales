# Informe técnico de automatización SSH — NovaLink

**Proyecto:** NovaLink Comercial — Equipo 6  
**Equipo automatizado con evidencia:** R1-CORE  
**Fecha de revisión:** 06-12-2026

## Objetivo
Automatizar mediante Python y SSH la recolección de comandos de diagnóstico y configuración del router R1-CORE, para facilitar la trazabilidad y el respaldo del laboratorio.

## Implementación documentada
Archivo fuente: [novalink_automatizacion_r1_core.py](novalink_automatizacion_r1_core.py).

El script utiliza `subprocess` para invocar un cliente SSH, crea una carpeta `respaldos`, genera un nombre de archivo con fecha y hora, y solicita los siguientes comandos:

```text
terminal length 0
show ip interface brief
show ip route
show ip ospf neighbor
show running-config
exit
```

El script comprueba que la ejecución finalice sin error y que la salida incluya `hostname R1-CORE` antes de guardar el resultado en TXT con permisos restrictivos.

## Corrección efectuada
Se reemplazaron secuencias literales de barra invertida y n por caracteres reales de nueva línea en la entrada enviada al proceso SSH. Esta corrección de código no equivale a una nueva ejecución validada.

## Evidencia disponible
- Código Python publicado en esta carpeta.
- Capturas históricas de automatización dentro del expediente Word en `docs/`, sección de automatización.
- Configuración sanitizada de R1-CORE en `running-configs/`.

## Limitaciones
- El TXT original completo de la sesión SSH no está publicado en esta carpeta.
- No se verificó una ejecución adicional del script corregido.
- No se acredita automatización completada en R2 ni en todos los switches.
- La compatibilidad SSH antigua (`ssh-rsa` y `diffie-hellman-group14-sha1`) está limitada al laboratorio; no se recomienda para producción.
- No incluir claves privadas, contraseñas ni secretos en respaldos publicados.

**Conclusión:** se documenta el desarrollo y la corrección de la automatización de R1-CORE, con evidencia histórica en el expediente. La verificación posterior del código corregido y la publicación del TXT completo siguen pendientes.
