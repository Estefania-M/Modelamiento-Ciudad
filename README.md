# Modelamiento de una ciudad en OpenGL

Simulación interactiva de un barrio en 3D desarrollada con **Python, OpenGL y GLSL**. Puedes recorrer las calles, observar el barrio desde arriba y seguir el trayecto de un automóvil mientras cambia la iluminación entre el día y la noche.

## Vista previa

| Barrio de día | Barrio de noche |
|:---:|:---:|
| ![Vista ortográfica del barrio de día](Imagenes%20Barrio/Parte%202/Vista%20Ortografica%20de%20D%C3%ADa.PNG) | ![Vista ortográfica del barrio de noche](Imagenes%20Barrio/Parte%202/Vista%20Ortografica%20de%20Noche.PNG) |
| **Giro del automóvil de día** | **Giro del automóvil de noche** |
| ![Automóvil doblando de día](Imagenes%20Barrio/Parte%202/AutoDoblandoSol.PNG) | ![Automóvil doblando de noche](Imagenes%20Barrio/Parte%202/AutoDoblandoLuna.PNG) |
| **Alumbrado público de día** | **Alumbrado público de noche** |
| ![Poste de alumbrado de día](Imagenes%20Barrio/Parte%202/PostedeD%C3%ADa.PNG) | ![Poste de alumbrado de noche](Imagenes%20Barrio/Parte%202/PostedeNoche.PNG) |

### Modelos de casas y esquina de la plaza

| Casa modelo 1 | Casa modelo 2 |
|:---:|:---:|
| ![Casa modelo 1](Imagenes%20Barrio/Parte%201/Modelo%20Casa%201.PNG) | ![Casa modelo 2](Imagenes%20Barrio/Parte%201/Modelo%20Casa%202.PNG) |
| **Casa modelo 3** | **Esquina de la plaza** |
| ![Casa modelo 3](Imagenes%20Barrio/Parte%201/Modelo%20Casa%203.PNG) | ![Esquina de la plaza](Imagenes%20Barrio/Parte%201/Esquina%20Plaza.PNG) |

[Ver capturas de la primera etapa](Imagenes%20Barrio/Parte%201) · [Ver todas las capturas de la versión final](Imagenes%20Barrio/Parte%202)

## Funcionalidades

- **Modelamiento 3D.** Las casas, calles, postes y el automóvil se construyen a partir de figuras geométricas, transformaciones y grafos de escena.

- **Cámaras interactivas.** La cámara en perspectiva permite recorrer el barrio. En la vista ortográfica, un prisma triangular indica la posición y orientación de la cámara del recorrido.

- **Ciclo de día y noche.** El Sol y la Luna completan su recorrido en 48 segundos. El reloj en pantalla se actualiza cada 30 minutos simulados.

- **Animación del automóvil.** El vehículo sigue una trayectoria definida por curvas de Bézier. Al doblar, enciende las luces traseras y los intermitentes del lado correspondiente.

- **Iluminación dinámica.** Los shaders en GLSL combinan distintas fuentes de luz sobre superficies con colores y texturas. De noche, los faros del automóvil iluminan el camino.

## Ejecución

Con Python y las dependencias del proyecto instaladas, ejecuta los siguientes comandos en una terminal.

```bash
git clone https://github.com/Estefania-M/Modelamiento-Ciudad.git
cd Modelamiento-Ciudad
python t2p2.py
```

La simulación comienza a medianoche, con el automóvil doblando en una esquina. Presiona **O** para ver el barrio completo y vuelve a presionarla para regresar a la vista en perspectiva.

## Controles

| Tecla | Acción |
|---|---|
| `W` / `S` | Avanzar o retroceder. |
| `A` / `D` | Girar la cámara hacia la izquierda o la derecha. |
| `↑` / `↓` | Elevar o descender la cámara. |
| `O` | Alternar entre la vista en perspectiva y la ortográfica. |
| `Espacio` | Alternar entre superficies rellenas y malla de alambre. |
| `Ctrl izquierdo` | Mostrar u ocultar los ejes X, Y y Z. |

## Estructura del proyecto

| Archivo o carpeta | Contenido |
|---|---|
| [`t2p2.py`](t2p2.py) | Punto de entrada, configuración de cámaras y luces, controles y ciclo de renderizado. |
| [`libs/`](libs/) | Módulos de apoyo para el modelamiento y renderizado de la escena. |
| [`assets/`](assets/) | Recursos gráficos del barrio. |
| [`Imagenes Barrio/`](Imagenes%20Barrio/) | Capturas de las dos etapas del proyecto. |
| [`LEEME.txt`](LEEME.txt) | Notas originales del proyecto. |

## Limitaciones conocidas

La carga inicial puede tardar. En ocasiones, la cámara en perspectiva puede descender por debajo del suelo y la aplicación puede cerrarse inesperadamente.

## Autoría y créditos

Proyecto académico desarrollado por **Estefanía Muñoz Miranda** en la Universidad de Chile, durante el semestre de otoño de 2022. El desarrollo se basó en las clases auxiliares, el material de apoyo y los ejemplos del repositorio del curso.
