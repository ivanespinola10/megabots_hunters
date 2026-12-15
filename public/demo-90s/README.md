# Megabots Hunters · Sector 07

En esta rama, el cazador sale a buscar componentes y su Megabot compite en la arena. La demo funciona sin dependencias y mantiene una partida independiente del RPG de la raíz.

## Cómo jugar

Abrí [index.html](./index.html) desde la carpeta descomprimida con un navegador. Si ya usás Vite desde la raíz del proyecto, entrá en /demo-90s/ en el servidor local. En celular, usá la pantalla horizontal.

1. **Cacería de 90 segundos.** Controlás al piloto. Movete con A/D o las flechas, saltá con W o ↑ y esquivá con Shift o X. Mantené Espacio o J para disparar. P o Escape pausa la partida. En pantallas táctiles aparecen botones.
2. **Recuperación.** El disparo apunta primero al cañón. Cuando caiga, pasá sobre él y destruí el núcleo antes de que se agote el tiempo. Cada victoria entrega una placa y, si lo llevás equipado, un cañón de Óxido.
3. **Taller.** Instalá el cañón en Striker para subir el daño de 14 a 22. Podés desmontarlo sin perderlo o fabricar uno con tres placas. El piloto empieza cada cacería con su equipo de campo.
4. **Arena.** Kira controla a Víbora mediante una estrategia local de CPU. Destruí su brazo para reducir sus ataques a 6 de daño o atacá el núcleo directamente. Cada tercer turno tiene un golpe fuerte si conserva el brazo. Disponés de una defensa con reparación por duelo. Volver a Base abandona el duelo.

## Guardado y alcance

Se guardan las cacerías ganadas, las placas, los cañones, la instalación y las victorias en la arena en localStorage bajo `megabots.hunters.sector07.v2`. Usá el mismo navegador y la misma ubicación. El guardado de archivos abiertos directamente puede variar entre navegadores. Si el navegador bloquea el almacenamiento, la base avisa que el progreso dura solo la sesión. Los combates en curso no se reanudan al recargar.

Esta versión incluye una presa, un chasis y una rival local. La arena usa reglas simplificadas propias de la demo. Los desafíos contra robots de otros jugadores, los perfiles en línea y las ligas quedan para una etapa posterior.

## Prueba rápida

- Ganá una cacería con el cañón, instalalo y recargá. Striker debe conservar el arma y el inventario debe descontar una unidad.
- Atacá el núcleo cinco veces con el cañón. Debe registrarse una victoria.
- Desmontá el cañón y probá destruir el brazo antes de atacar el núcleo. También se puede ganar con el pulso básico.
- Dejá que termine una cacería en derrota. El inventario debe quedar igual.
