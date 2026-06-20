# Configuración de Spring AI

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Java 17+**
- **Spring Boot 3.0+**
- **Maven 3.6+** o **Gradle 7.0+**
- **Una API key** de tu proveedor de IA preferido

!!! warning "Seguridad"
Nunca incluyas API keys directamente en el código. Usa variables de entorno o archivos de configuración protegidos.

## Paso 1: Crear un Proyecto Spring Boot

```bash
# Usando Spring Boot CLI
spring boot new my-ai-app --from org.springframework.boot:spring-boot-starter-web

# O descargar desde https://start.spring.io/
```

## Paso 2: Agregar Dependencias

=== "Maven (pom.xml)"

    ```xml
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
            <version>0.8.0</version>
        </dependency>
    </dependencies>
    ```

=== "Gradle (build.gradle)"

    ```gradle
    plugins {
        id 'java'
        id 'org.springframework.boot' version '3.2.0'
    }

    dependencies {
        implementation 'org.springframework.boot:spring-boot-starter-web'
        implementation 'org.springframework.ai:spring-ai-openai-spring-boot-starter:0.8.0'
    }
    ```

## Paso 3: Configurar Propiedades

Crea `application.yml`:

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      base-url: https://api.openai.com/v1
      model: gpt-4-turbo
      temperature: 0.7
```

O usando `application.properties`:

```properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.model=gpt-4-turbo
spring.ai.openai.temperature=0.7
```

## Paso 4: Variables de Entorno

=== "Windows (PowerShell)"

    ```powershell
    $env:OPENAI_API_KEY = "sk-tu-api-key-aqui"
    ```

=== "Linux/Mac (Bash)"

    ```bash
    export OPENAI_API_KEY="sk-tu-api-key-aqui"
    ```

## Paso 5: Crear Bean de ChatClient

```java
@Configuration
public class AiConfiguration {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        return builder.build();
    }
}
```

## Verificar la Instalación

```bash
mvn spring-boot:run
```

Si todo está configurado correctamente, la aplicación iniciará sin errores.

!!! tip "Dato Útil"
Consulta la sección de [Guía de Spring AI](guia-spring-ia.md) para entender mejor los componentes principales antes de comenzar.

---

Siguiente: [Casos de Uso →](casos-uso.md)
