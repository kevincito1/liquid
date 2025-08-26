# 🧪 Ejercicios Prácticos - Nivel 1

## 🎯 Objetivos de estos ejercicios
- Practicar la sintaxis básica de Liquid
- Aplicar conceptos de variables y tipos de datos
- Usar operadores y comparaciones
- Crear plantillas dinámicas simples

---

## 📝 Ejercicio 1: Perfil de Usuario

### Descripción
Crea una plantilla que muestre información de un usuario con validaciones básicas.

### Variables de ejemplo:
```liquid
{% assign nombre = "Ana García" %}
{% assign edad = 25 %}
{% assign email = "ana@email.com" %}
{% assign ciudad = "Madrid" %}
{% assign es_vip = true %}
{% assign puntos = 1250 %}
```

### Tarea:
1. Muestra el nombre del usuario
2. Valida si es mayor de edad
3. Verifica si el email es válido (contiene "@")
4. Muestra si es usuario VIP
5. Calcula el nivel del usuario basado en puntos:
   - 0-500: Bronce
   - 501-1000: Plata
   - 1001-1500: Oro
   - 1501+: Diamante

### Código base:
```liquid
<!-- Tu código aquí -->
```

---

## 📝 Ejercicio 2: Calculadora de Precios

### Descripción
Crea una calculadora que calcule el precio final de un producto con impuestos y descuentos.

### Variables de ejemplo:
```liquid
{% assign precio_base = 100 %}
{% assign impuesto = 21 %}
{% assign descuento_porcentaje = 15 %}
{% assign es_cliente_frecuente = true %}
{% assign envio_gratis = false %}
{% assign costo_envio = 5 %}
```

### Tarea:
1. Calcula el precio con descuento
2. Aplica impuestos al precio con descuento
3. Si es cliente frecuente, aplica 5% adicional de descuento
4. Agrega costo de envío si no es gratis
5. Muestra el desglose completo de precios

### Código base:
```liquid
<!-- Tu código aquí -->
```

---

## 📝 Ejercicio 3: Sistema de Inventario

### Descripción
Crea un sistema que valide el estado del inventario de productos.

### Variables de ejemplo:
```liquid
{% assign producto = "Laptop Gaming" %}
{% assign stock = 3 %}
{% assign stock_minimo = 5 %}
{% assign precio = 899.99 %}
{% assign categoria = "Electrónicos" %}
{% assign es_nuevo = true %}
```

### Tarea:
1. Muestra información del producto
2. Valida el nivel de stock:
   - Crítico: < stock mínimo
   - Bajo: entre stock mínimo y stock mínimo + 5
   - Normal: > stock mínimo + 5
3. Aplica etiquetas especiales:
   - "NUEVO" si es nuevo
   - "ÚLTIMAS UNIDADES" si stock < 5
   - "SIN STOCK" si stock = 0
4. Calcula el valor total del inventario

### Código base:
```liquid
<!-- Tu código aquí -->
```

---

## 📝 Ejercicio 4: Formulario de Contacto

### Descripción
Crea un sistema de validación para un formulario de contacto.

### Variables de ejemplo:
```liquid
{% assign nombre = "Carlos" %}
{% assign email = "carlos@email.com" %}
{% assign telefono = "123456789" %}
{% assign mensaje = "Hola, necesito información sobre sus productos." %}
{% assign acepta_newsletter = true %}
```

### Tarea:
1. Valida que todos los campos estén completos
2. Verifica formato de email (contiene "@" y ".")
3. Valida que el teléfono tenga al menos 9 dígitos
4. Verifica que el mensaje tenga al menos 10 caracteres
5. Muestra mensajes de error específicos para cada campo
6. Si todo es válido, muestra mensaje de éxito

### Código base:
```liquid
<!-- Tu código aquí -->
```

---

## 📝 Ejercicio 5: Calendario de Eventos

### Descripción
Crea un sistema que muestre información de eventos con validaciones de fecha.

### Variables de ejemplo:
```liquid
{% assign evento = "Conferencia de Tecnología" %}
{% assign fecha = "2024-12-15" %}
{% assign hora = "18:00" %}
{% assign capacidad = 100 %}
{% assign inscritos = 85 %}
{% assign precio_entrada = 50 %}
{% assign es_gratuito = false %}
```

### Tarea:
1. Muestra información del evento
2. Calcula el porcentaje de ocupación
3. Determina el estado del evento:
   - "COMPLETO" si inscritos >= capacidad
   - "CASI COMPLETO" si inscritos >= 80% de capacidad
   - "DISPONIBLE" si hay cupos
4. Muestra precio o "GRATUITO"
5. Calcula cuántos cupos quedan disponibles

### Código base:
```liquid
<!-- Tu código aquí -->
```

---

