# 🚀 Guía del Entorno de Práctica Liquid

## 🎯 ¿Cómo usar el entorno de práctica?

### **Paso 1: Abrir el entorno**
1. Abre el archivo `herramientas/entorno-practica.html` en tu navegador
2. Verás una interfaz dividida en dos partes:
   - **Editor de código** (izquierda)
   - **Vista previa** (derecha)

### **Paso 2: Escribir código**
1. En el editor, escribe tu código Liquid
2. Haz clic en **"▶️ Ejecutar"** para ver los resultados
3. Los cambios se mostrarán en la vista previa

---

## 🎯 **Características del Entorno**

### ✅ **Funciones disponibles:**
- **Editor de código** con sintaxis básica
- **Vista previa en tiempo real**
- **Ejemplos predefinidos** para practicar
- **Botones de control** (Ejecutar, Limpiar, Guardar)
- **Interfaz responsive** (funciona en móviles)

### ✅ **Ejemplos incluidos:**
1. **Variables básicas** - Conceptos fundamentales
2. **Condicionales** - Estructuras if/else
3. **Bucles simples** - Iteración básica
4. **Formulario de validación** - Caso práctico
5. **Producto con descuentos** - Ejemplo complejo

---

## 🎯 **Cómo Practicar con el Curso**

### **Ejercicio 1: Variables Básicas**
1. Haz clic en **"1. Variables básicas"**
2. Modifica los valores:
   ```liquid
   {% assign nombre = "Tu Nombre" %}
   {% assign edad = 30 %}
   {% assign ciudad = "Tu Ciudad" %}
   ```
3. Haz clic en **"Ejecutar"** para ver los cambios

### **Ejercicio 2: Condicionales**
1. Haz clic en **"2. Condicionales"**
2. Experimenta cambiando valores:
   ```liquid
   {% assign precio = 200 %}
   {% assign es_vip = false %}
   {% assign stock = 0 %}
   ```
3. Observa cómo cambian los mensajes

### **Ejercicio 3: Crear tu propio código**
1. Limpia el editor con **"🗑️ Limpiar"**
2. Escribe tu propio código:
   ```liquid
   {% assign mi_nombre = "Tu Nombre" %}
   {% assign mi_edad = 25 %}
   
   <h1>Mi Perfil</h1>
   <p>Hola, soy {{ mi_nombre }}</p>
   <p>Tengo {{ mi_edad }} años</p>
   
   {% if mi_edad >= 18 %}
       <p>✅ Soy mayor de edad</p>
   {% else %}
       <p>⚠️ Soy menor de edad</p>
   {% endif %}
   ```

---

## 🎯 **Flujo de Aprendizaje Recomendado**

### **Semana 1: Fundamentos**
1. **Día 1**: Lee la Lección 1 del curso
2. **Día 2**: Practica con "Variables básicas" en el entorno
3. **Día 3**: Lee la Lección 2 del curso
4. **Día 4**: Practica con "Condicionales" en el entorno
5. **Día 5**: Lee la Lección 3 del curso
6. **Día 6**: Practica con "Formulario de validación"
7. **Día 7**: Completa los ejercicios del Nivel 1

### **Semana 2: Avanzado**
1. **Día 8**: Lee la Lección 4 del curso
2. **Día 9**: Practica con "Producto con descuentos"
3. **Día 10**: Crea tus propios ejemplos
4. **Día 11**: Completa los ejercicios del Nivel 2
5. **Día 12**: Realiza la evaluación

---

## 🎯 **Consejos de Práctica**

### 💡 **Practica Activamente:**
- **No solo leas** - Escribe código
- **Modifica** los ejemplos existentes
- **Experimenta** con diferentes valores
- **Crea** tus propios casos de uso

### 💡 **Progresión Recomendada:**
1. **Empieza simple** - Variables básicas
2. **Añade lógica** - Condicionales
3. **Complejiza** - Múltiples condiciones
4. **Integra** - Combina todo lo aprendido

### 💡 **Debugging:**
- Si algo no funciona, **verifica la sintaxis**
- **Compara** con los ejemplos que funcionan
- **Prueba** paso a paso
- **Guarda** tu código con **"💾 Guardar"**

---

## 🎯 **Ejercicios Prácticos Sugeridos**

