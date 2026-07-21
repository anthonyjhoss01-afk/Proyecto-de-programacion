# EnergíaRígida — Laboratorio virtual

Aplicación interactiva para estudiar la energía en cuerpos rígidos, sus transformaciones y aplicaciones en ingeniería agrícola.

## Ejecutar en Visual Studio Code (Windows)

1. Abre esta carpeta con **Visual Studio Code**.
2. Presiona `Ctrl + Shift + P` y selecciona **Tasks: Run Task**.
3. Elige **EnergiaRígida: iniciar presentación**.

La aplicación se abrirá automáticamente en `http://127.0.0.1:5173`.

Estas tareas usan `npm.cmd`, por lo que evitan el bloqueo habitual de PowerShell sobre `npm.ps1`.

Si abres el proyecto por primera vez o cambias de equipo, ejecuta primero la tarea **EnergiaRígida: instalar dependencias**.

## Comandos equivalentes en la terminal integrada

```powershell
npm.cmd install
npm.cmd run dev -- --open
```

Para comprobar que la entrega está lista:

```powershell
npm.cmd run build
```

## Contenido de la presentación

- Fundamento teórico y fórmulas de energía cinética, potencial y mecánica.
- Calculadora interactiva con gráfica de transformación energética.
- Simulador 3D con disco, rotor, elevador de cangilones y volante de inercia.
- Problema guiado de rodadura sin deslizamiento.
- Aplicaciones agrícolas, metodología de tesis y autoevaluación.

## Guion breve para exponer

1. En **Inicio**, presenta el objetivo del laboratorio virtual.
2. En **Conceptos y teoría**, explica las ecuaciones fundamentales.
3. En **Calculadora**, cambia un valor y muestra cómo se actualiza la energía total.
4. En **Simulador 3D**, demuestra un escenario y relaciona los resultados con la aplicación agrícola.
5. Cierra con **Aplicaciones agrícolas** o con la **Evaluación**.
