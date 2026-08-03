# Distribuciones de Teclado

Este repositorio almacena mis exportaciones de distribuciones de teclado.

## Distribuciones

- `corne_v4/jens.vil`

## Corne v4

Fuente: `corne_v4/jens.vil`

### Capas

- Capa 0: capa base (incluye `FN_MO13`, `FN_MO23`, `TD(2)`, `LGUI`)
- Capa 1: números + flechas
- Capa 2: símbolos + multimedia
- Capa 3: macros de tmux

### Mapa de macros de tmux de la Capa 3

Distribución de filas:

- Izquierda: `M12 M11 M10 M7 M8 M9`
- Derecha: `M1 M2 M3 M4 M5 M6`

Macros:

- `M1`: panel izquierdo, `C-b h`
- `M2`: panel inferior, `C-b j`
- `M3`: panel superior, `C-b k`
- `M4`: panel derecho, `C-b l`
- `M5`: dividir panel en nueva ventana, `C-b !`
- `M6`: alternar zoom del panel, `C-b z`
- `M7`: ventana anterior, mantener `Ctrl` + pulsar `b+h`
- `M8`: ventana siguiente, mantener `Ctrl` + pulsar `b+l`
- `M9`: nueva ventana, `C-b c`
- `M10`: dividir verticalmente, `C-b -`
- `M11`: dividir horizontalmente, `C-b _`
- `M12`: entrar en modo copia, `C-b Enter`

Otra macro:

- `M0` (pulgar de Capa 1): `Shift+Enter`
