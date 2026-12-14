# Ejecución del proyecto

Abrir el proyecto con `LanzarConSimulador.bat`, cargar el nivel `L_Practica3VR` y seleccionar **Play → VR Preview** para probar el minijuego. La pista se encuentra dentro de la sala principal.

# Controles configurados

| Acción | Teclado en Meta XR Simulator | Controlador virtual |
|---|---|---|
| Desplazamiento                       | W, A, S, D                               | Dispositivo seleccionado               |
| Girar la vista                       | Flechas del teclado                      | Visor seleccionado                     |             
| Cambiar de dispositivo controlado    | `[` y `]`                                | Visor / controlador izquierdo /derecho |
| Subir o bajar la mano                | R / F                                    | Controlador seleccionado               |
| Agarrar y soltar la bola             | Mantener / soltar U                      | Grip del controlador seleccionado      |
| Teletransporte                       | Y (mantener y soltar)                    | Joystick del controlador derecho       |
| Reiniciar los bolos y la bola        | **N**, con `Controller (L)` seleccionado | Botón Y del controlador izquierdo      |

El agarre, el movimiento, el teletransporte y el reinicio se han probado con Meta XR Simulator. No se ha comprobado el funcionamiento con un visor físico. Las asignaciones de teclado pueden consultarse en **Meta XR Simulator → Inputs → Input Bindings**.

# Configuración física

## 1. Bola

- Blueprint: `BP_BolaBolos`.
- Modelo proporcionado: `bowling`.
- Masa: **6,5 kg**.
- Amortiguación lineal: **0,01**.
- Amortiguación angular: **0**.
- Simulación física y gravedad activadas.
- Perfil de colisión: **PhysicsActor**.
- Agarre mediante el componente `GrabComponent` de la plantilla VR.
- Lanzamiento: se calcula la velocidad de desplazamiento de la bola mientras está agarrada y se aplica al soltarla mediante `Set Physics Linear Velocity`, con multiplicador **7**.

## 2. Bolos

- Blueprint: `BP_Bolo`.
- Modelo proporcionado: `bowling_pin_ball`.
- **10 bolos** colocados en triángulo (filas de 1, 2, 3 y 4).
- Masa configurada: **1,5 kg** por bolo.
- Simulación física y gravedad activadas.
- Perfil de colisión: **PhysicsActor**.
- Los bolos reaccionan a los impactos de la bola y pueden derribarse.

## 3. Pista y material físico

- Pista de **600 × 160 × 10 cm**.
- Simulación física desactivada: la pista permanece fija.
- Material físico `PM_PistaBolos`.
- Fricción: **0,15**.
- Restitución: **0**.
- Combinación de fricción: **Min**.

# Puntuación

- El marcador muestra los **bolos derribados de un total de 10** dentro de la escena VR.
- `BP_GestorBolos` actualiza el recuento cada **0,25 segundos**.
- Se considera derribado un bolo cuando su inclinación supera aproximadamente los 45 grados respecto a la vertical (producto escalar menor que **0,7**).
- El widget utilizado es `WBP_Bolos`.

# Mejoras implementadas

1. Lanzamiento VR de la bola con velocidad calculada a partir del movimiento de la mano.
2. Material físico de baja fricción para permitir que la bola recorra la pista.
3. Marcador 3D de bolos derribados, actualizado automáticamente.
4. Reinicio de los diez bolos, la bola y el contador sin salir de la partida. Se activa con el botón Y izquierdo (tecla **N** en el simulador con `Controller (L)` seleccionado).
