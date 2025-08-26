# 📖 Lección 1: Introducción a Liquid y Sintaxis Básica

## 🎯 Objetivos de esta lección
- Entender qué es Liquid y para qué se usa
- Aprender la sintaxis básica de Liquid
- Conocer los delimitadores principales
- Crear tu primer código Liquid

## ¿Qué es Liquid?

Liquid es un **lenguaje de plantillas** que permite mezclar código dinámico con HTML estático. Fue creado por Shopify y es muy popular en el desarrollo web moderno.

### Características principales:
- ✅ **Simple y legible**: Sintaxis fácil de entender
- ✅ **Seguro**: No permite código malicioso
- ✅ **Flexible**: Funciona con múltiples plataformas
- ✅ **Potente**: Permite crear contenido dinámico complejo

## 🔤 Sintaxis Básica

Liquid usa **delimitadores especiales** para distinguir el código Liquid del HTML normal:

### 1. Delimitadores de Salida `{{ }}`
Se usan para **mostrar** valores y variables:

```liquid
{{ "Hola Mundo" }}
{{ page.title }}
{{ user.name }}
```

### 2. Delimitadores de Lógica `{% %}`
Se usan para **control de flujo** y lógica:

```liquid
{% if user %}
  Bienvenido, {{ user.name }}
{% endif %}

{% for item in products %}
  {{ item.name }}
{% endfor %}
```

### 3. Delimitadores de Comentarios `{% comment %}`
Para agregar comentarios que no se muestran:

```liquid
{% comment %}
  Este es un comentario que no aparecerá en el HTML final
{% endcomment %}
```

## 📝 Ejemplos Prácticos

### Ejemplo 1: Mostrar texto simple
```liquid
<h1>{{ "Mi primera plantilla Liquid" }}</h1>
```

**Resultado:**
```html
<h1>Mi primera plantilla Liquid</h1>
```

### Ejemplo 2: Mostrar una variable
```liquid
{% assign nombre = "Juan" %}
<p>Hola, {{ nombre }}!</p>
```

**Resultado:**
```html
<p>Hola, Juan!</p>
```

### Ejemplo 3: HTML con Liquid
```liquid
<div class="producto">
  <h2>{{ producto.nombre }}</h2>
  <p>Precio: ${{ producto.precio }}</p>
  <p>Disponible: {{ producto.stock }} unidades</p>
</div>
```

## 🎯 Conceptos Clave

### Variables
Las variables almacenan datos que puedes usar en tu plantilla:

```liquid
{% assign edad = 25 %}
{% assign ciudad = "Madrid" %}
<p>Tienes {{ edad }} años y vives en {{ ciudad }}</p>
```

### Asignación
Usa `{% assign %}` para crear variables:

```liquid
{% assign precio = 19.99 %}
{% assign descuento = 0.20 %}
{% assign precio_final = precio | minus: precio | times: descuento %}
```

## 🧪 Práctica Inmediata

### Ejercicio 1: Tu primer código Liquid
Crea un archivo HTML con el siguiente código:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Mi primera plantilla Liquid</title>
</head>
<body>
    <h1>{{ "¡Bienvenido al curso de Liquid!" }}</h1>
    
    {% assign curso = "Liquid" %}
    {% assign nivel = "Principiante" %}
    
    <p>Estás aprendiendo: {{ curso }}</p>
    <p>Tu nivel actual: {{ nivel }}</p>
    
    <div class="info">
        <h2>Información del curso:</h2>
        <ul>
            <li>Lenguaje: {{ curso }}</li>
            <li>Nivel: {{ nivel }}</li>
            <li>Fecha: {{ "2024" }}</li>
        </ul>
    </div>
</body>
</html>
```

## 📋 Resumen de la Lección

✅ **Aprendiste:**
- Qué es Liquid y sus características
- Los tres tipos de delimitadores principales
- Cómo mostrar texto y variables
- Cómo asignar variables
- Sintaxis básica de Liquid

## 🎯 Preguntas de Repaso

1. ¿Cuáles son los delimitadores principales en Liquid?
2. ¿Para qué se usan los delimitadores `{{ }}`?
3. ¿Para qué se usan los delimitadores `{% %}`?
4. ¿Cómo se asignan variables en Liquid?

## ➡️ Siguiente Lección

En la **Lección 2** aprenderemos sobre:
- Tipos de datos en Liquid
- Variables más complejas
- Operadores básicos

---

**¡Felicidades! Has completado tu primera lección de Liquid. 🎉**
