# Python basics

Python language core, typed data classes, protocols and the standard tooling. Written from a Java developer's point of view.

## Official documentation

- [The Python Tutorial](https://docs.python.org/3/tutorial/) - start here; sections 4-9 cover the language itself.
- [dataclasses](https://docs.python.org/3/library/dataclasses.html) - the closest equivalent to Java records.
- [typing.Protocol and ABC](https://docs.python.org/3/library/typing.html#typing.Protocol) - structural typing (`Protocol`) vs nominal interfaces (`ABC`).
- [uv](https://docs.astral.sh/uv/) - dependency and environment management; the closest equivalent to Maven.
- [pytest](https://docs.pytest.org/) - the default test runner.

## Java to Python mapping

| Java | Python |
| --- | --- |
| `record` / POJO | `@dataclass` |
| `interface` | `Protocol` (structural) or `ABC` (nominal) |
| Maven / `pom.xml` | `uv` with `pyproject.toml` |
| JUnit | `pytest` |
| `Optional<T>` | `Optional[X]` / `X \| None` |
| Generics `<T>` | `TypeVar` / PEP 695 type parameters |
