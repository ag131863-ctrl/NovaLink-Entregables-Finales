# Laboratorio PNETLab — NovaLink

## Topología incorporada

- [PRODUCTO_10_Topologia_Sin_Configs.unl.gz](PRODUCTO_10_Topologia_Sin_Configs.unl.gz): archivo **GZIP** que contiene una topología PNETLab `.unl` con **29 nodos y 36 redes**. Se generó desde la exportación aportada por el equipo el 06-12-2026.
- [Diagrama SVG](../img/topologia/PRODUCTO_10_topologia_derivada.svg): representación visual derivada de las coordenadas y enlaces del mismo archivo.

**Seguridad y alcance:** la exportación original incluye configuraciones incrustadas de equipos y material de claves de IPsec. Por seguridad, en la versión publicada se quitaron todos los atributos `config_data` y `config_script`, y se desactivó la importación automática de configuraciones. También se omitieron los objetos gráficos incrustados (imagen y textos) para reducir el tamaño. **No es el ZIP original completo** y no contiene las configuraciones de dispositivos.

### Cómo recuperar el archivo `.unl`

En Linux/macOS:

```bash
gzip -dk PRODUCTO_10_Topologia_Sin_Configs.unl.gz
```

En Windows, extraer el archivo con 7-Zip para obtener `PRODUCTO_10_Topologia_Sin_Configs.unl`.

El resultado conserva nodos, interfaces, conexiones y redes para documentación; la **reimportación funcional en PNETLab no ha sido verificada**.

### Exportación completa

El ZIP aportado por el equipo contenía `PRODUCTO 10.unl` (29 nodos: 17 IOL, 11 VPCS y 1 Docker). La exportación no contiene por sí sola los datos persistentes del contenedor Docker. Antes de publicar una exportación completa se deben revisar y sanitizar las claves y credenciales de sus configuraciones.
