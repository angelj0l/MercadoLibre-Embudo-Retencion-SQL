# MercadoLibre: análisis de embudo de conversión y retención con SQL

Análisis hecho en SQL (PostgreSQL) para el equipo de Crecimiento y Retención de un e-commerce. Responde dos preguntas: **¿en qué etapa se pierden más usuarios?** y **¿qué tan bien se retienen a lo largo del tiempo?**

**Herramientas:** SQL (PostgreSQL): CTEs, JOINs, `CASE WHEN`, `DATE_TRUNC`, `TO_CHAR`.
**Periodo:** 1 de enero al 31 de agosto de 2025, 10 países.
**Código:** [`queries.sql`](queries.sql)

---

## 1. Embudo de conversión

Usuarios únicos por etapa y conversión acumulada sobre los usuarios que llegaron por primera vez (`first_visit` = 100 %):

| Etapa | Usuarios | Conversión acumulada |
|---|---|---|
| Primera visita | 1.199 | 100 % |
| Vista de producto | 922 | 76,9 % |
| Agregar al carrito | 132 | 11,0 % |
| Iniciar checkout | 48 | 4,0 % |
| Datos de envío | 29 | 2,4 % |
| Datos de pago | 25 | 2,1 % |
| **Compra** | **15** | **1,25 %** |

- La **mayor caída** está entre ver un producto y agregarlo al carrito: se pierde el **85,7 %** de los usuarios (de 76,9 % a 11,0 %). La segunda mayor es de carrito a checkout (-63,6 %).
- El patrón se repite en 9 de los 10 países, lo que sugiere un problema del proceso y no de un mercado específico.
- **Cuidado con los datos por país:** hay entre 21 y 292 usuarios por país y entre 0 y 6 compras. Por ejemplo, las mejores tasas (Uruguay y Bolivia) vienen de **una sola compra** cada una, y el 0 % de Colombia, Ecuador y Paraguay es compatible con el azar. Antes de tomar decisiones por país hay que revisar tracking y tamaño de muestra.

## 2. Retención por cohortes de registro

Usuarios activos en o después del día X, sobre el total de la cohorte:

| Cohorte | D7 | D14 | D21 | D28 |
|---|---|---|---|---|
| Ene a Jul 2025 | 86 a 88 % | 54 a 57 % | 23 a 27 % | 2 a 3 % |
| Ago 2025 | 70,8 % | 29,7 % | 7,5 % | 0,2 % |

- La retención cae rápido y de forma constante: **D7 ~85 %, D14 ~52 %, D21 ~23 % y D28 apenas 2 a 3 %**.
- La mayor pérdida relativa ocurre en la ventana **D14 a D21**.
- Por país, Brasil y México retienen mejor al inicio (D7 de 87,2 % y 86,1 %), y Perú y México lideran en D28 (3,2 % y 3,1 %). Colombia y Chile quedan más rezagados en D28 (1,6 % y 1,7 %).
- La cohorte de **agosto** rompe el patrón, pero probablemente está **incompleta**: los datos llegan hasta el 31 de agosto, así que esos usuarios aún no tienen la ventana completa de 28 días. No debe usarse como referencia.

---

## Recomendaciones

1. **Mejorar primero el paso de vista de producto a carrito**, la palanca con más efecto en cascada sobre las etapas siguientes (presentación del producto, llamadas a la acción, precios visibles, señales de confianza).
2. **Concentrar las acciones de retención en D14 a D21**, donde ocurre la mayor pérdida relativa.
3. **Validar tracking y tamaño de muestra** de los países con 0 % de conversión antes de sacar conclusiones.

## Limitaciones

- El embudo cuenta a los usuarios que realizaron cada evento en el periodo, **sin verificar el orden** entre etapas.
- "Retenido" significa haber tenido actividad en o después del día X, no actividad continua.
- La muestra es pequeña (1.199 usuarios y 15 compras), así que las cifras del embudo son orientativas.

---

## Estructura del repositorio

```
MercadoLibre-Embudo-Retencion-SQL/
├── README.md
└── queries.sql
```

Los datos provienen del programa Data Analyst de TripleTen y no se incluyen en este repositorio.

---

**Autor:** Ángel José Oyola Linares · [LinkedIn](https://www.linkedin.com/in/angel-oyola) · angeljol2011@gmail.com
