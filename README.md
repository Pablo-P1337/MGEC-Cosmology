# Cosmic Gravitational-Electromagnetic Model (MGEC v12.0)

Stationary conformal cosmological framework and deterministic astrophysical inference engine with **0 free parameters per object** (14 audited modules running in < 1 s).

- **Author:** Pablo Pérez (Independent Researcher, Argentina)
- **Zenodo Concept DOI (all versions):** https://doi.org/10.5281/zenodo.25553579
- **Zenodo Version DOI (v12.0):** https://doi.org/10.5281/zenodo.25611030
- 
- ## Scientific & Instrumental Use Cases (Using MGEC as a Calculator)
Researchers can import `mgec_v12_0_full_autonomo.py` directly into their own pipelines to:
1. **Predict galaxy rotation velocities (`V_flat`)** from baryonic mass (`L_disk`, `L_bulge`, `M_HI`) with **0 free parameters** (e.g., for newly observed JWST or ALMA galaxies).
2. **Quantify apparent Dark Matter equivalence (`M_DM,eq`)** at any outer radius `R_ext`.
3. **Run live custom catalogs:** Place your own `Pantheon+SH0ES.dat` or `catalogo_frb_lpt.csv` in the same folder and the script will automatically detect and fit them in real time.

### Example: Predict a new galaxy not in SPARC (e.g., Andromeda M31)
    import numpy as np
    import mgec_v12_0_full_autonomo as m

    a0 = (m.c**2) / (2 * np.pi * 1.372e26)
    M_bar = 1.15e11 * m.M_sun  # Baryonic mass (stars + gas)
    f_bul = 0.30               # Bulge-to-total luminosity ratio
    v_pred = (((m.G * M_bar * 1.1926 * a0)**0.25) / 1000) * (1 + (np.pi/12)*np.sqrt(f_bul))
    print(f"Predicted V_flat: {v_pred:.1f} km/s")


## Included Files
- `mgec_v12_0_full_autonomo.py`: Self-contained Python source code (NumPy/SciPy).
- `COSMIC GRAVITATIONAL-ELECTROMAGNETIC MODEL V12.0.pdf`: Full treatise in English.
- `MGEC_v12_0_Tratado_y_Auditoria_Integral_ES.pdf`: Full treatise in Spanish.

## Quick Start
    pip install numpy scipy
    python mgec_v12_0_full_autonomo.py

    ## Project Status (Work in Progress)
While the **14 computational modules** included in `v12.0` are fully functional and reproducible as a zero-free-parameter astrophysical inference tool, **MGEC remains an active research project in continuous development** rather than a closed or finalized theory. Upcoming releases will expand the framework and deepen its analytical foundations.


---

# Modelo Gravitatorio-Electromagnético Cósmico (MGEC v12.0)

Marco cosmológico estacionario conforme y motor de inferencia astrofísica determinista con **0 parámetros libres por objeto** (14 módulos auditados en < 1 s).

- **Autor:** Pablo Pérez (Investigador Independiente, Argentina)
- **DOI Zenodo (todas las versiones):** https://doi.org/10.5281/zenodo.25553579
- **DOI Zenodo (v12.0):** https://doi.org/10.5281/zenodo.25611030

## Casos de Uso Científicos e Instrumentales (Usando MGEC como Calculadora)
Los investigadores pueden importar `mgec_v12_0_full_autonomo.py` directamente en sus propios flujos de trabajo para:
1. **Predecir velocidades de rotación galáctica (`V_flat`)** a partir de la masa bariónica (`L_disk`, `L_bulge`, `M_HI`) con **0 parámetros libres** (por ejemplo, para galaxias recién observadas con JWST o ALMA).
2. **Cuantificar la equivalencia aparente de Materia Oscura (`M_DM,eq`)** en cualquier radio exterior `R_ext`.
3. **Analizar catálogos propios en vivo:** Coloca tus propios archivos `Pantheon+SH0ES.dat` o `catalogo_frb_lpt.csv` en la misma carpeta y el script los detectará y ajustará automáticamente en tiempo real.

### Ejemplo: Predecir una galaxia nueva fuera de SPARC (ej. Andrómeda M31)
    import numpy as np
    import mgec_v12_0_full_autonomo as m

    a0 = (m.c**2) / (2 * np.pi * 1.372e26)
    M_bar = 1.15e11 * m.M_sun  # Masa bariónica (estrellas + gas)
    f_bul = 0.30               # Razón de luminosidad bulbo / total
    v_pred = (((m.G * M_bar * 1.1926 * a0)**0.25) / 1000) * (1 + (np.pi/12)*np.sqrt(f_bul))
    print(f"V_flat predicha: {v_pred:.1f} km/s")


## Archivos incluidos
- `mgec_v12_0_full_autonomo.py`: Código fuente autocontenido (NumPy/SciPy).
- `MGEC_v12_0_Tratado_y_Auditoria_Integral_ES.pdf`: Tratado completo en español.
- `COSMIC GRAVITATIONAL-ELECTROMAGNETIC MODEL V12.0.pdf`: Tratado completo en inglés.

## Ejecución rápida
    pip install numpy scipy
    python mgec_v12_0_full_autonomo.py

    ## Estado del Proyecto (Trabajo en Proceso)
Si bien los **14 módulos computacionales** incluidos en la `v12.0` son completamente funcionales y reproducibles como herramienta de inferencia astrofísica de cero parámetros libres, **el MGEC constituye un proyecto de investigación activo en desarrollo continuo** y no una teoría cerrada o definitiva. Futuras versiones continuarán ampliando el marco y profundizando sus fundamentos analíticos.

