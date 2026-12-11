# Ancho de línea de láseres por el método autoheterodino

Medición del ancho de línea Δν de láseres de diodo (L1–L3 con y sin Littrow, y dos láseres butterfly) con un interferómetro autoheterodino y un analizador de espectro Rigol DSA875. Cada espectro se ajusta con la Ec. 6 de Richter et al. (1986), que vale cuando el retardo de la fibra no es mucho mayor que el tiempo de coherencia.

![Montaje](montaje.png)

## Resultados

El L1 butterfly a 16 mW da **Δν = 201 y 215 kHz** en dos repeticiones: es el resultado más confiable. Todos los batidos traen además un pedestal gaussiano de ruido de frecuencia 1/f que la Ec. 6 no incluye.

| Medición | Fecha | Δν (kHz) | Confianza |
| --- | --- | --- | --- |
| L1 butterfly 16 mW (a) | 11/12/2026 | 201 ± 4 | buena: la repetición coincide dentro de 7 % |
| L1 butterfly 16 mW (b) | 11/12/2026 | 215 ± 4 | buena |
| L1 butterfly 10 mW | 11/12/2026 | 279 ± 4 | media: pico corrido y asimétrico |
| L2 butterfly 10.4 mW | 11/12/2026 | 422 ± 7 | cota superior: espiga coherente que la Ec. 6 no explica |
| L3 sin Littrow, 200 avg | 09/12/2026 | 55 ± 2 | media: 59–65 kHz si se corrige el promedio en dB |
| L1 sin Littrow, 200 avg | 09/12/2026 | 104 ± 2 | media-baja: poca señal |
| L1 con Littrow, 200 avg | 09/12/2026 | 163 ± 4 | media-baja: poca señal |
| L1 con Littrow, 50 avg | 09/12/2026 | 71 ± 8 | no usar: un punto cada 83 kHz |
| L2 con Littrow, 50 avg | 09/12/2026 | 66 ± 9 | no usar: un punto cada 250 kHz |

El error es solo estadístico; la incertidumbre real la da la repetibilidad.

## Montaje

| Pieza | Dato |
| --- | --- |
| Fibra de retardo | SMF-28, 1.0047 km → τd = 4.92 µs (franjas cada 203 kHz) |
| AOM | ~83.5 MHz |
| Fotodetector | Thorlabs DET10N2, ~70 MHz de ancho de banda |
| Analizador | Rigol DSA875: RBW 100 kHz, VBW 100 kHz, sweep 2 ms, 50–200 promedios |

## Cómo correrlo

```bash
pip install numpy scipy pandas matplotlib jupyter
jupyter notebook analisis_ancho_de_linea.ipynb
```

Ejecutar todas las celdas (~15 s). El notebook explica cada paso antes de cada celda y guarda los resultados en `Resultados/resultados_ajuste_<fecha>.csv`.

## Archivos

- `analisis_ancho_de_linea.ipynb`: teoría, simulación, ajuste y chequeos.
- `datos/`: trazas del DSA875 (frecuencia en Hz, potencia en dBm). `datos/indice_archivos.csv` describe cada una.
- `montaje.png`: esquema del interferómetro.

## Referencias

- Richter, Mandelberg, Kruger y McGrath, "Linewidth determination from self-heterodyne measurements with subcoherence delay times", *IEEE J. Quantum Electron.* **22**, 2070 (1986).
- L. B. Mercer, "1/f frequency noise effects on self-heterodyne linewidth measurements", *J. Lightwave Technol.* **9**, 485 (1991).

LAMP · Florencia Fuentes
