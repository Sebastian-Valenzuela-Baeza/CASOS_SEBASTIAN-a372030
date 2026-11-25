# CASOS_SEBASTIAN-a372030
Son los casos faltantes de las simulaciones cfd 
Casos corridos por Sebastián dentro del equipo de tres (Nivel 2, plantilla con descarga, tobera_descarga.geo).
Ae/At = 4.8, γ = 1.4, p0 = T0 = 1.

| Carpeta | Descripción |
|---|---|
| 08_C_descarga | Caso C con región de descarga |
| 11_O_local2 | Resolución local del caso O – refinamiento 2 |
| 12_O_local3 | Resolución local del caso O – refinamiento 3 |
| 14_C1_barrido, 15_C2_barrido, 16_C3_barrido | Barrido de contrapresiones |
| Barrido/barrido.py | Script de extracción automatizada del barrido |
| tobera-con-descarga/ | Scripts de la plantilla (balance, chorro, validar) |

**Notas**
- Por peso no se incluyen las carpetas de tiempo, `processor*` ni `constant/polyMesh`. La malla se regenera con el .geo y gmshToFoam, y los casos se reproducen con `Allrun`.
- Los `log.foamRun.*` están recortados: conservan las primeras 300 líneas (configuración) y las últimas 3000 (residuales finales y End). Los logs completos están disponibles si se solicitan.
