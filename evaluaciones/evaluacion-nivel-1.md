# 📊 Evaluación Nivel 1: Fundamentos Básicos

## 🎯 Instrucciones
- **Tiempo límite**: 30 minutos
- **Puntuación total**: 100 puntos
- **Aprobado**: 70 puntos o más
- Lee cada pregunta cuidadosamente antes de responder

---

## 📝 Pregunta 1: Sintaxis Básica (15 puntos)

### Enunciado:
¿Cuál es la sintaxis correcta para mostrar el valor de una variable llamada `nombre` en Liquid?

**Opciones:**
- A) `{{ nombre }}`
- B) `{% nombre %}`
- C) `{{ nombre }}`
- D) `{% assign nombre %}`

**Respuesta correcta:** A

### Explicación:
Los delimitadores `{{ }}` se usan para mostrar/emitir valores, mientras que `{% %}` se usan para lógica y control de flujo.

---

## 📝 Pregunta 2: Asignación de Variables (15 puntos)

### Enunciado:
¿Cuál es la forma correcta de asignar el valor "Juan" a una variable llamada `usuario`?

**Opciones:**
- A) `{{ usuario = "Juan" }}`
- B) `{% assign usuario = "Juan" %}`
- C) `{% usuario = "Juan" %}`
- D) `{{ assign usuario = "Juan" }}`

**Respuesta correcta:** B

### Explicación:
La asignación de variables en Liquid se hace con `{% assign %}` seguido del nombre de la variable, el signo igual y el valor.

---

## 📝 Pregunta 3: Operadores de Comparación (20 puntos)

### Enunciado:
Completa el código para validar si una persona es mayor de edad:

```liquid
{% assign edad = 25 %}
{% if edad ___ 18 %}
  <p>Eres mayor de edad</p>
{% endif %}
```

**Opciones:**
- A) `==`
- B) `>=`
- C) `>`
- D) `<=`

**Respuesta correcta:** B

### Explicación:
Para validar "mayor de edad" necesitamos incluir también los 18 años, por lo que usamos `>=` (mayor o igual que).

---

## 📝 Pregunta 4: Operadores Lógicos (20 puntos)

### Enunciado:
¿Cuál es la sintaxis correcta para verificar que un usuario es VIP Y tiene más de 1000 puntos?

**Opciones:**
- A) `{% if es_vip && puntos > 1000 %}`
- B) `{% if es_vip and puntos > 1000 %}`
- C) `{% if es_vip & puntos > 1000 %}`
- D) `{% if es_vip || puntos > 1000 %}`

**Respuesta correcta:** B

### Explicación:
En Liquid, el operador lógico AND se escribe como `and`, no como `&&` como en otros lenguajes.

---

## 📝 Pregunta 5: Validación de Strings (15 puntos)

### Enunciado:
¿Cómo verificarías que un email contiene el símbolo "@"?

**Opciones:**
- A) `{% if email == "@" %}`
- B) `{% if email contains "@" %}`
- C) `{% if email has "@" %}`
- D) `{% if email includes "@" %}`

**Respuesta correcta:** B

### Explicación:
El operador `contains` verifica si una cadena contiene un substring específico.

---

## 📝 Pregunta 6: Código Completo (15 puntos)

### Enunciado:
Completa el siguiente código para crear un sistema de descuentos:

```liquid
{% assign precio = 100 %}
{% assign es_cliente_frecuente = true %}

{% if precio >= 50 ___ es_cliente_frecuente %}
  <p>Descuento aplicado: 10%</p>
  {% assign precio_final = precio | ___ 10 | divided_by: 100 %}
{% else %}
  <p>Sin descuento</p>
  {% assign precio_final = precio %}
{% endif %}

<p>Precio final: €{{ precio_final }}</p>
```

**Completa los espacios en blanco:**
1. Primer espacio: `and` o `or`
2. Segundo espacio: `minus` o `times`

**Respuesta correcta:** 
1. `and` (para aplicar descuento solo si cumple ambas condiciones)
2. `times` (para calcular el 10% del precio)

---

## 🎯 Respuestas y Explicaciones

### Respuestas correctas:
1. **A** - `{{ nombre }}`
2. **B** - `{% assign usuario = "Juan" %}`
3. **B** - `>=`
4. **B** - `{% if es_vip and puntos > 1000 %}`
5. **B** - `{% if email contains "@" %}`
6. **and** y **times**

### Puntuación por pregunta:
- Pregunta 1: 15 puntos
- Pregunta 2: 15 puntos
- Pregunta 3: 20 puntos
- Pregunta 4: 20 puntos
- Pregunta 5: 15 puntos
- Pregunta 6: 15 puntos

---

## 📊 Resultados

### Cálculo de puntuación:
- **90-100 puntos**: 🏆 **Excelente** - Dominas completamente los fundamentos
- **80-89 puntos**: ⭐ **Muy bueno** - Tienes una base sólida
- **70-79 puntos**: 👍 **Bueno** - Puedes continuar al siguiente nivel
- **60-69 puntos**: ⚠️ **Aceptable** - Necesitas repasar algunos conceptos
- **Menos de 60**: 📚 **Necesitas más práctica** - Repasa las lecciones anteriores

---

## 🔍 Análisis de Errores Comunes

### Errores frecuentes en Pregunta 1:
- Confundir `{{ }}` con `{% %}` para mostrar valores
- Usar sintaxis de otros lenguajes

### Errores frecuentes en Pregunta 2:
- Usar `{{ }}` para asignación en lugar de `{% assign %}`
- Olvidar el signo igual

### Errores frecuentes en Pregunta 3:
- Usar `>` en lugar de `>=` para incluir el límite
- Confundir operadores de comparación

### Errores frecuentes en Pregunta 4:
- Usar `&&` en lugar de `and`
- Confundir operadores lógicos con otros lenguajes

### Errores frecuentes en Pregunta 5:
- Usar `==` para verificar contenido
- No conocer el operador `contains`

### Errores frecuentes en Pregunta 6:
- Usar `or` en lugar de `and` para condiciones múltiples
- Confundir filtros matemáticos

---

## 📚 Recomendaciones

### Si obtuviste menos de 70 puntos:
1. **Repasa la Lección 1**: Sintaxis básica y delimitadores
2. **Repasa la Lección 2**: Variables y tipos de datos
3. **Repasa la Lección 3**: Operadores y comparaciones
4. **Completa los ejercicios prácticos** del Nivel 1
5. **Practica con ejemplos simples** antes de continuar

### Si obtuviste 70-89 puntos:
1. **Revisa los conceptos** donde tuviste errores
2. **Practica más** con los ejercicios
3. **Puedes continuar** al siguiente nivel con confianza

### Si obtuviste 90+ puntos:
1. **¡Excelente trabajo!** 🎉
2. **Estás listo** para el Nivel 2
3. **Continúa** con las lecciones avanzadas

---

## ➡️ Próximos Pasos

### Si aprobaste (70+ puntos):
- ✅ Continúa con la **Lección 4**: Condicionales (if/else)
- ✅ Practica con los **Ejercicios del Nivel 2**
- ✅ Prepárate para la **Evaluación del Nivel 2**

### Si no aprobaste (< 70 puntos):
- 📚 Repasa las **Lecciones 1, 2 y 3**
- 🧪 Completa los **Ejercicios del Nivel 1**
- 🔄 Realiza esta evaluación nuevamente

---

**¡Gracias por completar la Evaluación del Nivel 1! 🚀**
