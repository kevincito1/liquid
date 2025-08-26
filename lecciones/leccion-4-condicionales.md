# 📖 Lección 4: Condicionales (if/else/elsif)

## 🎯 Objetivos de esta lección
- Dominar las estructuras condicionales en Liquid
- Aprender a usar if, else, elsif y unless
- Crear lógica compleja con múltiples condiciones
- Aplicar condicionales en casos prácticos

## 🔀 Estructuras Condicionales Básicas

### 1. Condicional Simple: `if`
```liquid
{% if condicion %}
  <!-- Código que se ejecuta si la condición es verdadera -->
{% endif %}
```

### 2. Condicional con Alternativa: `if/else`
```liquid
{% if condicion %}
  <!-- Código si la condición es verdadera -->
{% else %}
  <!-- Código si la condición es falsa -->
{% endif %}
```

### 3. Condicional Múltiple: `if/elsif/else`
```liquid
{% if condicion1 %}
  <!-- Código si condicion1 es verdadera -->
{% elsif condicion2 %}
  <!-- Código si condicion2 es verdadera -->
{% elsif condicion3 %}
  <!-- Código si condicion3 es verdadera -->
{% else %}
  <!-- Código si ninguna condición es verdadera -->
{% endif %}
```

### 4. Condicional Negativo: `unless`
```liquid
{% unless condicion %}
  <!-- Código que se ejecuta si la condición es FALSA -->
{% endunless %}
```

## 📝 Ejemplos Prácticos

### Ejemplo 1: Sistema de Descuentos
```liquid
{% assign precio = 150 %}
{% assign es_vip = true %}
{% assign es_primera_compra = false %}

<div class="descuentos">
  {% if precio >= 200 and es_vip %}
    <p class="descuento-mayor">🎉 Descuento VIP: 25%</p>
  {% elsif precio >= 100 and es_vip %}
    <p class="descuento-vip">⭐ Descuento VIP: 15%</p>
  {% elsif es_primera_compra %}
    <p class="descuento-primera">🎁 Descuento primera compra: 10%</p>
  {% elsif precio >= 50 %}
    <p class="descuento-estandar">💰 Descuento estándar: 5%</p>
  {% else %}
    <p class="sin-descuento">Sin descuento disponible</p>
  {% endif %}
</div>
```

### Ejemplo 2: Validación de Usuario
```liquid
{% assign edad = 22 %}
{% assign tiene_licencia = true %}
{% assign es_empleado = false %}

<div class="validacion-usuario">
  {% if edad >= 18 and tiene_licencia %}
    <p class="acceso-completo">✅ Acceso completo permitido</p>
  {% elsif edad >= 18 %}
    <p class="acceso-parcial">⚠️ Acceso parcial - Sin licencia</p>
  {% elsif edad >= 16 and es_empleado %}
    <p class="acceso-empleado">👷 Acceso de empleado</p>
  {% else %}
    <p class="acceso-denegado">❌ Acceso denegado - Menor de edad</p>
  {% endif %}
</div>
```

### Ejemplo 3: Sistema de Notificaciones
```liquid
{% assign mensajes = 5 %}
{% assign es_urgente = true %}
{% assign es_vip = false %}

<div class="notificaciones">
  {% if mensajes > 10 %}
    <p class="muchos-mensajes">📧 Tienes muchos mensajes ({{ mensajes }})</p>
  {% elsif mensajes > 5 %}
    <p class="mensajes-moderados">📨 Tienes algunos mensajes ({{ mensajes }})</p>
  {% elsif mensajes > 0 %}
    <p class="pocos-mensajes">📩 Tienes {{ mensajes }} mensaje(s)</p>
  {% else %}
    <p class="sin-mensajes">📭 No tienes mensajes nuevos</p>
  {% endif %}
  
  {% if es_urgente %}
    <p class="urgente">🚨 Mensaje urgente</p>
  {% endif %}
  
  {% unless es_vip %}
    <p class="upgrade">💎 Considera actualizar a VIP</p>
  {% endunless %}
</div>
```

## 🎯 Casos de Uso Avanzados

### Caso 1: Validación de Formulario Compleja
```liquid
{% assign nombre = "Juan" %}
{% assign email = "juan@email.com" %}
{% assign telefono = "123456789" %}
{% assign mensaje = "Hola" %}

<div class="validacion-formulario">
  {% if nombre != "" and email contains "@" and telefono != "" and mensaje != "" %}
    {% if mensaje.size >= 10 %}
      <p class="formulario-valido">✅ Formulario válido - Enviando...</p>
    {% else %}
      <p class="mensaje-corto">⚠️ El mensaje debe tener al menos 10 caracteres</p>
    {% endif %}
  {% else %}
    <p class="formulario-incompleto">❌ Formulario incompleto</p>
    
    {% if nombre == "" %}
      <p class="error">- Nombre requerido</p>
    {% endif %}
    
    {% unless email contains "@" %}
      <p class="error">- Email inválido</p>
    {% endunless %}
    
    {% if telefono == "" %}
      <p class="error">- Teléfono requerido</p>
    {% endif %}
    
    {% if mensaje == "" %}
      <p class="error">- Mensaje requerido</p>
    {% endif %}
  {% endif %}
</div>
```

