# TEP: Entornos de desarrollo

### TAREA EVALUABLE PROYECTO

1. Crea una carpeta `ets`
2. Inicializa un repositorio `git` localmente.
3. Crea un fichero `README.md` con un título de primer nivel: `Entornos de desarrollo`
4. Añade y confirma los cambios en `git` con el mensaje: `Commit inicial`
5. Inicializa un proyecto vacío con `uv`.
6. Fija la versión de Python a 3.15.
7. Sincroniza el proyecto `uv`.
8. Ignora el entorno virtual Python para el control de versiones.
9. Ignora los archivos compilados `*.pyc` y `__pycache__` para el control de versiones.
10. Añade y confirma los cambios en `git` con el mensaje: `Inicializa proyecto uv`
11. Añade la dependencia `pytest` en el grupo _desarrollo_.
12. Añade y confirma los cambios en `git` con el mensaje: `Añade pytest`
13. Crea una nueva rama `dev`.
14. Crea un fichero `src/core.py` con el siguiente contenido:

```python
def fibo(n: int) -> list[int]:
    if n < 2:
        raise ValueError('n debe ser mayor o igual que 2')
    result = [0, 1]
    for value in range(2, n):
        result.append(result[-1] + result[-2])
    return result
```

15. Añade y confirma los cambios en `git` con el mensaje: `Añade código para generar la sucesión de Fibonacci`
16. Cambia a la rama `main`.
17. Mezcla los cambios de la rama `dev` en la rama `main`.
18. Cambia a la rama `dev`.
19. Crea un fichero vacío `tests/__init__.py`
20. Crea un fichero `tests/test_core.py` con el siguiente contenido:

```python
import pytest

from src.core import fibo


@pytest.mark.parametrize(
    'n,expected',
    (
        (2, (0, 1)),
        (3, (0, 1, 1)),
        (4, (0, 1, 1, 2)),
        (5, (0, 1, 1, 2, 3)),
    ),
)
def test_fibo_works(n: int, expected: tuple):
    assert fibo(n) == list(expected)


@pytest.mark.parametrize('n', (0, 1))
def test_fibo_fails_when_n_is_less_than_two(n: int):
    with pytest.raises(ValueError) as err:
        fibo(n)
    assert str(err.value) == 'n debe ser mayor o igual que 2'
```

20. Lanza los tests.
21. Añade y confirma los cambios en `git` con el mensaje: `Añade tests para sucesión de Fibonacci`
22. Cambia a la rama `main`.
23. Crea el fichero `tests/test_core.py` con el siguiente contenido:

```python
# Fichero de tests para comprobar el algoritmo de la sucesión de Fibonacci.
```

24. Añade y confirma los cambios en `git` con el mensaje: `Preparación del fichero de tests`
25. Mezcla los cambios de la rama `dev` en la rama `main`.
26. Resuelve el conflicto en el fichero `tests/test_core.py` dejando ambos cambios (el comentario en la primera línea de la rama `main` y el código restante que viene de la rama `dev`).
27. Añade y confirma los cambios en `git` con el mensaje: `Añade contenido de tests`
28. Añade la dependencia `requests` al proyecto `uv`.
29. Añade y confirma los cambios en `git` con el mensaje: `Añade paquete requests`
30. Cambia a la rama `dev`.
31. Crea un fichero `src/network.py` con el siguiente contenido:

```python
import requests


def get_iespto() -> requests.Response:
    return requests.get('https://iespto.es')
```

32. Añade y confirma los cambios en `git` con el mensaje: `Añade código para escrapear la web del instituto`
33. Crea el fichero `tests/conftest.py` con el siguiente contenido:

```python
import pytest
import requests

from src.network import get_iespto


@pytest.fixture(scope='session')
def response_iespto() -> requests.Response:
    return get_iespto()
```

34. Crea el fichero `tests/test_network.py` con el siguiente contenido:

```python
import requests


def test_iespto_status_code(response_iespto: requests.Response):
    assert response_iespto.status_code == 200


def test_iespto_content(response_iespto: requests.Response):
    assert 'IES Puerto de la Cruz' in response_iespto.text

```

35. Lanza los tests.
36. Añade y confirma los cambios en `git` con el mensaje: `Añade código para testear web del instituto`
37. Cambiar a la rama `main`.
38. Mezcla los cambios de la rama `dev` en la rama `main`.
39. Lanza los tests.
40. Fija la versión de Python a 3.16.
41. Lanza los tests.
42. Deshaz los cambios de `.python-version` mediante comandos `git`.
43. Sincroniza el proyecto `uv`.

## Entrega

1. Comprime el proyecto lanzando el siguiente comando desde la carpeta de trabajo:

```console
zip -r ets.zip . -x "./.venv/*" "*/__pycache__/*" "./ets.zip"
```

2. Sube el fichero `ets.zip` a la entrega correspondiente del aula virtual.