## 🎯 Soluciones

### Solución Ejercicio 1:
```liquid
<div class="perfil-usuario">
  <h2>Perfil de {{ nombre }}</h2>
  
  <p><strong>Nombre:</strong> {{ nombre }}</p>
  <p><strong>Edad:</strong> {{ edad }} años</p>
  <p><strong>Email:</strong> {{ email }}</p>
  <p><strong>Ciudad:</strong> {{ ciudad }}</p>
  
  {% if edad >= 18 %}
    <p class="mayor-edad">✅ Mayor de edad</p>
  {% else %}
    <p class="menor-edad">⚠️ Menor de edad</p>
  {% endif %}
  
  {% if email contains "@" %}
    <p class="email-valido">✅ Email válido</p>
  {% else %}
    <p class="email-invalido">❌ Email inválido</p>
  {% endif %}
  
  {% if es_vip %}
    <p class="vip">⭐ Usuario VIP</p>
  {% endif %}
  
  <p><strong>Puntos:</strong> {{ puntos }}</p>
  
  {% if puntos >= 1501 %}
    <p class="nivel-diamante">💎 Nivel Diamante</p>
  {% elsif puntos >= 1001 %}
    <p class="nivel-oro">🥇 Nivel Oro</p>
  {% elsif puntos >= 501 %}
    <p class="nivel-plata">🥈 Nivel Plata</p>
  {% else %}
    <p class="nivel-bronce">🥉 Nivel Bronce</p>
  {% endif %}
</div>
```

### Solución Ejercicio 2:
```liquid
<div class="calculadora-precios">
  <h3>Calculadora de Precios</h3>
  
  <p><strong>Precio base:</strong> €{{ precio_base }}</p>
  
  {% assign descuento_cantidad = precio_base | times: descuento_porcentaje | divided_by: 100 %}
  {% assign precio_con_descuento = precio_base | minus: descuento_cantidad %}
  
  <p><strong>Descuento ({{ descuento_porcentaje }}%):</strong> -€{{ descuento_cantidad }}</p>
  <p><strong>Precio con descuento:</strong> €{{ precio_con_descuento }}</p>
  
  {% if es_cliente_frecuente %}
    {% assign descuento_frecuente = precio_con_descuento | times: 5 | divided_by: 100 %}
    {% assign precio_final_descuento = precio_con_descuento | minus: descuento_frecuente %}
    <p><strong>Descuento cliente frecuente (5%):</strong> -€{{ descuento_frecuente }}</p>
    <p><strong>Precio final con descuentos:</strong> €{{ precio_final_descuento }}</p>
  {% else %}
    {% assign precio_final_descuento = precio_con_descuento %}
  {% endif %}
  
  {% assign impuesto_cantidad = precio_final_descuento | times: impuesto | divided_by: 100 %}
  {% assign precio_con_impuestos = precio_final_descuento | plus: impuesto_cantidad %}
  
  <p><strong>Impuestos ({{ impuesto }}%):</strong> +€{{ impuesto_cantidad }}</p>
  <p><strong>Precio con impuestos:</strong> €{{ precio_con_impuestos }}</p>
  
  {% if envio_gratis %}
    <p><strong>Envío:</strong> Gratis</p>
    {% assign precio_total = precio_con_impuestos %}
  {% else %}
    <p><strong>Envío:</strong> €{{ costo_envio }}</p>
    {% assign precio_total = precio_con_impuestos | plus: costo_envio %}
  {% endif %}
  
  <h4><strong>Precio Total:</strong> €{{ precio_total }}</h4>
</div>
```

---

## 🎯 Evaluación

### Criterios de evaluación:
- ✅ **Sintaxis correcta**: Uso apropiado de delimitadores
- ✅ **Lógica válida**: Condicionales y operadores correctos
- ✅ **Variables bien utilizadas**: Asignación y uso apropiado
- ✅ **Validaciones completas**: Todas las condiciones cubiertas
- ✅ **Código limpio**: Bien estructurado y legible

### Puntuación:
- **Ejercicio 1**: 20 puntos
- **Ejercicio 2**: 25 puntos
- **Ejercicio 3**: 20 puntos
- **Ejercicio 4**: 20 puntos
- **Ejercicio 5**: 15 puntos

**Total: 100 puntos**

### Niveles de rendimiento:
- **90-100 puntos**: 🏆 Excelente - Dominas los fundamentos
- **70-89 puntos**: ⭐ Muy bueno - Necesitas práctica en algunos conceptos
- **50-69 puntos**: 👍 Bueno - Revisa las lecciones anteriores
- **Menos de 50**: 📚 Necesitas más práctica - Repasa los conceptos básicos

---

**¡Completa todos los ejercicios antes de continuar al siguiente nivel! 🚀**
