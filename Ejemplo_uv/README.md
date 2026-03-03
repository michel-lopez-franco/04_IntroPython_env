

# Ejemplo UV - Python

## Comandos Básicos de UV

### Instalación
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Crear un proyecto
```bash
uv init mi_proyecto
cd mi_proyecto
```

### Crear un entorno virtual
```bash
uv venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
```

### Instalar dependencias
```bash
uv pip install nombre_paquete
uv pip install -r requirements.txt
```

### Ejecutar un script
```bash
uv run main.py
```

### Compilar dependencias
```bash
uv pip compile requirements.in -o requirements.txt
```

### Ver versión
```bash
uv --version
```

### Ayuda
```bash
uv --help
```

## Estructura del Proyecto
- `main.py` - Punto de entrada principal
- `funciones.py` - Funciones auxiliares
- `dna_example.py` - Ejemplo de ADN
- `pyproject.toml` - Configuración del proyecto
- `.python-version` - Versión de Python especificada
