# 🎅 Santa, la impresora de medianoche

¿Cómo entrega Santa todos los regalos a medianoche? Como una impresora de punto:
sigue el meridiano de las 12, baja del Polo Norte al Polo Sur, regresa, recarga y
avanza un minuto. 1,440 pasadas y listo. Santa es mágico: aquí no hay física.

**Verlo en acción:** https://cjx3m.github.io/santa-impresora/

## Vistas
Un globo que gira para seguir a Santa, o el mapa plano (botón «Ver mapa»).

## Editar
El código está en `template.html`; `index.html` se genera (no lo edites a mano):

    npm install && npm run build

## Datos
Ciudades: [GeoNames](https://www.geonames.org/) (CC BY 4.0), vía `all-the-cities`.
Continentes: Natural Earth, vía `world-atlas`.