### Caso 2: Sistema de Inventario Inteligente
```liquid
{% assign producto = "Laptop" %}
{% assign stock = 3 %}
{% assign stock_minimo = 5 %}
{% assign precio = 800 %}
{% assign categoria = "Electrónicos" %}

<div class="inventario">
  <h3>{{ producto }}</h3>
  
  {% if stock == 0 %}
    <p class="agotado">❌ Producto agotado</p>
  {% elsif stock <= stock_minimo %}
    <p class="stock-critico">⚠️ Stock crítico - Solo {{ stock }} unidades</p>
  {% elsif stock <= stock_minimo + 5 %}
    <p class="stock-bajo">📉 Stock bajo - {{ stock }} unidades</p>
  {% else %}
    <p class="stock-normal">✅ Stock normal - {{ stock }} unidades</p>
  {% endif %}
  
  {% if categoria == "Electrónicos" and precio > 500 %}
    <p class="producto-premium">🔌 Producto electrónico premium</p>
  {% endif %}
  
  {% unless stock > 0 %}
    <p class="no-disponible">🚫 No disponible para compra</p>
  {% endunless %}
</div>
```

### Caso 3: Sistema de Calificaciones
```liquid
{% assign calificacion = 85 %}
{% assign asistencia = 90 %}
{% assign entregas = 8 %}
{% assign total_entregas = 10 %}

<div class="calificaciones">
  <h3>Evaluación del Estudiante</h3>
  
  <!-- Calificación principal -->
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

## 🧪 Práctica Inmediata

### Ejercicio 4: Sistema de Reservas de Hotel
Crea un sistema que valide reservas de hotel con múltiples condiciones:

```liquid
{% assign habitacion = "Suite" %}
{% assign noches = 3 %}
{% assign personas = 2 %}
{% assign es_cliente_frecuente = true %}
{% assign temporada_alta = false %}

<div class="reserva-hotel">
  <h3>Reserva de Hotel</h3>
  
  <!-- Validación de habitación -->
  {% if habitacion == "Suite" %}
    {% if personas <= 4 %}
      <p class="suite-disponible">🏨 Suite disponible para {{ personas }} personas</p>
    {% else %}
      <p class="suite-incompatible">❌ Suite no compatible con {{ personas }} personas</p>
    {% endif %}
  {% elsif habitacion == "Doble" %}
    {% if personas <= 2 %}
      <p class="doble-disponible">🛏️ Habitación doble disponible</p>
    {% else %}
      <p class="doble-incompatible">❌ Habitación doble no compatible</p>
    {% endif %}
  {% else %}
    <p class="habitacion-estandar">🛌 Habitación estándar disponible</p>
  {% endif %}
  
  <!-- Cálculo de precio -->
  {% if habitacion == "Suite" %}
    {% assign precio_base = 200 %}
  {% elsif habitacion == "Doble" %}
    {% assign precio_base = 120 %}
  {% else %}
    {% assign precio_base = 80 %}
  {% endif %}
  
  {% assign precio_total = precio_base | times: noches %}
  
  <!-- Descuentos -->
  {% if es_cliente_frecuente %}
    {% assign descuento = precio_total | times: 10 | divided_by: 100 %}
    {% assign precio_final = precio_total | minus: descuento %}
    <p class="descuento-frecuente">💎 Descuento cliente frecuente: -€{{ descuento }}</p>
  {% else %}
    {% assign precio_final = precio_total %}
  {% endif %}
  
  <!-- Temporada alta -->
  {% if temporada_alta %}
    {% assign recargo = precio_final | times: 20 | divided_by: 100 %}
    {% assign precio_final = precio_final | plus: recargo %}
    <p class="recargo-temporada">📈 Recargo temporada alta: +€{{ recargo }}</p>
  {% endif %}
  
  <!-- Resumen final -->
  <div class="resumen">
    <h4>Resumen de la reserva:</h4>
    <p><strong>Habitación:</strong> {{ habitacion }}</p>
    <p><strong>Noches:</strong> {{ noches }}</p>
    <p><strong>Personas:</strong> {{ personas }}</p>
    <p><strong>Precio total:</strong> €{{ precio_final }}</p>
    
    {% if precio_final > 500 %}
      <p class="reserva-premium">🌟 Reserva premium</p>
    {% elsif precio_final > 200 %}
      <p class="reserva-estandar">⭐ Reserva estándar</p>
    {% else %}
      <p class="reserva-economica">💰 Reserva económica</p>
    {% endif %}
  </div>
</div>
```

## 📋 Resumen de la Lección

✅ **Aprendiste:**
- Estructuras condicionales básicas (if, else, elsif)
- Uso del condicional negativo (unless)
- Cómo crear lógica compleja con múltiples condiciones
- Validaciones avanzadas de formularios
- Sistemas de calificaciones y inventario
- Casos prácticos de uso real

## 🎯 Preguntas de Repaso

1. ¿Cuál es la diferencia entre `if` y `unless`?
2. ¿Cuándo usarías `elsif` en lugar de múltiples `if`?
3. ¿Cómo anidas condicionales en Liquid?
4. ¿Cuál es la sintaxis correcta para múltiples condiciones?
5. ¿Cómo validarías un formulario completo con condicionales?

## ➡️ Siguiente Lección

En la **Lección 5** aprenderemos sobre:
- Bucles (for, cycle)
- Iteración sobre arrays y objetos
- Filtros básicos
- Manipulación de datos en bucles

---

**¡Excelente! Ya dominas las estructuras condicionales en Liquid. 🎯**
