# 🎓 Aprende con Combat / Learn with Combat

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Combat** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo demostrar que una batalla con azar fue justa?

## Paso 1: Hacer repetible el azar

Mersenne Twister produce la misma secuencia con la misma semilla. Una batalla se puede reproducir golpe a golpe.

> **Aprendizaje clave:** lo aleatorio también se prueba, si controlas de dónde sale.

## Paso 2: Guardar antes de avisar

Primero se persiste la nueva versión de la batalla y luego se envía el evento. Nadie ve algo que no ocurrió.

> **Aprendizaje clave:** el orden entre escribir y avisar decide si tus usuarios ven la verdad.

## Paso 3: Aceptar un resultado que no gusta

La red neuronal perdió contra el azar. El umbral se quedó donde estaba y el modelo no entró.

> **Aprendizaje clave:** una evaluación solo vale si estás dispuesto a perderla.

## 🧪 Ejercicios

1. Ejecuta dos veces una prueba con la misma semilla y compara la secuencia.
2. Lee la tabla de resultados y explica por qué las reglas pierden contra el azar.
3. Dibuja qué ocurre si el jugador envía el mismo `commandId` dos veces.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Combat** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you prove that a battle with randomness was fair?

## Step 1: Make randomness repeatable

Mersenne Twister gives the same sequence for the same seed. A battle can be replayed hit by hit.

> **Key takeaway:** random behavior can be tested if you control its source.

## Step 2: Store before you tell

The new battle version is saved first and the event is sent after. Nobody sees something that did not happen.

> **Key takeaway:** the order between writing and telling decides whether users see the truth.

## Step 3: Accept a result you do not like

The neural network lost to random play. The threshold stayed and the model did not go in.

> **Key takeaway:** an evaluation is only worth something if you are willing to lose it.

## 🧪 Exercises

1. Run a test twice with the same seed and compare the sequence.
2. Read the results table and explain why the rules lose to random play.
3. Draw what happens when a player sends the same `commandId` twice.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
