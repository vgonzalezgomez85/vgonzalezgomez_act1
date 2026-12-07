# Cuevas de cristales

Nivel 3D en **Unreal Engine 5.4** para la **Actividad 1 de Motores de Videojuegos II**
(Grado en Desarrollo y Diseño de Videojuegos, UNIR).

Autor: Víctor González Gómez

## Descripción

Una cueva subterránea iluminada por cristales brillantes. El jugador entra por un tramo
estrecho y oscuro, recorre varios pasillos, llega a una bifurcación con un ramal sin salida
y desemboca en una sala principal con tres salidas: dos son túneles sin salida y la tercera
lleva a un pasillo final, abierto al cielo, que hace de salida del nivel.

El nivel no incluye gameplay, eventos ni enemigos: solo movimiento por el escenario.

## Contenido destacado

- **Blockout** de pasillos y sala con cubos escalados, recorrible de principio a fin.
- **Materiales:** `M_Rock` (Starter Content) en toda la estructura y un material propio,
  `M_Cristal`, emisivo y con nodo Fresnel para marcar las aristas de los cristales.
- **Cristales** descargados de Fab e importados al proyecto.  Los propios cristales emiten la luz que ilumina la cueva.
- **Niagara:** sistema `NS_Polvo` (plantilla Hanging Particulates), con polvo en suspensión
  de color cian en la sala principal.
- **Luces y postproceso:** luces puntuales de color y un Post Process Volume con exposición
  fija, Bloom y Viñeta.
- **Colisiones** revisadas con `show collision`.
- **Postproceso:** Post Process Volume con exposición fija, Bloom y Viñeta.
- 

## Cómo abrirlo

1. Instalar **Unreal Engine 5.4**.
2. Clonar este repositorio. Usa **Git LFS** para los archivos del proyecto, así que debe
   estar instalado antes de clonar (`git lfs install`).
3. Abrir el archivo `.uproject` y esperar a que se compilen los shaders.
4. Abrir el mapa `Content/Maps/L_CuevasCristales` y pulsar Play.

## Enlaces

- Vídeo de demostración: [Vgonzalezgomez_Video_Demo_MotoresII_Actividad1.mp4](https://alumnosunir-my.sharepoint.com/:v:/g/personal/victor_gonzalez067_comunidadunir_net/IQC-sPeCgvzIS5MhDE6m8H-BAZ9u_U48ZxaEiuKXHIpP_sg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=EinIzA)
