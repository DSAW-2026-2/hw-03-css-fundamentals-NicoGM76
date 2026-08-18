# Bitácora de IA

## Problema consultado

Utilicé IA para resolver un problema de layout responsive. Inicialmente las tarjetas y los enlaces de navegación mantenían prácticamente la misma distribución en todos los tamaños de pantalla. En dispositivos pequeños esto hacía que el contenido se sintiera comprimido, mientras que en pantallas grandes quedaba demasiado espacio sin aprovechar.

## Explicación de la IA

La IA explicó que no era necesario asignar anchos fijos a cada tarjeta. En su lugar, recomendó utilizar CSS Grid y cambiar `grid-template-columns` según el ancho de la pantalla. También explicó que Flexbox era apropiado para la navegación porque permite cambiar fácilmente entre una dirección vertical en móvil y horizontal en tablet o escritorio.

## Versión final

Apliqué una columna como diseño base para móvil, dos columnas entre 640px y 1024px y tres columnas por encima de 1024px. La navegación también cambia de vertical a horizontal. No utilicé `float`, tablas de maquetación, JavaScript ni librerías externas.
