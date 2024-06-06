# Formato de Archivos JSON Documentación

Este documento describe el formato de los archivos JSON utilizados para las preguntas en nuestra aplicación. Hay tres tipos de preguntas: `draganddrop`, `multiplechoice` y `completeblankspace`. A continuación, se detallan sus estructuras.

## Formato General

### Estructura Común

Los tipos de preguntas comparten una estructura general con algunos atributos específicos para cada tipo:

```json
{
    "draganddrop": [],
    "multiplechoice": [],
    "completeblankspace": []
}

```

### Atributos Comunes

- **title**: Título de la pregunta.
- **blocks**: Lista de bloques que contiene la información y las preguntas.
- **answers**: Lista de respuestas posibles.


## Tipo `draganddrop`
Este tipo de pregunta permite arrastrar y soltar elementos en espacios en blanco específicos para completar una tarea.

```json
{
    "draganddrop": [
        {
            "title": "Selecciona la respuesta correcta",
            "multipleResponses": true,
            "multipleResponseVariant": true,
            "blocks": [
                {
                    "type": "info",
                    "text": "Texto informativo sobre la pregunta."
                },
                {
                    "type": "pregunta1",
                    "correctValue": "valor_correcto",
                    "text": "Texto de la pregunta con un espacio en blanco ___"
                },
                {
                    "type": "pregunta2",
                    "correctValue": "valor_correcto",
                    "text": "Texto de la pregunta con un espacio en blanco ___"
                }
            ],
            "answers": [
                {
                    "text": "respuesta",
                    "correctType": "pregunta1"
                },
                {
                    "text": "respuesta",
                    "correctType": "pregunta2"
                }
            ]
        }
    ]
}
```


### Descripción de Atributos

- **title**: Título de la pregunta.
- **multipleResponses**: Si se permiten múltiples respuestas (true/false).
- **multipleResponseVariant**: Variante de múltiples respuestas (true/false).
- **blocks**: Lista de bloques que componen la pregunta.
  - **type**: Tipo de bloque (`info`, `pregunta1`, `pregunta2`, etc.).
  - **text**: Texto del bloque.
  - **correctValue**: Valor correcto que debe ser arrastrado al espacio en blanco.
- **answers**: Lista de respuestas posibles.
  - **text**: Texto de la respuesta.
  - **correctType**: Tipo de pregunta a la que corresponde la respuesta correcta.


## Tipo `multiplechoice`
Este tipo de pregunta presenta varias opciones y el usuario debe seleccionar la correcta.

```json


    "multiplechoice": [
        {
            "title": "Selecciona la respuesta correcta",
            "blocks": [
                {
                    "type": "info",
                    "text": "¿Cuál de los siguientes es un float (decimal)?"
                }
            ],
            "answers": [
                {
                    "text": "Ninguno",
                    "correct": true
                },
                {
                    "text": "100",
                    "correct": false
                }
            ]
        }
    ]
}
```


#### Descripción de Atributos
- **title**: Título de la pregunta.
- **blocks**: Lista de bloques que componen la pregunta.
  - **type**: Tipo de bloque (`info`, etc.).
  - **text**: Texto del bloque.
- **answers**: Lista de respuestas posibles.
  - **text**: Texto de la respuesta.
  - **correct**: Indica si la respuesta es correcta (true/false).


## Tipo `completeblankspace`
Este tipo de pregunta presenta un código con espacios en blanco que el usuario debe completar correctamente.

```json

{
    "completeblankspace": [
        {
            "title": "Selecciona la respuesta correcta",
            "blocks": [
                {
                    "type": "info",
                    "text": "¿Cuál es la salida de este código si el usuario introduce '42' como entrada?"
                },
                {
                    "type": "Consola",
                    "text": "Python 3.11.2 (Feb  7 2023, 16:38:35) [MSC v.1934 64 bit (AMD64)] on win32\nType \"help\", \"copyright\", \"credits\" or \"license\" for more information.\n\nage = int(input())\nprint(age+8)"
                }
            ],
            "answers": [
                {
                    "text": "8",
                    "correct": false
                },
                {
                    "text": "42",
                    "correct": false
                },
                {
                    "text": "50",
                    "correct": true
                }
            ]
        }
    ]
}

```
### Descripción de Atributos
- **title**: Título de la pregunta.
- **blocks**: Lista de bloques que componen la pregunta.
  - **type**: Tipo de bloque.
    - **info**: Bloque de información normal que proporciona contexto o detalles sobre la pregunta.
    - **Consola**: Bloque que simula una consola de programación donde se puede visualizar el código en ejecución.
  - **text**: Texto del bloque.
- **answers**: Lista de respuestas posibles.
  - **text**: Texto de la respuesta.
  - **correct**: Indica si la respuesta es correcta (true/false).





