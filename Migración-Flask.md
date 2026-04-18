## Matriz de Decisión

| Módulo              | Consumo de Recursos | Frecuencia de Cambio | Acoplamiento | Decisión              |
|--------------------|--------------------|----------------------|-------------|-----------------------|
| Autenticación      | Bajo               | Bajo                 | Alto        | Mantener en monolito  |
| Gestión de saldo   | Medio              | Medio                | Alto        | Mantener en monolito  |
| Lógica de juego    | Alto               | Alto                 | Bajo        | Estrangular (Flask)   |

## Justificación

El módulo seleccionado para aplicar el Strangler Pattern es la **lógica de juego (casino)**.

Este módulo presenta:

- **Alto consumo de recursos**, debido a la generación constante de resultados aleatorios y cálculo de premios.
- **Alta frecuencia de cambio**, ya que los juegos suelen modificarse o balancearse constantemente.
- **Bajo acoplamiento**, porque puede operar de forma independiente recibiendo una apuesta y devolviendo un resultado.

Problema actual:
La lógica de juego ejecutándose dentro del monolito puede bloquear el servidor, afectando otras funcionalidades como autenticación o consultas de saldo.

Solución:
Migrar esta lógica a un microservicio en Flask permite:
- Escalar independientemente
- Aislar fallos
- Mejorar rendimiento general del sistema

## Arquitectura (Strangler Pattern)

```mermaid
graph TD

User --> Nginx

Nginx -->|/api/v1| Django
Nginx -->|/api/v2/play| Flask

Django --> DB[(Base de Datos)]
Flask --> DB


---

# IMPACTO ESPERADO

## Impacto en el Sistema

- Reducción de carga en el monolito
- Mejora en tiempos de respuesta
- Escalabilidad independiente del módulo de juego
- Mayor resiliencia ante fallos