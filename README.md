# practica2_robotica

Práctica 2 de Robótica: ingesta, calibración y procesamiento de imágenes de una cámara USB con
ROS 2 Jazzy. Todo el código está en el paquete `practica_2`.

## Dónde está cada cosa

| Punto del enunciado | Archivo | Cómo se ejecuta |
|---|---|---|
| 1. Publicar la cámara con `usb_cam` | [`practica_2/launch/camara.launch.py`](practica_2/launch/camara.launch.py) | `ros2 launch practica_2 camara.launch.py` |
| 2. Ingerir y guardar 10 imágenes distintas | [`practica_2/practica_2/capturador_imagenes.py`](practica_2/practica_2/capturador_imagenes.py) (nodo) y [`practica_2/practica_2/analisis_imagen.py`](practica_2/practica_2/analisis_imagen.py) (funciones de nitidez, diferencia y ArUco) | `ros2 run practica_2 capturador_imagenes` |
| 3. Calibrar con `camera_calibration` | [`practica_2/config/calibracion_camara.yaml`](practica_2/config/calibracion_camara.yaml) (resultado de la calibración) | `ros2 run camera_calibration cameracalibrator ...` (ver [punto 3](#3-calibración-de-la-cámara)) |
| 4. Aplicar la calibración con OpenCV y `cv_bridge` | [`practica_2/practica_2/corrector_distorsion.py`](practica_2/practica_2/corrector_distorsion.py) | `ros2 run practica_2 corrector_distorsion` |

Otros archivos del paquete:

```
practica_2/
├── launch/camara.launch.py          # Punto 1
├── config/calibracion_camara.yaml   # Punto 3: K y D de la cámara (lo carga el launch)
├── practica_2/
│   ├── analisis_imagen.py           # Punto 2: funciones de imagen sin ROS
│   ├── capturador_imagenes.py       # Punto 2: nodo que guarda las 10 imágenes
│   └── corrector_distorsion.py      # Punto 4: nodo que quita la distorsión
├── setup.py                         # Registra los nodos (entry_points) e instala launch/ y config/
├── package.xml                      # Dependencias
└── test/                            # Tests de estilo de ament (flake8, pep257, copyright)
```

| Punto | Autor |
|---|---|
| 1 y 2 | Iker |
| 3 y 4 | Jorge |

## Preparar el entorno

1. La webcam tiene que estar dentro del contenedor. En el repositorio del laboratorio
   (`ros2_mucsi_26_27-main`) se añade un `docker-compose.override.yml` junto a
   `docker-compose.yml`:

   ```yaml
   services:
     desktop:
       devices:
         - /dev/video0:/dev/video0
         - /dev/video2:/dev/video2
   ```

   y se vuelve a ejecutar `./lab.sh iniciar`. Con `./lab.sh iniciar --lab` no hace falta, porque
   ese perfil ya monta todo `/dev`.

2. Dentro del contenedor hay que instalar el calibrador (se pierde si se recrea el contenedor):

   ```bash
   sudo apt update && sudo apt install -y ros-jazzy-camera-calibration
   ```

3. Compilar:

   ```bash
   cd ~/ros_workspace && colcon build --symlink-install --packages-select practica_2
   source install/setup.bash
   ```

## 1. Publicador de imágenes

```bash
ros2 launch practica_2 camara.launch.py
```

Lanza `usb_cam` (publica `/image_raw` y `/camera_info`) y `rqt_image_view`. Argumentos:
`video_device` (por defecto `/dev/video2`, la cámara USB; `/dev/video0` es la webcam integrada), `camera_info_url` y `mostrar_visor`.

## 2. Ingesta de 10 imágenes distintas

Con la cámara lanzada, en otra terminal:

```bash
ros2 run practica_2 capturador_imagenes
```

El nodo convierte cada mensaje con `cv_bridge` y solo guarda un fotograma si:

- es nítido (varianza del Laplaciano ≥ `nitidez_minima`), para descartar fotogramas movidos;
- se diferencia de **todas** las imágenes ya guardadas en más de `diferencia_minima` niveles de
  gris de media. Se comparan versiones reducidas y suavizadas para que el ruido del sensor no
  cuente como diferencia;
- opcionalmente, se ven al menos `marcadores_minimos` marcadores de la hoja ArUco de Visión
  (`DICT_4X4_50`, IDs 0-3). Por defecto no se exige.

Las imágenes se guardan como `capturas/imagen_01.png` … `imagen_10.png` (en la carpeta desde la
que se lanza) y el nodo termina solo. Parámetros:

| Parámetro | Por defecto | Descripción |
|---|---|---|
| `topic_imagen` | `/image_raw` | Topic de entrada |
| `numero_imagenes` | `10` | Imágenes a guardar |
| `directorio_salida` | `capturas` | Carpeta de salida |
| `diferencia_minima` | `10.0` | Diferencia media mínima con las ya guardadas (0-255) |
| `nitidez_minima` | `6.0` | Varianza del Laplaciano mínima |
| `marcadores_minimos` | `0` | Marcadores ArUco que deben verse (0 = no se exige) |

Ejemplo exigiendo que se vea la hoja de marcadores:

```bash
ros2 run practica_2 capturador_imagenes --ros-args -p marcadores_minimos:=3
```

## 3. Calibración de la cámara

Resultado: [`practica_2/config/calibracion_camara.yaml`](practica_2/config/calibracion_camara.yaml).
`camara.launch.py` lo carga por defecto y `usb_cam` lo publica en `/camera_info`.

Se calibró con un tablero de ajedrez de 10x7 cuadros (9x6 esquinas interiores) y 40 muestras.
Con la cámara lanzada:

```bash
ros2 run camera_calibration cameracalibrator --size 9x6 --square 0.025 \
  --no-service-check --ros-args -r image:=/image_raw
```

1. Mover el tablero por toda la imagen (barras X, Y, Size y Skew) hasta que se active
   **CALIBRATE**, pulsarlo y después **SAVE**.
2. Extraer el YAML y copiarlo al paquete:

   ```bash
   cd /tmp && tar -xzf calibrationdata.tar.gz ost.yaml
   cp /tmp/ost.yaml ~/ros_workspace/src/practica2_robotica/practica_2/config/calibracion_camara.yaml
   cd ~/ros_workspace && colcon build --symlink-install --packages-select practica_2
   ```

3. Comprobar que `ros2 topic echo /camera_info --once` muestra `k` y `d` distintos de cero.

Parámetros obtenidos (imagen de 640x360):

| | Valor |
|---|---|
| fx, fy | 755.1, 756.9 |
| cx, cy | 317.4, 185.8 |
| D (k1, k2, p1, p2, k3) | -0.413, 0.309, -0.002, -0.001, 0.0 |

k1 negativo indica distorsión de barril: las rectas se curvan hacia fuera en los bordes.

> La calibración solo es válida para la resolución con la que se hizo (640x360). Si la cámara se
> abre a otra resolución, hay que recalibrar.

## 4. Aplicación de la calibración

Con la cámara lanzada (y el YAML del punto 3 instalado), en otra terminal:

```bash
ros2 run practica_2 corrector_distorsion
```

El nodo:

1. Se suscribe a `/camera_info` y saca `K = np.array(msg.k).reshape(3, 3)` y `D = np.array(msg.d)`.
   Si `K` es cero (no hay YAML), avisa y no publica nada.
2. Calcula una vez los mapas de corrección con `cv2.getOptimalNewCameraMatrix` y
   `cv2.initUndistortRectifyMap`, y los vuelve a calcular solo si cambia la calibración o la
   resolución.
3. Se suscribe a `/image_raw`, convierte cada mensaje con `CvBridge.imgmsg_to_cv2(..., 'bgr8')`,
   le aplica `cv2.remap` y publica el resultado con `cv2_to_imgmsg` en `/image_rect`.

Para ver el antes y el después, abrir `rqt_image_view` y alternar entre `/image_raw` y
`/image_rect`.

También puede corregir las imágenes guardadas en el punto 2. Las escribe en
`capturas_corregidas/`:

```bash
ros2 run practica_2 corrector_distorsion --ros-args -p directorio_capturas:=capturas
```

| Parámetro | Por defecto | Descripción |
|---|---|---|
| `topic_imagen` | `/image_raw` | Imagen de entrada |
| `topic_info` | `/camera_info` | Calibración de la cámara |
| `topic_corregida` | `/image_rect` | Imagen corregida (salida) |
| `directorio_capturas` | `''` | Carpeta de PNG que corregir al recibir la calibración (vacío = ninguna) |

## Comprobar el estilo

```bash
cd ~/ros_workspace
ament_flake8 src/practica2_robotica/practica_2
ament_pep257 src/practica2_robotica/practica_2
```
