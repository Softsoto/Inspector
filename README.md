<p align="center"><img src="images/banner.png" alt="Inspector" width="100%"></p>

<p align="center">Registra qué le hace un programa a Windows mientras se ejecuta: archivos, registro, procesos y lo que borra. Pensado para revisar instaladores desconocidos en una máquina virtual.</p>

| Ficha técnica | |
|---|---|
| **Autor** | Sebastian Sotomontes |
| **Tipo** | Análisis de programas |
| **Plataforma** | Windows 10 y 11 (64 bits), en máquina virtual |
| **Versión** | 2.0.0 |
| **Estado** | Funcional |
| **Stack** | Rust · egui · Win32 · ETW |
| **Código** | Privado. Esta página es solo una presentación. |

---

## Qué es

Antes de confiar en un instalador conviene saber qué hace. Inspector se abre primero, se elige la carpeta que se va a vigilar y después se ejecuta el programa dudoso. Al terminar queda un informe con todo lo que pasó.

Solo observa y copia: no ejecuta nada por su cuenta. Está hecho para usarse **dentro de una máquina virtual**, nunca en el equipo de trabajo.

<p align="center"><img src="images/panel.png" alt="Inspector: línea de tiempo con copias, registro, procesos, red y papelera" width="100%"></p>

<p align="center"><sub>Captura de la interfaz con eventos de demostración.</sub></p>

## Qué vigila

| Módulo | Qué registra |
|---|---|
| **Archivos** | Copia lo que aparece en la carpeta vigilada, con ruta y huella. Cada versión distinta se guarda aparte. |
| **Papelera** | Rescata lo que el programa borra, con su nombre original. |
| **Registro** | Inicio, servicios, políticas y exclusiones del antivirus: qué valor cambió, de qué a qué. |
| **Procesos** | Cada proceso nuevo con su línea de comandos. |
| **Pantalla** | Capturas cada pocos segundos para seguir el paso a paso. |
| **Reinicios** | Evita que Windows se apague a mitad del análisis. |

## Cómo se usa

1. Crea una máquina virtual y guarda una instantánea.
2. Abre Inspector como administrador y elige la carpeta que vas a vigilar.
3. Pulsa **Iniciar** y ejecuta el programa que quieres revisar.
4. Pulsa **Detener y guardar informe**.

## Cómo funciona por dentro

```mermaid
flowchart LR
  FS["Archivos"] --> EV["Línea de tiempo<br/>de eventos"]
  REG["Registro"] --> EV
  PROC["Procesos · ETW"] --> EV
  PAP["Papelera"] --> EV
  EV --> COP["Copias en<br/>solo lectura"]
  EV --> INF["Informe"]
```

- **Un solo ejecutable**, sin instalación ni dependencias, para que funcione en una máquina virtual recién creada. Si no hay aceleración gráfica, pasa a modo consola.
- **Informe a salvo:** se guarda cada 15 segundos, así que no se pierde si el programa cierra la sesión.

## Límites

Solo ve lo que pasa mientras está abierto, y un proceso que dure milisegundos puede escaparse. No reemplaza a un antivirus.

---

<sub>© 2026 Sebastian Sotomontes. Todos los derechos reservados.</sub>
