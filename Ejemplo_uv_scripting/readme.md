
# script auto-contenido

```sh
uv run --with requests,rich 1_Ejemplo.py

uv add --script 2_Ejemplo.py 'requests<3' 'rich'
```


Puedes uv ejecutar esto directamente con un entorno virtual efímero. Crear el entorno uves tan rápido que se ejecuta casi al instante.


Si quieres "ver" por dentro ese entorno de caché que uv creó específicamente para tu script, puedes usar el comando uv python find:

```sh
uv python find --script 2_Ejemplo.py
```

Esto te devolverá la ruta exacta en tu sistema donde vive ese entorno aislado. 


![alt text](image.png)

```sh
uvx autopep723 3_Ejemplo.py
```



El PEP 723 es un estándar oficial de Python que permite convertir un simple archivo .py en un "proyecto en una sola pieza", mientras que autopep723 es una herramienta para automatizar su creación. 

## 1. Bloque de Metadatos PEP 723

Es un bloque de texto en formato TOML que se coloca como comentario al inicio de tu script. Su función es declarar qué versión de Python y qué librerías necesita ese archivo específico para funcionar.[Astral Docs]

 
Cuando usaste uv add --script, lo que uv hizo fue insertar algo como esto en tu código:

```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#     "requests<3",
#     "rich",
# ]
# ///
```


¿Para qué sirve? Permite que herramientas como uv lean el archivo, creen un entorno virtual temporal en el caché e instalen las dependencias automáticamente antes de ejecutarlo.


Portabilidad: Puedes enviar ese único archivo por correo o Slack y, si el receptor tiene uv, solo tiene que hacer uv run archivo.py sin instalar nada manualmente. 


## 2. autopep723

Es una herramienta diseñada para la automatización. Como uv no escanea tus import por sí solo, autopep723 hace ese trabajo sucio por ti: 

- Analiza tu código: Busca líneas como import requests.
- Identifica librerías: Determina cuáles son paquetes externos.
- Escribe el bloque: Inserta automáticamente el bloque PEP 723 con esas librerías en tu archivo.

Puedes ejecutarlo sin instalarlo permanentemente usando el comando uvx: