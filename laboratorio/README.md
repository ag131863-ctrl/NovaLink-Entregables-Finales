# Laboratorio PNETLab — NovaLink

## Exportación de topología publicada

**Archivo principal:** [NovaLink_Topologia_PNETLab_Sin_Configuraciones_Sensibles.zip](NovaLink_Topologia_PNETLab_Sin_Configuraciones_Sensibles.zip)

- Contiene `PRODUCTO 10.unl`, derivado del ZIP PNETLab proporcionado por el equipo el 06-12-2026.
- Conserva **29 nodos**, **36 redes**, interfaces, enlaces, posiciones y objetos gráficos originales de la topología.
- La imagen de fondo y los textos gráficos del laboratorio se conservan.
- Se eliminaron los atributos `config_data` y `config_script` de todos los nodos y se estableció `config="0"` para **evitar publicar configuraciones y claves incrustadas**.

**Advertencia:** esta es una exportación **sanitizada** y no contiene las configuraciones de routers/switches del ZIP original. La reimportación y la operación funcional en PNETLab **no se han validado**. La exportación tampoco contiene por sí sola los datos persistentes del contenedor Docker.

## Alternativa ligera

[PRODUCTO_10_Topologia_Sin_Configs.unl.gz](PRODUCTO_10_Topologia_Sin_Configs.unl.gz): versión GZIP ligera del archivo `.unl`, sin configuraciones ni objetos gráficos incrustados.

Para descomprimirla en Linux/macOS:

```bash
gzip -dk PRODUCTO_10_Topologia_Sin_Configs.unl.gz
```

En Windows puede extraerse con 7-Zip.

## Diagrama y captura

- [Captura real de la topología](../img/topologia/NovaLink_Topologia_Completa_Captura_05-12-2026.png)
- [Diagrama SVG derivado de los enlaces](../img/topologia/PRODUCTO_10_topologia_derivada.svg)

La captura está fechada por su nombre de archivo (05-12-2026) y no demuestra por sí sola que el laboratorio haya sido reimportado o validado el 06-12-2026.
