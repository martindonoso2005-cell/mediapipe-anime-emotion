# Anime Emotion & Hand Music
**Asignatura:** Taller de Diseño de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Ejercicio:** Unidad 3 · Módulo 01: Interacción Natural (NUI) y Visión por Computadora (MediaPipe)  
**Estudiante:** Martín Donoso  
**Aplicación web:** https://martindonoso2005-cell.github.io/mediapipe-anime-emotion/  
(también disponible en el portafolio: https://martindonoso2005-cell.github.io/Portafolio/experimentos/anime-emotion.html)

![Portada](portada.jpg)

---

## Objetivos
- Crear una **interfaz natural** (NUI) que se controle solo con el rostro, las manos y el cuerpo.
- Usar los modelos de **MediaPipe** en el navegador para detectar emociones, dedos y posturas en tiempo real.
- Responder a cada gesto con retroalimentación visual (efectos anime) y sonora (notas musicales).

## Público y contexto de uso
Grupos de amigos, estudiantes o visitantes de una feria que se ponen frente a una pantalla con cámara para jugar con sus caras y manos. Funciona con varias personas a la vez (hasta 5 rostros y 3 cuerpos), en un computador con buena luz.

---

## Descripción
Interfaz natural que se controla con el cuerpo frente a la cámara, sin mouse ni teclado. Usa MediaPipe en el navegador para seguir rostros, manos y cuerpo en tiempo real y responde con efectos gráficos estilo anime y sonido:

- **Rostro (hasta 5 personas):** detecta enojo (ceño fruncido) y dibuja una **vena de enojo** sobre la cabeza, o felicidad (sonrisa) y dibuja **ojos de estrella**, rubor y destellos.
- **Manos:** reconoce los 21 puntos de la mano y toca una nota según los dedos levantados:

  | Dedos levantados | Nota |
  |---|---|
  | Índice | DO |
  | Índice + medio | RE |
  | Índice + medio + anular | MI |
  | Índice + medio + anular + meñique | FA |
  | Los 5 (con pulgar) | SOL |

- **Cuerpo completo (hasta 3 personas):** dibuja el esqueleto de 33 puntos y reconoce posturas: 🙌 brazos arriba, 🙋 una mano arriba, ✈️ pose T y 🧍 de pie.

## Cómo usarlo
1. Abre la aplicación en **Chrome o Edge** en un computador y espera a que carguen los modelos.
2. Toca **Activar Cámara Ahora** y acepta el permiso de la cámara.
3. Pon caras de enojo o felicidad, levanta los dedos para tocar notas y aléjate para que se vea tu cuerpo.
4. Opciones:
   - **Calibrar Neutral:** ajusta la detección a tu cara relajada.
   - **Landmarks:** muestra los puntos detectados.
   - **Audio** y **Cuerpo:** activan o desactivan el sonido y la detección de cuerpo.
   - **Probar Enojo** y **Probar Estrellas:** fuerzan los efectos.
   - **Deslizadores:** cambian la sensibilidad y el tamaño de los efectos.

Todo se procesa en el navegador: el video de la cámara no se envía a ningún servidor.

## Tecnologías
- **MediaPipe Tasks Vision 0.10.3:**
  - **Face Landmarker**, con *blendshapes*, para las emociones.
  - **Hand Landmarker** para los dedos.
  - **Pose Landmarker** (lite) para el cuerpo completo.
- **Canvas 2D** para dibujar los efectos y los esqueletos sobre el video.
- **Web Audio API** para el sintetizador de las notas (piano suave o synth cálido).
- **Tailwind CSS** y **Lucide** para la interfaz.

## Proceso y decisiones de diseño
1. **Rostro:** se usaron los *blendshapes* del Face Landmarker para medir el ceño fruncido y la sonrisa, y se dibujaron efectos anime (vena de enojo, ojos de estrella) en la posición de la cabeza.
2. **Calibración:** como cada cara relajada es distinta, se agregó **Calibrar Neutral** y deslizadores de sensibilidad, para que el efecto no se active solo.
3. **Manos con música:** contar los dedos levantados y asignar una nota de la escala (DO a SOL), para que el gesto se escuche.
4. **Cuerpo completo:** se sumó el Pose Landmarker para reconocer posturas cuando la persona se aleja.
5. **Pruebas sin cámara:** botones **Probar Enojo** y **Probar Estrellas** para revisar los efectos aunque la detección falle por la luz.
6. **Privacidad:** todo se procesa en el navegador y el video no sale del computador.

![Portada](portada.jpg)

## Instalación local
La cámara exige HTTPS o `localhost`. Descarga el repositorio y ejecuta:
```bash
python -m http.server 8000
```
Luego abre http://localhost:8000 en Chrome o Edge.

---

## Contenido del repositorio
```
index.html    la aplicación completa (HTML, estilos y lógica)
portada.jpg   imagen de portada
```
