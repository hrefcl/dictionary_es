# Diccionario español libre

Diccionario en español desarrollado como proyecto propio con asistencia de inteligencia artificial. Reúne **106.104 entradas** con definiciones en español, organizadas en 27 secciones: A–Z y Ñ.

El trabajo incluye reescritura, normalización, revisión y ampliación de entradas lexicográficas mediante herramientas de IA.

## Archivo

- **`diccionario.json`**: diccionario completo en formato JSON, con texto UTF-8.

## Formato

La estructura general es `letra → palabra → definición`:

```json
{
  "A": {
    "abacalero": "adj. Relativo al abacá o a su comercio. || m. y f. Persona que comercia con abacá."
  },
  "B": {},
  "Ñ": {}
}
```

Todas las entradas tienen una clave única dentro del diccionario y una definición textual no vacía.

## Uso con Python

```python
import json

with open("diccionario.json", encoding="utf-8") as archivo:
    diccionario = json.load(archivo)

print(diccionario["A"]["abacalero"])
print(sum(len(seccion) for seccion in diccionario.values()))  # 106104
```

## Licencia libre

El proyecto se publica bajo **The Unlicense**, una dedicación al dominio público. Puedes copiarlo, modificarlo, distribuirlo y utilizarlo, con fines personales o comerciales.

Consulta el texto completo en [`LICENSE`](LICENSE) y <https://unlicense.org/>.

La dedicación al dominio público corresponde a los derechos propios del proyecto. Las fuentes externas conservan la titularidad de su contenido.
