# PracticaFinal — Paint para macOS (Cocoa / Objective-C)

Aplicación de dibujo vectorial para macOS, escrita en **Objective-C** sobre **Cocoa / AppKit**.
Permite dibujar líneas, rectángulos y elipses sobre un lienzo con cuadrícula numerada, ya sea
arrastrando el ratón directamente o introduciendo coordenadas exactas desde un panel auxiliar
con tabla de figuras.

Proyecto académico original (diciembre de 2016) — autor: **Juan Pablo Castro Hurtado**.
El bosquejo arquitectónico hecho a mano se conserva en [`Esquema1.jpg`](./Esquema1.jpg).

---

## La analogía: una pizarra blanca con dos operadores

Para entender el diseño sin leer una sola línea de Objective-C, imagina una sala con:

- **Una pizarra blanca** (`VistaLienzo`, una `NSView`): es donde se ve el dibujo.
- **Un rotulador** sobre la pizarra: el ratón. Dibuja a mano alzada.
- **Una laptop con un formulario** (`controladorVentanaAux`, un `NSWindowController` aparte):
  permite añadir / editar / borrar figuras introduciendo coordenadas exactas y eligiendo color.
- **Una libreta compartida** (`_arrayFiguras`, un `NSMutableArray` de `FiguraAbstracta`):
  ambas estaciones leen y escriben en la **misma** libreta — se pasa **por referencia**, no se copia.
- **Un intercomunicador** (`NSNotificationCenter` en el canal `"ETPanelChangeNotification"`):
  nadie habla directamente con la pizarra. Quien modifique la libreta grita por el intercom:
  *"¡oye, redibuja!"* — y un **encargado** (`Controladora`) escucha, decide qué hacer y
  ordena a la pizarra que se repinte (`setNeedsDisplay:YES`).

Esta separación es la idea fuerza del proyecto: **dos productores muy distintos** (ratón sobre
lienzo vs. formulario) **alimentan un solo modelo** y se sincronizan **sin acoplarse**.

---

## Arquitectura

### Vista general (MVC + bus de notificaciones)

```mermaid
flowchart LR
    subgraph V["Vistas (.xib)"]
        VL["VistaLienzo<br/>(NSView, canvas)"]
        VA["controladorVentanaAux.xib<br/>(panel auxiliar)"]
    end

    subgraph C["Controladores"]
        CP["Controladora<br/>(controlador principal)"]
        CA["controladorVentanaAux<br/>(NSWindowController)"]
    end

    subgraph M["Modelo"]
        FA["FiguraAbstracta<br/>tipo · rect · color · bezierPath"]
        AR[("_arrayFiguras<br/>NSMutableArray*")]
    end

    NC{{"NSNotificationCenter<br/>ETPanelChangeNotification"}}

    VL -- "mouseUp: crea figura<br/>(dict 'Informacion')" --> NC
    CA -- "insert / delete / update<br/>(dict 'ACTUALIZACION')" --> NC
    NC -- "handlePanelChange:" --> CP

    CP -- "muta" --> AR
    CA -- "muta directamente<br/>(misma referencia)" --> AR
    AR --> FA

    CP -- "dibujarFiguras: ctx" --> VL
    VL -- "drawRect:<br/>fondo + cuadrícula + figuras" --> VL
    CP -- "abrirpanel: (IBAction)<br/>initWithArrayDatos:" --> CA
```

### Componentes

| Capa | Clase | Responsabilidad |
|---|---|---|
| Modelo | `FiguraAbstracta` | Encapsula una figura: tipo (`"LINEA"` / `"RECTANGULO"` / `"ELIPSE"`), rectángulo, color de relleno, color de borde, `NSBezierPath`. Factory `+crearFiguraWithTipo:…` y método polimórfico `-dibujarFigura:withFigura:withGraphicsContext:` que ramifica por `tipoFigura`. |
| Vista | `VistaLienzo` (NSView) | `drawRect:` pinta fondo gris, cuadrícula 50 px × 60 ticks, etiquetas numéricas, pide al controlador que dibuje las figuras y muestra un *preview* mientras se arrastra el ratón. Convierte eventos (`mouseDown` / `mouseDragged` / `mouseUp`) en una `FiguraAbstracta` nueva y la publica por el bus. |
| Vista | `MainMenu.xib` + `controladorVentanaAux.xib` | UI principal (botón "abrir panel", radios LÍNEA/RECT/ELIPSE) y panel auxiliar (tabla + campos X1/Y1/Param1/Param2 + color wells + botones insertar/eliminar/modificar). |
| Controlador | `Controladora` | Posee `_arrayFiguras`. Se subscribe al canal `"ETPanelChangeNotification"` en `init` y despacha por **clave del diccionario** (`Informacion` → agregar, `Eliminar` → eliminar, `ACTUALIZACION` → refrescar, otro → modificar). Tras cada operación: `setNeedsDisplay:YES`. También maneja el cierre de ventana con confirmación. |
| Controlador | `controladorVentanaAux` | `NSWindowController` que recibe el array de figuras **por referencia** en `initWithArrayDatos:`. Es a la vez *data source* y *delegate* de la `NSTableView`. Inserta/borra/actualiza mutando el array compartido y luego avisa por el bus. |

