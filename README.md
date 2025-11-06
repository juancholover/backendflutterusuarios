# BDFlutter - Backend REST API

Backend Spring Boot con API REST para gestionar **Usuarios**. Diseñado para integrarse con una aplicación móvil Flutter.

## 🚀 Características

- ✅ API REST CRUD completa para entidad `Usuario`
- ✅ Base de datos H2 en memoria (fácil desarrollo)
- ✅ CORS habilitado para Flutter
- ✅ Documentación completa de endpoints
- ✅ Spring Boot 3.5.7 + Spring Data JPA

## 📋 Requisitos

- Java 17 o superior
- Maven 3.6+ (incluido wrapper `mvnw`)

## 🏃 Ejecutar el servidor

### Opción 1: Maven Wrapper (recomendado)
```bash
.\mvnw.cmd spring-boot:run
```

### Opción 2: Compilar y ejecutar JAR
```bash
.\mvnw.cmd clean package
java -jar target\BDFlutter-0.0.1-SNAPSHOT.jar
```

El servidor se ejecutará en: **http://localhost:8080**

## 📚 Documentación de API

Ver documentación completa en: **[API_USUARIOS.md](API_USUARIOS.md)**

### Endpoints disponibles

| Método | Endpoint              | Descripción              |
|--------|-----------------------|--------------------------|
| GET    | `/api/usuarios`       | Listar todos los usuarios |
| GET    | `/api/usuarios/{id}`  | Obtener usuario por ID    |
| POST   | `/api/usuarios`       | Crear nuevo usuario       |
| PUT    | `/api/usuarios/{id}`  | Actualizar usuario        |
| DELETE | `/api/usuarios/{id}`  | Eliminar usuario          |

### Ejemplo rápido

**Crear usuario:**
```bash
curl -X POST http://localhost:8080/api/usuarios ^
  -H "Content-Type: application/json" ^
  -d "{\"nombre\":\"Ana García\",\"email\":\"ana@test.com\",\"edad\":25}"
```

**Listar usuarios:**
```bash
curl http://localhost:8080/api/usuarios
```

## 🗄️ Base de Datos

### H2 Console
- URL: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:bdflutterdb`
- Usuario: `sa`
- Contraseña: *(vacío)*

### Modelo de datos

```sql
CREATE TABLE usuarios (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255),
    email VARCHAR(255),
    edad INT
);
```

## 📱 Integración con Flutter

### URLs según plataforma
- **Android Emulator**: `http://10.0.2.2:8080`
- **iOS Simulator**: `http://localhost:8080`
- **Dispositivo físico**: `http://<IP_DE_TU_PC>:8080`

### Código Dart de ejemplo

Ver archivo `API_USUARIOS.md` para código completo de:
- Modelo `Usuario`
- Servicio `ApiService`
- Ejemplos de uso

## 🛠️ Estructura del Proyecto

```
BDFlutter/
├── src/main/java/upeu/edu/pe/BDFlutter/
│   ├── BdFlutterApplication.java     # Clase principal
│   ├── model/
│   │   └── Usuario.java               # Entidad JPA
│   ├── repository/
│   │   └── UsuarioRepository.java     # Repositorio JPA
│   └── controller/
│       └── UsuarioController.java     # Controlador REST
├── src/main/resources/
│   └── application.properties         # Configuración
├── API_USUARIOS.md                    # Documentación API
├── README.md                          # Este archivo
└── pom.xml                            # Dependencias Maven
```

## 🔧 Configuración

Edita `src/main/resources/application.properties` para personalizar:

```properties
# Cambiar puerto (default: 8080)
server.port=8080

# Base de datos H2
spring.datasource.url=jdbc:h2:mem:bdflutterdb
spring.jpa.hibernate.ddl-auto=update
```

## 📝 Notas

- **Persistencia**: Los datos se pierden al reiniciar (H2 in-memory)
- Para producción, cambiar a MySQL/PostgreSQL
- CORS habilitado para desarrollo (`@CrossOrigin(origins = "*")`)

## 🤝 Soporte

Para más detalles sobre los endpoints y ejemplos de integración Flutter, consulta **[API_USUARIOS.md](API_USUARIOS.md)**.
