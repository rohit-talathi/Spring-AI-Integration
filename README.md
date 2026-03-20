# 📘 Spring AI + Ollama Chat Model Integration

## 🚀 Overview

This project demonstrates a simple integration of **Spring AI** with **Ollama (offline LLM)** to generate responses using a REST API.

The application exposes an endpoint where users can send a message and receive an AI-generated response.

---

## 🛠️ Tech Stack

* Java 17+
* Spring Boot
* Spring AI
* Ollama (Local LLM)

---

## ⚙️ Prerequisites

### 1. Install Ollama

Download and install Ollama from the official website.

### 2. Run a Model

Start a model (example: llama3)

```bash
ollama run llama3
```

---

## ⚙️ Configuration

Add the following in `application.yml`:

```yaml
spring:
  ai:
    ollama:
      base-url: http://localhost:11434
      chat:
        model: llama3
```

---

## 📂 Project Structure

```
com.springai.demo
 ├── MyController.java
```

---

## 📌 Controller Code

```java
package com.springai.demo;

import java.util.Map;

import org.springframework.ai.ollama.OllamaChatModel;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

@RestController
public class MyController {

    private final OllamaChatModel chatModel;

    @Autowired
    public MyController(OllamaChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generate")
    public Map<String, String> generate(
        @RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {

        return Map.of("generation", this.chatModel.call(message));
    }
}
```

---

## 🌐 API Usage

### 🔹 Endpoint

```
GET /ai/generate
```

### 🔹 Query Parameter

| Name    | Type   | Description  |
| ------- | ------ | ------------ |
| message | String | Input prompt |

---

### 🔹 Example Request

```bash
curl "http://localhost:8080/ai/generate?message=What is Spring Boot?"
```

---

### 🔹 Example Response

```json
{
  "generation": "Spring Boot is a Java framework used to build applications quickly..."
}
```

---

## 🧠 How It Works

1. User sends request to `/ai/generate`
2. Controller receives input message
3. `OllamaChatModel` sends request to local Ollama server
4. Ollama processes using LLM (e.g., llama3)
5. Response is returned as JSON

---



