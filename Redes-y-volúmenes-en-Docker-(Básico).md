## 4. Redes y Volúmenes en Docker (Básico)
*Contribución continuación del manual práctico*

### 4.1 Redes en Docker - Conceptos Esenciales

#### 🔗 4.1.1 Redes por defecto de Docker

```bash
# Ver las redes disponibles
docker network ls

# Salida típica:
# NETWORK ID     NAME      DRIVER    SCOPE
# abc123def456   bridge    bridge    local  <- Red por defecto
# 789ghi012jkl   host      host      local
# 345mno678pqr   none      null      local