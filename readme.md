# Reporte de Vulnerabilidad encontrada
## Inyección SQL.
### Vulnerabilidad.
La vulnerabilidad encontrada: la posibilidad de una Inyección SQL en un campo del formulario de registro de la web.
### Resumen tabla
| Vulnerabilidad | Severidad | CVSS | Impacto |
|--------------|-----------|------|---------|
| Inyección SQL | Crítica | 9.8 | Alto |
| XSS Reflejado | Alta | 7.5 | Medio |
| Https | Media | 4.5 | Bajo |

### Código PoCs
```SQL
Select * from user where id=`1`or ´1´=1. "Modo código PoCs"
```
**Referencia**: [Inyección]
(https://upload.wikimedia.org/wikipedia/commons/d/d7/Cristiano_Ronaldo_playing_for_Al_Nassr_FC_against_Persepolis%2C_September_2023_%28cropped%29.jpg)