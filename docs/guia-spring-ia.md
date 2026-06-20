# Guía Completa de Spring AI

## Introducción

Spring AI proporciona una abstracción que permite trabajar con diferentes proveedores de IA de manera uniforme. En esta guía exploraremos los conceptos fundamentales.

## Componentes Principales

| Componente      | Descripción                       | Uso Principal                        |
| --------------- | --------------------------------- | ------------------------------------ |
| ChatClient      | Cliente para interactuar con LLMs | Conversaciones y prompts             |
| EmbeddingClient | Genera embeddings de texto        | Búsqueda semántica                   |
| VectorStore     | Almacena y recupera embeddings    | RAG (Retrieval Augmented Generation) |
| PromptTemplate  | Plantillas de prompts             | Construcción dinámica de prompts     |
| OutputParser    | Parsea respuestas del LLM         | Extracción de datos estructurados    |

!!! note "Nota Importante"
Todos estos componentes están diseñados para funcionar con inyección de dependencias de Spring, facilitando la integración en aplicaciones existentes.

## Configuración Básica

=== "Gradle"

    ```gradle
    dependencies {
        implementation 'org.springframework.ai:spring-ai-openai-spring-boot-starter:0.8.0'
    }
    ```

=== "Maven"

    ```xml
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
        <version>0.8.0</version>
    </dependency>
    ```

## Primer Hola Mundo

```java
@RestController
public class AiController {

    private final ChatClient chatClient;

    public AiController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @GetMapping("/ai/hello")
    public String hello() {
        return chatClient.prompt()
            .user("¿Hola, cómo funciona Spring AI?")
            .call()
            .content();
    }
}
```

## Flujo de Trabajo Típico

```
1. Preparar el prompt
   ↓
2. Enviar a través de ChatClient
   ↓
3. Recibir respuesta del LLM
   ↓
4. Procesar la respuesta
   ↓
5. Retornar al usuario
```

!!! tip "Consejo"
Para proyectos de producción, considera implementar cachés para las respuestas frecuentes y monitorear el costo de las llamadas a la API.

Para ver ejemplos prácticos, consulta la sección de [Casos de Uso](casos-uso.md).

---

Siguiente: [Configuración →](configuracion.md)
