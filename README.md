# Manual básico de Markdown

---

## Párrafos básicos

---

Un párrafo en Markdown se crea simplemente escribiendo el texto en líneas continuas. Para separar párrafos, se debe dejar una línea en blanco entre ellos.

Ejemplo:

```markdown
Este es el primer párrafo.

Este es el segundo párrafo.
```

### Saltos de línea

Para insertar un salto de línea dentro de un mismo párrafo, se utilizan dos espacios al final de una línea o una diagonal invertida `\`.

Ejemplo:

```markdown
Este es el primer párrafo con un \
salto de línea.
```

Resultado:

Este es el primer párrafo con un \
salto de línea.

## Encabezados

---

> Nota: En un documento real, se recomienda utilizar un solo encabezado `#` como título principal. En este ejemplo se muestran todos los niveles de encabezados disponibles en Markdown.

# Título h1

## Título h2

### Título h3

#### Título h4

##### Título h5

###### Título h6

## Listas

---

### Lista desordenada

- Lunes
- Martes
- Miércoles
- Jueves
  - Mañana
  - Tarde
  - Noche

### Lista ordenada

1. Enero
2. Febrero
3. Marzo
   1. Día 21

## Imágenes

---

### Imagen con tamaño completo

```markdown
![texto alternativo](url)
```

![Logo Markdown](https://cdn.commonmark.org/uploads/default/original/2X/3/366f3614de6996d79a131fdf9b41ed7d65cfe181.png)

### Imagen con tamaño personalizado

```markdown
![texto alternativo](url){width="tamañoYUnidadDeTamaño" height="tamañoYUnidad"}
```

![Imagen con tamaño personalizado](https://t3.ftcdn.net/jpg/03/99/53/44/360_F_399534445_zG1tMcAn0q7bCaPw2Lp5ZWiBiBgQYxvN.jpg){width="300px" height="200px"}

> Nota: Cambiar el tamaño de una imagen con `{width="" height=""}` no funciona en todos los editores Markdown. En algunas plataformas puede ser necesario usar HTML.

Ejemplo con HTML:

```html
<img src="url" alt="texto alternativo" width="300" height="200" />
```

### Truco para imágenes

Cuando una imagen se repite mucho, por ejemplo, el logo de una empresa o marca, en lugar de escribir la URL en todos lados, puede hacerse lo siguiente:

```markdown
![Logo de la empresa][logo]
```

Al final del documento Markdown se añade la URL a la palabra que encerramos entre corchetes, así:

```markdown
[logo]: url
```

Ejemplo:

![Logotipo de Coca-Cola][loguito]  
![Logotipo de Coca-Cola][loguito]  
![Logotipo de Coca-Cola][loguito]

[loguito]: https://t3.ftcdn.net/jpg/03/99/53/44/360_F_399534445_zG1tMcAn0q7bCaPw2Lp5ZWiBiBgQYxvN.jpg

## Enlaces

---

Para crear un enlace se utiliza la siguiente estructura:

```markdown
[Texto del enlace](url)
```

Ejemplo:

[Ir a Google](https://www.google.com)

### Truco para los enlaces

Cuando los enlaces se repiten mucho, por ejemplo, el nombre de una marca, se puede hacer lo siguiente:

```markdown
Este es un texto de [Google], que refiere a [Google] y es sacado de [Google].

[Google]: https://www.google.com
```

Resultado:

Este es un texto de [Google], que refiere a [Google] y es sacado de [Google].

[Google]: https://www.google.com

## Código

---

### Código en línea

El código en línea se escribe colocando el texto entre acentos graves: `` `código` ``.

Ejemplo:

En JavaScript, las variables se escriben con `let` y las constantes con `const`.

### Código en bloque

El código en bloque se escribe colocando tres acentos graves antes y después del código.

Ejemplo 1:

```javascript
const sumar = (a, b) => console.log(a + b);
```

Ejemplo 2:

```html
<p>Esto es un párrafo en HTML.</p>
```

## Formato de párrafo

---

### Negritas

Para usar negritas:

```markdown
**texto en negrita**
```

Ejemplo:

Este texto es **importante**.

### Cursiva

Para usar cursiva o itálicas:

```markdown
_texto en cursiva_
```

Ejemplo:

Este es un texto en _cursiva_.

### Cursiva y negrita

Para usar cursiva y negrita:

```markdown
**_texto en cursiva y negrita_**
```

Ejemplo:

Este es un texto en **_cursiva y negrita_**.

### Texto con asteriscos

Para mostrar asteriscos como texto normal en Markdown, se debe colocar una diagonal invertida `\` antes de cada asterisco.

Ejemplos:

```markdown
\*Texto con asteriscos\*
```

Resultado:

\*Texto con asteriscos\*

```markdown
\* Texto con un asterisco y más texto.
\*\*\* Texto con tres asteriscos.
```

Resultado:

\* Texto con un asterisco y más texto.  
\*\*\* Texto con tres asteriscos.

### Citas

Para crear una cita se utiliza el signo mayor que `>` antes del texto.

```markdown
> Cita aquí.
```

Ejemplo:

> En un lugar de **La Mancha** de cuyo nombre no quiero acordarme...

### Separador de línea

Para crear una línea divisoria se utiliza:

```markdown
---
```

Ejemplo:

Esta es una línea de división:

---

## Tablas

---

Para crear una tabla se utiliza `|` para separar las columnas y `---` para indicar la fila de separación entre los encabezados y el contenido.

Para indicar la alineación del texto se utilizan dos puntos `:`.

```markdown
| Columna 1 | Columna 2 | Columna 3 |
| --------- | :-------: | --------: |
| Izquierda |  Centro   |   Derecha |
```

Reglas de alineación:

```markdown
---    Alinea a la izquierda por defecto.
:---:  Centra el contenido.
---

: Alinea a la derecha.
```

Ejemplo:

| Encabezado 1  | Encabezado 2 | Encabezado N          |     Costos |
| ------------- | :----------: | --------------------- | ---------: |
| Información 1 |    Info 2    | Información y datos N |       $400 |
| Información 1 |    Info 2    | Información y datos N | $1,000,000 |

## Casillas de verificación

---

Las casillas de verificación se crean utilizando `- [ ] Texto`.

Si la actividad está completada, se agrega una `x` dentro de los corchetes: `- [x] Texto`.

Ejemplo:

```markdown
- [x] Actividad completada
- [ ] Actividad pendiente
```

Resultado:

- [x] Actividad 1
- [x] Actividad terminada
- [ ] Actividad pendiente
- [ ] Revisar errores