### **Ejercicio A: Perfil de Usuario**
```liquid
{% assign nombre = "Ana" %}
{% assign edad = 28 %}
{% assign profesion = "Desarrolladora" %}
{% assign experiencia = 5 %}

<h2>Perfil Profesional</h2>
<p><strong>Nombre:</strong> {{ nombre }}</p>
<p><strong>Edad:</strong> {{ edad }} años</p>
<p><strong>Profesión:</strong> {{ profesion }}</p>
<p><strong>Experiencia:</strong> {{ experiencia }} años</p>

{% if experiencia >= 5 %}
    <p class="success">✅ Desarrolladora Senior</p>
{% elsif experiencia >= 2 %}
    <p class="info">⭐ Desarrolladora Intermedia</p>
{% else %}
    <p class="info">🌱 Desarrolladora Junior</p>
{% endif %}
```

### **Ejercicio B: Calculadora de Precios**
```liquid
{% assign precio_base = 100 %}
{% assign descuento = 20 %}
{% assign envio = 10 %}

<h2>Calculadora de Precios</h2>
<p><strong>Precio base:</strong> €{{ precio_base }}</p>
<p><strong>Descuento:</strong> {{ descuento }}%</p>
<p><strong>Envío:</strong> €{{ envio }}</p>

{% assign descuento_cantidad = precio_base | times: descuento | divided_by: 100 %}
{% assign precio_con_descuento = precio_base | minus: descuento_cantidad %}
{% assign precio_final = precio_con_descuento | plus: envio %}

<h3>Resumen:</h3>
<p>Descuento: -€{{ descuento_cantidad }}</p>
<p>Precio con descuento: €{{ precio_con_descuento }}</p>
<p><strong>Precio final: €{{ precio_final }}</strong></p>
```

### **Ejercicio C: Sistema de Notificaciones**
```liquid
{% assign mensajes = 15 %}
{% assign es_urgente = true %}
{% assign es_vip = false %}

<h2>Sistema de Notificaciones</h2>

{% if mensajes > 10 %}
    <p class="error">📧 Tienes muchos mensajes ({{ mensajes }})</p>
{% elsif mensajes > 5 %}
    <p class="info">📨 Tienes algunos mensajes ({{ mensajes }})</p>
{% elsif mensajes > 0 %}
    <p class="success">📩 Tienes {{ mensajes }} mensaje(s)</p>
{% else %}
    <p class="info">📭 No tienes mensajes nuevos</p>
{% endif %}

{% if es_urgente %}
    <p class="error">🚨 Mensaje urgente</p>
{% endif %}

{% unless es_vip %}
    <p class="info">💎 Considera actualizar a VIP</p>
{% endunless %}
```

---

## 🎯 **Solución de Problemas**

### **Si el código no se ejecuta:**
1. **Verifica la sintaxis** - Revisa los delimitadores
2. **Comprueba los espacios** - Liquid es sensible a espacios
3. **Compara con ejemplos** - Usa los ejemplos que funcionan
4. **Prueba paso a paso** - Ejecuta partes pequeñas del código

### **Si no ves los resultados:**
1. **Haz clic en "Ejecutar"** - El código no se procesa automáticamente
2. **Verifica la vista previa** - Los resultados aparecen en el panel derecho
3. **Limpia y vuelve a intentar** - Usa "Limpiar" si hay errores

### **Si quieres más funcionalidades:**
1. **Usa entornos online** - Liquid Playground, CodePen
2. **Instala herramientas locales** - Jekyll, Shopify CLI
3. **Practica en proyectos reales** - Aplica lo aprendido

---

## 🎯 **Próximos Pasos**

### **Después de dominar el entorno:**
1. **Completa el curso** - Lee todas las lecciones
2. **Practica con proyectos reales** - Crea plantillas reales
3. **Únete a comunidades** - Stack Overflow, GitHub
4. **Contribuye** - Ayuda a otros aprendices

### **Recursos adicionales:**
- **Documentación oficial**: Shopify Liquid
- **Comunidad**: Stack Overflow (tag: liquid)
- **Ejemplos avanzados**: GitHub repositorios
- **Herramientas**: Liquid Playground online

---

**¡Estás listo para comenzar tu práctica con Liquid! 🚀**

*Recuerda: La práctica hace al maestro. ¡Disfruta aprendiendo!*
