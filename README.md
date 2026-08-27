# Práctica 12: Diagramas Secuenciales en Raptor (Área y Perímetro de un Círculo)

Este repositorio contiene la resolución del diagrama de flujo secuencial y la documentación técnica de la **Práctica 12** para calcular el área y perímetro de un círculo a partir de su radio utilizando **Raptor Flowchart Interpreter**[cite: 17, 18].

---

## 📋 Información General

* **Institución:** Instituto Tecnológico Superior de Purísima del Rincón (ITSPR)[cite: 18]
* **Materia:** Fundamentos de programación[cite: 18]
* **Alumno:** Sabas Raúl Hernández[cite: 18]
* **Docente:** ISC Luis Emmanuel Carreón Aranda[cite: 18]
* **Nombre de la Práctica:** T5_Diagramas_Secuenciales_del_Raptor P12: Área y Perímetro de datos (Circunferencia)[cite: 18]

---

## 🎯 Objetivo de la Práctica

Desarrollar un algoritmo secuencial en Raptor que reciba el valor del radio de un círculo, realice los cálculos matemáticos para determinar su área ($A = \pi \cdot r^2$) y su perímetro ($P = 2 \cdot \pi \cdot r$), y muestre los resultados obtenidos en la consola principal[cite: 17, 18].

---

## 📊 Estructura de Variables

| Variable | Tipo de Dato | Descripción |
| :--- | :--- | :--- |
| `radio` | Int / Float | Almacena la medida del radio capturada desde la entrada del usuario[cite: 17, 18]. |
| `area` | Int / Float | Almacena el resultado del área calculada (`3.1416 * radio * radio`)[cite: 17, 18]. |
| `perimetro` | Int / Float | Almacena el resultado del perímetro calculado (`2 * 3.1416 * radio`)[cite: 17, 18]. |

---

## ⚙️ Lógica y Diagrama de Flujo

El flujo secuencial de la práctica consta de los siguientes bloques[cite: 17, 18]:

1. **Inicialización de Variables (Assignment):**
   * `radio := 0`[cite: 17, 18]
   * `area := 0`[cite: 17, 18]
   * `perimetro := 0`[cite: 17, 18]
2. **Entrada de Datos (Input):**
   * Prompt: `"Cual es el radio del circulo"` $\rightarrow$ Almacena en `radio`[cite: 17, 18].
3. **Procesamiento de Datos (Assignment):**
   * Área: `area := 3.1416 * radio * radio`[cite: 17, 18]
   * Perímetro: `perimetro := 2 * 3.1416 * radio`[cite: 17, 18]
4. **Salida de Resultados (Output):**
   * Output: `"El area es" + area + ".El perimetro es" + perimetro`[cite: 17, 18].

---

## 📁 Contenido del Repositorio

* `P1T5_Diagramas_Secuenciales_en_Raptor_T12.pdf`: Reporte técnico en PDF con la documentación formal, imágenes de ejecución y conclusiones[cite: 18].
* `sec12 area y perimetro de datos del circulo.rap`: Diagrama de flujo ejecutable diseñado en Raptor[cite: 17, 18].
* `README.md`: Archivo de documentación en formato Markdown.