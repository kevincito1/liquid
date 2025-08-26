# 📖 Lección 3: Operadores y Comparaciones

## 🎯 Objetivos de esta lección
- Entender los operadores de comparación en Liquid
- Aprender operadores lógicos (AND, OR, NOT)
- Conocer las expresiones booleanas
- Practicar validaciones de datos

## 🔍 Operadores de Comparación

Liquid proporciona varios operadores para comparar valores:

### Operadores Básicos

| Operador | Descripción | Ejemplo |
|----------|-------------|---------|
| `==` | Igual a | `{% if edad == 18 %}` |
| `!=` | Diferente de | `{% if nombre != "Juan" %}` |
| `>` | Mayor que | `{% if precio > 100 %}` |
| `<` | Menor que | `{% if stock < 10 %}` |
| `>=` | Mayor o igual que | `{% if edad >= 18 %}` |
| `<=` | Menor o igual que | `{% if precio <= 50 %}` |

### Operadores de Contenido

| Operador | Descripción | Ejemplo |
|----------|-------------|---------|
| `contains` | Contiene | `{% if tags contains "oferta" %}` |
| `empty` | Está vacío | `{% if lista empty %}` |

## 📝 Ejemplos de Comparaciones

### Ejemplo 1: Comparaciones básicas
```liquid
{% assign edad = 25 %}
{% assign precio = 150 %}
{% assign nombre = "María" %}

{% if edad >= 18 %}
  <p>Eres mayor de edad</p>
{% endif %}

{% if precio > 100 %}
  <p>Producto premium</p>
{% endif %}

{% if nombre == "María" %}
  <p>¡Hola María!</p>
{% endif %}
```

### Ejemplo 2: Comparaciones con strings
```liquid
{% assign categoria = "Electrónicos" %}
{% assign tags = "oferta,descuento,limitado" %}

{% if categoria == "Electrónicos" %}
  <p>Producto de tecnología</p>
{% endif %}

{% if tags contains "oferta" %}
  <p>¡Este producto está en oferta!</p>
{% endif %}
```

## 🔗 Operadores Lógicos

### AND (&&)
```liquid
{% assign edad = 25 %}
{% assign tiene_licencia = true %}

{% if edad >= 18 and tiene_licencia %}
  <p>Puedes conducir</p>
{% endif %}
```

### OR (||)
```liquid
{% assign es_vip = true %}
{% assign es_empleado = false %}

{% if es_vip or es_empleado %}
  <p>Tienes descuento especial</p>
{% endif %}
```

### NOT (!)
```liquid
{% assign stock = 0 %}

{% unless stock > 0 %}
  <p>Producto agotado</p>
{% endunless %}

<!-- Equivale a: -->
{% if stock <= 0 %}
  <p>Producto agotado</p>
{% endif %}
```

## 🎯 Expresiones Booleanas Complejas

### Ejemplo 1: Validación de usuario
```liquid
{% assign edad = 22 %}
{% assign es_miembro = true %}
{% assign tiene_credito = false %}

{% if edad >= 18 and es_miembro and tiene_credito %}
  <p>Puedes comprar a crédito</p>
{% elsif edad >= 18 and es_miembro %}
  <p>Puedes comprar, pero no a crédito</p>
{% else %}
  <p>No cumples los requisitos</p>
{% endif %}
```

### Ejemplo 2: Sistema de descuentos
```liquid
{% assign precio = 200 %}
{% assign es_vip = true %}
{% assign es_primera_compra = false %}

{% if precio >= 100 and es_vip %}
  <p>Descuento VIP: 20%</p>
{% elsif precio >= 50 or es_primera_compra %}
  <p>Descuento estándar: 10%</p>
{% else %}
  <p>Sin descuento</p>
{% endif %}
```

## 🧪 Validaciones Prácticas

### Validación de formulario
```liquid
{% assign email = "usuario@email.com" %}
{% assign password = "123456" %}
{% assign confirm_password = "123456" %}

{% if email contains "@" and password != "" and password == confirm_password %}
  <p class="success">✅ Formulario válido</p>
{% else %}
  <p class="error">❌ Hay errores en el formulario</p>
  
  {% unless email contains "@" %}
    <p>Email inválido</p>
  {% endunless %}
  
  {% if password == "" %}
    <p>Contraseña requerida</p>
  {% endif %}
  
  {% if password != confirm_password %}
    <p>Las contraseñas no coinciden</p>
  {% endif %}
{% endif %}
```

