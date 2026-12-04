![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Calendario perpetuo BCD — IEEE Open Silicon Bootcamp 2026

Proyecto del México–Bajío TRUST Hub para Tiny Tapeout. Calendario **DD/MM/AAAA** en BCD con meses de 28, 29, 30 o 31 días, años de 0000 a 9999 y la regla gregoriana completa de años bisiestos.

- [Documentación del proyecto (pines y funcionamiento)](docs/info.md)

## Archivos

| Archivo | Contenido |
|---|---|
| `src/tt_um_calendario_perpetuo.v` | Módulo top con la interfaz de Tiny Tapeout: sincronizadores, antirrebote y multiplexor de salida |
| `src/calendario_core.v` | Núcleo del calendario: días, meses, años, bisiesto y clasificador de mes |
| `test/test.py` | Pruebas cocotb (RTL y gate level) |
| `test/tb_exhaustivo.v` | Recorre todos los días de 0000 a 9999 contra un modelo de referencia |

## Correr las pruebas en tu computadora

```sh
cd test
pip install -r requirements.txt     # requiere también iverilog
make                                # pruebas cocotb
iverilog -g2012 -o tb_ex ../src/calendario_core.v tb_exhaustivo.v && vvp tb_ex   # prueba exhaustiva
```

## Recursos

- [FAQ de Tiny Tapeout](https://tinytapeout.com/faq/)
- [Lecciones de diseño digital](https://tinytapeout.com/digital_design/)
- [Habilitar GitHub Pages para el visor 3D](https://tinytapeout.com/faq/#my-github-action-is-failing-on-the-pages-part)
