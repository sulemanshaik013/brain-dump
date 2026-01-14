# Spring Boot

Spring Boot application setup, version compatibility and repository hygiene.

## Version compatibility

Minimum Java version per Spring Boot line (Spring Cloud release train in parentheses):

| Spring Boot | Spring Cloud release train | Minimum Java |
| --- | --- | --- |
| 3.5.x | 2025.0.x (Northfields) | 17 |
| 3.4.x | 2024.0.x (Moorgate) | 17 |
| 3.2.x, 3.3.x | 2023.0.x (Leyton) | 17 |
| 3.0.x, 3.1.x | 2022.0.x (Kilburn) | 17 |
| 2.6.x, 2.7.x | 2021.0.x (Jubilee) | 8 |

The Spring Cloud train must match the Boot version; mixing trains is a common cause of `NoSuchMethodError` at startup.
