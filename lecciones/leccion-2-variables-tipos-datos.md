# 📖 Lección 2: Variables y Tipos de Datos

## 🎯 Objetivos de esta lección
- Entender los tipos de datos en Liquid
- Aprender a trabajar con variables complejas
- Conocer las diferentes formas de asignar variables
- Practicar con ejemplos reales

## 📊 Tipos de Datos en Liquid

Liquid maneja varios tipos de datos básicos:

### 1. **Strings (Cadenas de texto)**
```liquid
{% assign nombre = "María" %}
{% assign apellido = 'García' %}
{% assign direccion = "Calle Mayor, 123" %}
```

### 2. **Numbers (Números)**
```liquid
{% assign edad = 30 %}
{% assign precio = 29.99 %}
{% assign cantidad = -5 %}
```

### 3. **Booleans (Verdadero/Falso)**
```liquid
{% assign activo = true %}
{% assign disponible = false %}
```

### 4. **Arrays (Listas)**
```liquid
{% assign colores = "rojo,azul,verde" | split: "," %}
{% assign numeros = "1,2,3,4,5" | split: "," %}
```

### 5. **Objects (Objetos)**
```liquid
{% assign producto = "nombre: 'Camiseta', precio: 25, stock: 10" %}
```

## 🔧 Asignación de Variables

### Método 1: `{% assign %}`
```liquid
{% assign nombre = "Carlos" %}
{% assign edad = 28 %}
{% assign es_estudiante = true %}
```

### Método 2: `{% capture %}`
Para capturar contenido HTML o texto largo:

```liquid
{% capture mensaje %}
  <h2>Bienvenido a nuestra tienda</h2>
  <p>Encuentra los mejores productos al mejor precio.</p>
{% endcapture %}

{{ mensaje }}
```

### Método 3: Variables de contexto
Algunas variables vienen predefinidas según el contexto:

```liquid
{{ page.title }}        <!-- Título de la página -->
{{ site.name }}         <!-- Nombre del sitio -->
{{ user.name }}         <!-- Nombre del usuario -->
{{ product.title }}     <!-- Título del producto -->
```

## 📝 Ejemplos Prácticos

### Ejemplo 1: Información de usuario
```liquid
{% assign usuario = "Ana" %}
{% assign edad = 25 %}
{% assign ciudad = "Barcelona" %}
{% assign es_vip = true %}

<div class="perfil">
  <h2>Perfil de {{ usuario }}</h2>
  <p>Edad: {{ edad }} años</p>
  <p>Ciudad: {{ ciudad }}</p>
  {% if es_vip %}
    <p class="vip">⭐ Usuario VIP</p>
  {% endif %}
</div>
```

### Ejemplo 2: Información de producto
```liquid
{% assign producto_nombre = "Laptop Gaming" %}
{% assign producto_precio = 899.99 %}
{% assign producto_stock = 5 %}
{% assign producto_categoria = "Electrónicos" %}

<div class="producto">
  <h3>{{ producto_nombre }}</h3>
  <p class="precio">€{{ producto_precio }}</p>
  <p class="stock">Stock: {{ producto_stock }} unidades</p>
  <p class="categoria">{{ producto_categoria }}</p>
</div>
```

### Ejemplo 3: Lista de colores
```liquid
{% assign colores = "rojo,verde,azul,amarillo,negro" | split: "," %}

<h3>Colores disponibles:</h3>
<ul>
  {% for color in colores %}
    <li>{{ color }}</li>
  {% endfor %}
</ul>
```

## 🎯 Operaciones con Variables

### Concatenación de strings
```liquid
{% assign nombre = "Juan" %}
{% assign apellido = "Pérez" %}
{% assign nombre_completo = nombre | append: " " | append: apellido %}

<p>{{ nombre_completo }}</p>
```

### Operaciones matemáticas
```liquid
{% assign precio = 100 %}
{% assign descuento = 20 %}
{% assign precio_final = precio | minus: descuento %}

<p>Precio original: €{{ precio }}</p>
<p>Descuento: €{{ descuento }}</p>
<p>Precio final: €{{ precio_final }}</p>
```

## 🧪 Práctica Inmediata

### Ejercicio 2: Crear un perfil de producto
Crea una plantilla que muestre información completa de un producto:

```liquid
{% assign producto = "Smartphone Galaxy" %}
{% assign marca = "Samsung" %}
{% assign precio = 599.99 %}
{% assign descuento = 50 %}
{% assign colores_disponibles = "negro,blanco,azul" | split: "," %}
{% assign en_stock = true %}

<div class="producto-detalle">
  <h1>{{ producto }}</h1>
  <p class="marca">Marca: {{ marca }}</p>
  
  <div class="precios">
    <p class="precio-original">Precio original: €{{ precio }}</p>
    <p class="descuento">Descuento: €{{ descuento }}</p>
    <p class="precio-final">Precio final: €{{ precio | minus: descuento }}</p>
  </div>
  
  <div class="colores">
    <h3>Colores disponibles:</h3>
    <ul>
      {% for color in colores_disponibles %}
        <li>{{ color }}</li>
      {% endfor %}
    </ul>
  </div>
  
  {% if en_stock %}
    <p class="stock-disponible">✅ En stock</p>
  {% else %}
    <p class="stock-agotado">❌ Agotado</p>
  {% endif %}
</div>
```

## 📋 Resumen de la Lección

✅ **Aprendiste:**
- Los 5 tipos de datos principales en Liquid
- Diferentes formas de asignar variables
- Cómo trabajar con strings, números y booleanos
- Operaciones básicas con variables
- Variables de contexto predefinidas

## 🎯 Preguntas de Repaso

1. ¿Cuáles son los tipos de datos principales en Liquid?
2. ¿Cuál es la diferencia entre `{% assign %}` y `{% capture %}`?
3. ¿Cómo se concatenan strings en Liquid?
4. ¿Qué son las variables de contexto?
5. ¿Cómo se crea un array en Liquid?

## ➡️ Siguiente Lección

En la **Lección 3** aprenderemos sobre:
- Operadores de comparación
- Operadores lógicos
- Expresiones booleanas
- Validación de datos

---

**¡Excelente progreso! Ya dominas las variables en Liquid. 🚀**