### Validación de producto
```liquid
{% assign producto = "Laptop" %}
{% assign precio = 800 %}
{% assign stock = 5 %}
{% assign categoria = "Electrónicos" %}

<div class="validacion-producto">
  {% if producto != "" and precio > 0 and stock > 0 %}
    <h3>✅ Producto válido para venta</h3>
    <p>Nombre: {{ producto }}</p>
    <p>Precio: €{{ precio }}</p>
    <p>Stock: {{ stock }} unidades</p>
    
    {% if categoria == "Electrónicos" and precio > 500 %}
      <p>🔌 Producto electrónico premium</p>
    {% endif %}
    
  {% else %}
    <h3>❌ Producto no válido</h3>
    {% if producto == "" %}
      <p>Nombre de producto requerido</p>
    {% endif %}
    {% if precio <= 0 %}
      <p>Precio debe ser mayor a 0</p>
    {% endif %}
    {% if stock <= 0 %}
      <p>Stock insuficiente</p>
    {% endif %}
  {% endif %}
</div>
```

## 🧪 Práctica Inmediata

### Ejercicio 3: Sistema de calificaciones
Crea un sistema que evalúe calificaciones y muestre mensajes apropiados:

```liquid
{% assign calificacion = 85 %}
{% assign asistencia = 90 %}
{% assign entregas = 8 %}
{% assign total_entregas = 10 %}

<div class="evaluacion">
  <h2>Evaluación del Estudiante</h2>
  
  <!-- Calificación -->
  {% if calificacion >= 90 %}
    <p class="excelente">🏆 Excelente ({{ calificacion }}/100)</p>
  {% elsif calificacion >= 80 %}
    <p class="muy-bueno">⭐ Muy bueno ({{ calificacion }}/100)</p>
  {% elsif calificacion >= 70 %}
    <p class="bueno">👍 Bueno ({{ calificacion }}/100)</p>
  {% elsif calificacion >= 60 %}
    <p class="suficiente">✅ Suficiente ({{ calificacion }}/100)</p>
  {% else %}
    <p class="insuficiente">❌ Insuficiente ({{ calificacion }}/100)</p>
  {% endif %}
  
  <!-- Asistencia -->
  {% if asistencia >= 80 %}
    <p class="asistencia-buena">📚 Buena asistencia ({{ asistencia }}%)</p>
  {% else %}
    <p class="asistencia-baja">⚠️ Asistencia baja ({{ asistencia }}%)</p>
  {% endif %}
  
  <!-- Entregas -->
  {% assign porcentaje_entregas = entregas | times: 100 | divided_by: total_entregas %}
  {% if porcentaje_entregas >= 80 %}
    <p class="entregas-completas">📝 Entregas completas ({{ entregas }}/{{ total_entregas }})</p>
  {% else %}
    <p class="entregas-incompletas">📋 Entregas incompletas ({{ entregas }}/{{ total_entregas }})</p>
  {% endif %}
  
  <!-- Recomendación final -->
  {% if calificacion >= 80 and asistencia >= 80 and porcentaje_entregas >= 80 %}
    <p class="recomendacion-excelente">🎉 ¡Excelente rendimiento! Continúa así.</p>
  {% elsif calificacion >= 70 and asistencia >= 70 %}
    <p class="recomendacion-buena">👍 Buen trabajo, pero puedes mejorar.</p>
  {% else %}
    <p class="recomendacion-mejorar">📚 Necesitas mejorar en varios aspectos.</p>
  {% endif %}
</div>
```

## 📋 Resumen de la Lección

✅ **Aprendiste:**
- Operadores de comparación básicos (==, !=, >, <, >=, <=)
- Operadores de contenido (contains, empty)
- Operadores lógicos (and, or, not/unless)
- Cómo crear expresiones booleanas complejas
- Validaciones prácticas de datos

## 🎯 Preguntas de Repaso

1. ¿Cuál es la diferencia entre `==` y `!=`?
2. ¿Para qué se usa el operador `contains`?
3. ¿Cómo se combinan múltiples condiciones con `and`?
4. ¿Cuál es la diferencia entre `if` y `unless`?
5. ¿Cómo validarías que un email contiene "@"?

## ➡️ Siguiente Lección

En la **Lección 4** aprenderemos sobre:
- Estructuras condicionales (if/else/elsif)
- Casos complejos de validación
- Mejores prácticas para condicionales

---

**¡Excelente! Ya dominas los operadores y comparaciones en Liquid. 🎯**
