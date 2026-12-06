# EggBot

<p align="center">
  <img src="web/assets/img/Eggbots.jpg" alt="Logo del equipo Eggbots" width="150">
</p>

<p align="center">
  Robot sumo autónomo diseñado para detectar al rival, atacar y mantenerse dentro del dohyo.
  <br>
  <strong>ESP32 · Arduino · PlatformIO</strong>
</p>

<p align="center">
  <img src="web/assets/fotos/battlebot.jpg" alt="Montaje del robot EggBot con su placa ESP32" width="420">
</p>

[Web del proyecto](https://battlebots.robotica.gal/Eggbots/) · [Lista de componentes](https://docs.google.com/spreadsheets/d/1ZMKZPNqryC1lRq46kaxvph4U0cHYfyVd0BvwiHCcG7o/edit?usp=sharing)

## El robot

El firmware del ESP32 combina cuatro sensores para localizar al oponente con dos sensores de borde para evitar salir del dohyo. Según las lecturas, el robot busca, ataca o ejecuta una maniobra de escape; un interruptor controla el arranque y la parada.

## Firmware

El proyecto de PlatformIO está en [`SUMO_COMBATE/`](SUMO_COMBATE/). Con PlatformIO Core instalado, compila, carga y abre el monitor serie con:

```bash
cd SUMO_COMBATE
pio run -e esp32dev
pio run -e esp32dev -t upload
pio device monitor -b 115200
```

Consulta el [mapa de pines](SUMO_COMBATE/PINES.md) antes de conectar los sensores y motores.

## Diseño

| Carpeta | Contenido |
| --- | --- |
| [`SUMO_COMBATE/`](SUMO_COMBATE/) | Firmware y configuración de PlatformIO |
| [`electronica/`](electronica/) | Esquemas, placas y archivos de fabricación |
| [`mecanica/`](mecanica/) | Diseño mecánico y modelos del chasis |
| [`web/`](web/) | Sitio y documentación del equipo |
