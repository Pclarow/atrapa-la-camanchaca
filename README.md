# Atrapa la Camanchaca

**Proyecto final · Unidad 3: Interfaces Gráficas**  
Taller de Diseño de Interfaces · Universidad Adolfo Ibáñez · 2026 · Prof. Jorge Forero  
**Autor:** Pedro Claro  
**Concurso:** Chile Re-Descubre (Congreso Futuro · ACHIPEC · CRTIC)  
**Hito elegido:** Atrapanieblas — *Hecho en Chile. 50 ideas, descubrimientos e innovaciones*

▶️ **Probar en línea:** https://pclarow.github.io/atrapa-la-camanchaca/  
🎬 **Cápsula audiovisual:** https://youtu.be/foksx6VJ_vg  
📊 **Presentación:** https://pclarow.github.io/atrapa-la-camanchaca/presentacion.html (flechas o clic para avanzar, F para pantalla completa)  
📁 **Portafolio:** https://pclarow.github.io/Portafolio-Pedro-Claro/

[![Video de Atrapa la Camanchaca](https://img.youtube.com/vi/foksx6VJ_vg/hqdefault.jpg)](https://youtu.be/foksx6VJ_vg)

---

## Descripción conceptual

En el desierto de Atacama casi no llueve, pero desde el mar llega la **camanchaca**: una niebla espesa hecha de millones de gotitas de agua. En los años 60, frente a la sequía de Antofagasta, el físico chileno **Carlos Espinosa Arancibia** ideó una malla vertical capaz de interceptar esa niebla y convertirla en agua: el **atrapanieblas**. Espinosa donó su patente a la UNESCO para que cualquiera pudiera usarla, y en 1992 el pueblo de pescadores de **Chungungo** (Región de Coquimbo) pasó del camión aljibe a tener agua de niebla en cada casa.

En esta experiencia **la mano del visitante es la malla**. Al levantarla frente a la cámara, atrapa la niebla que viene del mar; cada gota cae a la canaleta y llena el estanque de Chungungo. A medida que sube el agua, aparece el relato del invento, hasta llegar a los 15.000 litros diarios que recibía el pueblo.

**Público / contexto:** visitantes de una muestra de divulgación como Congreso Futuro, jóvenes y familias. Se juega en menos de un minuto, sin instrucciones largas.

## Objetivos

- Contar un hito de la ciencia chilena (el atrapanieblas) con una interacción, no solo con texto.
- Usar la visión por computador para que el cuerpo del visitante sea la interfaz.
- Mostrar el relato por partes, a medida que el usuario logra algo (llenar el estanque).
- Funcionar en cualquier computador con cámara, desde el navegador y sin instalar nada.

## Instrucciones de uso

1. Abrir la página en **Google Chrome** (computador con cámara).
2. Presionar **Comenzar** y aceptar el permiso de cámara.
3. Levantar la **mano abierta** frente a la cámara: la malla sigue la palma.
4. Moverla hacia la niebla para atraparla y llenar el estanque.
5. Acercar la mano a la cámara hace la malla más grande.
6. Al llenar el estanque aparece tu tiempo y tu récord; presionar **Jugar de nuevo** (o la tecla **R**) para volver a empezar.

Sin cámara, la malla se mueve con el mouse.

## Tecnologías

- **MediaPipe Hand Landmarker** (`@mediapipe/tasks-vision`): detección de 21 puntos de la mano en tiempo real; el centro de la palma controla la malla.
- **Canvas 2D**: escena, niebla, gotas y estanque.
- **Web Audio API**: viento generado y sonido de cada gota.
- HTML, CSS y JavaScript, sin servidor. Publicado con **GitHub Pages**.

## Cómo funciona

```mermaid
flowchart LR
  C["Cámara"] --> M["MediaPipe: centro de la palma y tamaño de la mano"]
  M --> N["Malla: sigue la palma, crece si acercas la mano"]
  F["Niebla que viene del mar"] --> N
  N -->|"niebla atrapada"| G["Gotas: resbalan, canaleta y manguera"]
  G --> E["Estanque de Chungungo +20 L"]
  E --> R["Relato en 5 partes y casas que se iluminan"]
  E -->|"15.000 L"| T["Tarjeta final: tiempo y récord"]
```

## Proceso e iteraciones

1. **Elección del hito:** el atrapanieblas, del libro *Hecho en Chile*; un invento simple (una malla) que se puede imitar con la mano.
2. **Concepto:** "tu mano es la malla"; la acción del usuario es la misma que hace el invento.
3. **Prototipo con mouse:** escena en Canvas con niebla, malla y estanque, antes de sumar la cámara.
4. **Integración de MediaPipe:** la malla pasa a seguir el centro de la palma (promedio de la muñeca y los nudillos).
5. **Relato por etapas:** el texto aparece en 5 partes según los litros, para que no se lea todo de golpe.
6. **Versión 1:** [versiones/v1.html](https://pclarow.github.io/atrapa-la-camanchaca/versiones/v1.html). Al probarla, las gotas viajaban directo al estanque, el final era solo un texto y la malla tenía siempre el mismo tamaño.
7. **Versión 2 (actual):** la malla crece al acercar la mano; las gotas resbalan, corren por la canaleta y bajan por una manguera; se iluminan 6 casas de Chungungo; se agregaron cronómetro, récord y tarjeta final, y un respaldo a CPU si la tarjeta de video falla.
8. **Ajuste de ritmo:** con +30 L por gota se llenaba en ~23 s y no alcanzaba a leerse el relato; se bajó a +20 L (~35 s).
9. **Cápsula audiovisual:** grabación de pantalla editada en 16:9, con portada, textos explicativos y cierre.

Historial de cambios: https://github.com/Pclarow/atrapa-la-camanchaca/commits/main

## Datos y fuentes del relato

- Carlos Espinosa Arancibia ideó los atrapanieblas en los años 60 en Antofagasta y donó su patente a la UNESCO.
- Un metro cuadrado de malla capta entre 3 y 10 litros diarios en proyectos operativos.
- Chungungo (El Tofo, Región de Coquimbo): desde 1992, agua de niebla en las casas; promedio cercano a 15.000 litros diarios.

Fuentes: FAO; Centro del Desierto de Atacama UC (*Agua de Niebla*); El Desconcierto; Portal Frutícola; tesis UNAM sobre colectores de niebla.

## Archivos

```
atrapa-la-camanchaca/
├── README.md
├── index.html          experiencia (versión 2)
├── presentacion.html   presentación de 4 láminas
└── versiones/v1.html   primera versión, como registro del proceso
```

## Ejercicios de la unidad

- Módulo 01 · MediaPipe: https://github.com/Pclarow/mediapipe-manos
- Módulo 02 · Realidad aumentada: https://github.com/Pclarow/realidad-aumentada
- Módulo 03 · A-Frame: https://github.com/Pclarow/aframe-cielo
