# PC-BUILDER

Versión modificada desde EXTREMIS Final Fusion.

## Cambios aplicados

- El nombre visible del proyecto ahora es **PC-BUILDER**.
- La sección de registro/login ya no muestra consola JSON ni token.
- El usuario solo ve si se registró, inició sesión o cerró sesión.
- Se agregaron tres pre-creaciones de computadora:
  - Baja gama.
  - Media gama.
  - Alta gama.
- Se mantiene el PC Builder con análisis de compatibilidad.
- Se mantiene autenticación JWT, dashboard protegido y guardado de armados.

## Cómo ejecutar

```powershell
npm.cmd install
npm.cmd start
```

Abrir:

```text
http://localhost:3000
```

## Pre-creaciones

- **Baja gama:** i5-12400F, H610 DDR4, 16 GB DDR4, RX 6600, 500W, gabinete mATX.
- **Media gama:** Ryzen 5 5600, B550M, 32 GB DDR4, RTX 4060, 550W.
- **Alta gama:** Ryzen 7 7800X3D, B650, 32 GB DDR5, RTX 4080 Super, 850W.
