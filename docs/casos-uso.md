# Casos de Uso: Spring AI en Producción

## 1. Chatbot de Atención al Cliente

Un ejemplo práctico de cómo implementar un chatbot con Spring AI que responda preguntas frecuentes.

```java
@RestController
@RequestMapping("/api/chat")
public class ChatbotController {

    private final ChatClient chatClient;

    public ChatbotController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @PostMapping("/ask")
    public String askQuestion(@RequestBody ChatRequest request) {
        String systemPrompt = "Eres un asistente de soporte técnico amable y útil.";

        return chatClient.prompt()
            .system(systemPrompt)
            .user(request.getQuestion())
            .call()
            .content();
    }
}

record ChatRequest(String question) {}
```

## 2. Generación de Documentación Automática

Tabla comparativa de enfoques para generar documentación:

| Enfoque       | Ventajas              | Desventajas       | Costo      |
| ------------- | --------------------- | ----------------- | ---------- |
| Manual        | Control total         | Muy lento         | Bajo       |
| Plantillas    | Rápido, consistente   | Limitado          | Medio      |
| IA Generativa | Flexibilidad, rapidez | Requiere revisión | Alto       |
| Híbrido       | Balance óptimo        | Más complejo      | Medio-Alto |

=== "Con IA"

    ```java
    @Service
    public class DocumentationGenerator {

        private final ChatClient chatClient;
        private final PromptTemplate promptTemplate;

        public String generateDocs(String classCode) {
            return chatClient.prompt()
                .user("Genera documentación completa en Javadoc para: " + classCode)
                .call()
                .content();
        }
    }
    ```

=== "Plantilla Manual"

    ```java
    /**
     * {@code ClassName}
     *
     * Descripción de la clase...
     *
     * @author Tu Nombre
     * @version 1.0
     */
    public class ClassName {
        // implementación
    }
    ```

## 3. Análisis Sentimental de Comentarios

Procesa y analiza sentimientos de comentarios de usuarios:

```java
@Service
public class SentimentAnalyzer {

    private final ChatClient chatClient;
    private final ObjectMapper objectMapper;

    public SentimentResult analyzeSentiment(String comment) {
        String response = chatClient.prompt()
            .user("Analiza el sentimiento del siguiente comentario: " + comment)
            .user("Responde en JSON con campos: sentiment (positivo/negativo/neutro), score (0-100)")
            .call()
            .content();

        return objectMapper.readValue(response, SentimentResult.class);
    }
}

record SentimentResult(String sentiment, int score) {}
```

!!! warning "Consideraciones de Producción" - Implementa rate limiting para las API calls - Cachea resultados cuando sea posible - Monitorea costos y consumo de tokens - Establece timeouts apropiados

## 4. Búsqueda Semántica con Embeddings

=== "Indexar Documentos"

    ```java
    @Service
    public class DocumentIndexer {

        private final EmbeddingClient embeddingClient;
        private final VectorStore vectorStore;

        public void indexDocuments(List<String> documents) {
            for (String doc : documents) {
                vectorStore.add(
                    List.of(new Document(doc))
                );
            }
        }
    }
    ```

=== "Buscar por Similitud"

    ```java
    @Service
    public class SemanticSearch {

        private final VectorStore vectorStore;

        public List<Document> search(String query) {
            return vectorStore.similaritySearch(query, 5);
        }
    }
    ```

## Flujo de Integración Completo

```mermaid
graph TD
    A[Solicitud del Usuario] -->|Recibe| B[Spring MVC]
    B -->|Procesa| C[ChatClient/Spring AI]
    C -->|Llama| D[Proveedor IA<br/>OpenAI/Azure/Ollama]
    D -->|Retorna| E[Respuesta Procesada]
    E -->|Devuelve| F[Response al Usuario]

    style A fill:#e1f5ff
    style F fill:#c8e6c9
    style C fill:#fff9c4
```

!!! tip "Recomendación Final"
Antes de ir a producción, prueba con diferentes modelos y proveedores para encontrar el balance óptimo entre costo, latencia y calidad.

---

**Enlaces útiles:**

- [Volver a Guía de Spring AI](guia-spring-ia.md)
- [Configuración Detallada](configuracion.md)
- [Volver al Inicio](index.md)
