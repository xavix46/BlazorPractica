# Comunicación entre componentes en Blazor

## Descripción

La actividad consiste en implementar un panel de energía de una mascota mediante la comunicación entre un componente padre y un componente hijo en Blazor, utilizando `[Parameter]` y `EventCallback<int>`.

## Funcionamiento

- La mascota inicia con 5 puntos de energía.
- Cada vez que se presiona el botón Jugar, la energía disminuye en 1.
- Cuando la energía llega a 0, se muestra un mensaje indicando que la mascota está agotada.
- La energía no puede tomar valores negativos.

## Preguntas de cierre

**1. ¿Qué componente administra la variable energia? ¿Por qué el hijo no la modifica directamente?**

El componente padre `Mascota.razor` administra la variable `energia`. El hijo no la modifica directamente porque su función es mostrar el valor recibido y notificar al padre cuando se presiona el botón Jugar.

**2. ¿Por qué en el padre se escribe AlJugar="RestarEnergia" y no AlJugar="RestarEnergia()"?**

Porque se necesita pasar la referencia del método para que se ejecute cuando el hijo notifique el evento. Si se colocaran los paréntesis, se estaría intentando ejecutar el método directamente.

**3. ¿Qué tipo de dato viaja del hijo al padre en este ejercicio? ¿Dónde se declara ese tipo?**

Viaja un dato de tipo entero (`int`), que representa la cantidad de energía que se debe restar. Este tipo se declara mediante `EventCallback<int>` en el componente `MascotaPanel.razor`.

**4. Si quisieras que el botón Jugar restara 2 de energía en lugar de 1, ¿qué cambiarías y en qué archivo?**

En el archivo `MascotaPanel.razor`, dentro del método `NotificarJuego()`, cambiaría `AlJugar.InvokeAsync(1)` por `AlJugar.InvokeAsync(2)`. No sería necesario modificar el componente padre, ya que su método recibe la cantidad que debe restar.