### Flujo: dibujar arrastrando el ratón

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant VL as VistaLienzo
    participant NC as NSNotificationCenter
    participant CP as Controladora
    participant AR as _arrayFiguras

    U->>VL: mouseDown (primerPunto)
    U->>VL: mouseDragged (puntoActual)
    VL->>VL: setNeedsDisplay → drawRect (preview verde)
    U->>VL: mouseUp
    VL->>VL: crear FiguraAbstracta
    VL->>NC: post "ETPanelChangeNotification"<br/>{ "Informacion": figura }
    NC->>CP: handlePanelChange:
    CP->>AR: addObject:figuraNueva
    CP->>VL: setNeedsDisplay:YES
    VL->>VL: drawRect → pinta todas las figuras
```

### Flujo: editar desde el panel auxiliar

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant CA as controladorVentanaAux
    participant AR as _arrayFiguras<br/>(compartido)
    participant NC as NSNotificationCenter
    participant CP as Controladora
    participant VL as VistaLienzo

    U->>CA: Insertar / Eliminar / Modificar (botón)
    CA->>AR: addObject / removeObjectAtIndex / replace<br/>(misma referencia que Controladora)
    CA->>NC: post "ETPanelChangeNotification"<br/>{ "ACTUALIZACION": ... }
    NC->>CP: handlePanelChange:
    Note over CP: rama "ACTUALIZACION":<br/>el modelo ya está mutado → solo refresca
    CP->>VL: setNeedsDisplay:YES
    VL->>VL: drawRect
```

> **Asimetría intencionada:** desde el lienzo, la mutación la hace **`Controladora`** al recibir
> la notificación. Desde el panel, la mutación la hace **el propio panel** sobre el array compartido
> y la notificación queda como simple *"repaint please"*. Las dos rutas convergen en el mismo
> array y el mismo `setNeedsDisplay:`.

---

## Principios clave

1. **MVC clásico de Cocoa.** Modelo (`FiguraAbstracta`), Vistas (XIBs + `VistaLienzo`),
   Controladores (`Controladora`, `controladorVentanaAux`). Cada XIB tiene su File's Owner
   conectado por outlets a su controlador.
2. **Desacoplamiento por NotificationCenter.** Productores y consumidor se ignoran mutuamente;
   solo comparten el nombre de canal (`"ETPanelChangeNotification"`) y la convención del
   diccionario adjunto. Añadir un cuarto productor no exige tocar a nadie más.
3. **Despacho por clave de diccionario.** Un único canal soporta varios verbos
   (`Informacion`, `Eliminar`, `ACTUALIZACION`, `Modificacion`) inspeccionando las claves
   del `NSDictionary` en `handlePanelChange:`. Es la versión "modesta" de un *command pattern*.
4. **Modelo mutable compartido por referencia.** El `NSMutableArray` se pasa al panel auxiliar
   mediante `initWithArrayDatos:` y ambos controladores mutan el mismo objeto. Cocoa lo permite
   por ser tipo referencia; la responsabilidad de mantenerlo coherente recae en el desarrollador.
5. **Polimorfismo "por etiqueta".** `FiguraAbstracta -dibujarFigura:` ramifica por el string
   `tipoFigura`. Es un *Strategy* informal: con herencia (subclases `Linea`/`Rectangulo`/`Elipse`)
   se eliminarían los `if` — queda como mejora natural.
6. **Render declarativo en `drawRect:`.** El lienzo no acumula estado de píxeles: en cada
   `setNeedsDisplay:` repinta fondo, cuadrícula, etiquetas y figuras desde cero a partir del
   modelo. *Re-rendering* idempotente: si el modelo está bien, la imagen está bien.
7. **Preview en vivo durante el drag.** Durante `mouseDragged`, `drawRect` superpone una figura
   verde calculada al vuelo a partir de `primerPunto` y `puntoActual`; solo en `mouseUp` se
   materializa como `FiguraAbstracta` y entra al modelo.

---

## Estructura del repositorio

```
.
├── Esquema1.jpg                  # bosquejo arquitectónico original (a mano)
├── PracticaFinal.app/            # bundle compilado (binario de demostración)
├── README.md
└── project/
    ├── PracticaFinal.xcodeproj/
    └── PracticaFinal/
        ├── AppDelegate.{h,m}
        ├── Controladora.{h,m}              # controlador principal
        ├── FiguraAbstracta.{h,m}           # modelo + render polimórfico
        ├── VistaLienzo.{h,m}               # NSView canvas + eventos de ratón
        ├── controladorVentanaAux.{h,m,xib} # panel auxiliar (tabla + form)
        ├── Base.lproj/MainMenu.xib         # ventana principal
        ├── Assets.xcassets/
        ├── Info.plist
        └── main.m
```

## Cómo compilar y ejecutar

Requisitos: macOS con Xcode (probado originalmente con Xcode 8, Cocoa / AppKit clásico).

```bash
open project/PracticaFinal.xcodeproj
# ⌘R en Xcode para compilar y lanzar
```

O desde línea de comandos:

```bash
xcodebuild -project project/PracticaFinal.xcodeproj -scheme PracticaFinal -configuration Debug build
```

También se incluye un build precompilado en `PracticaFinal.app/` (puede requerir permitirlo
en *System Settings → Privacy & Security* por no estar firmado con un Developer ID actual).

## Origen e historial

Práctica final de asignatura (2016) alojada originalmente en **Bitbucket** y migrada a
**GitHub** vía un repositorio bare en modo mirror. El bosquejo a mano de la arquitectura
([`Esquema1.jpg`](./Esquema1.jpg)) precede al código y se conserva como documento histórico:
los nombres del esquema (*Controlador Principal*, *Vista Lienzo*, *Vista Panel Auxiliar*,
*Modelo: Figura Abstracta*, *Centro de Notificaciones*) corresponden uno a uno con las clases
del proyecto.
