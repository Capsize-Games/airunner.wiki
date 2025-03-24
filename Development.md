# Installation

[See installation page for detailed instructions](https://github.com/Capsize-Games/airunner/wiki/Installation-instructions#%EF%B8%8F-source-installation)

# Environment Variables

These environment variables control the behavior of AI Runner. Be sure to set them appropriately before launching the application. Everything here is optional.

---

### **AIRUNNER_DATABASE_URL**
- **Values:** A valid database URL string  
- **Example:** `sqlite:////home/someUser/Desktop/airunner.db`  
- **Description:** Path to the SQLite database or another supported DB.

---

### **AIRUNNER_USE_LOCAL_LLM**
- **Values:** `0` | `1`  
- **Example:** `1`  
- **Description:** Enables (`1`) or disables (`0`) use of a local LLM model.

---

### **AIRUNNER_USE_OPENROUTER**
- **Values:** `0` | `1`  
- **Example:** `0`  
- **Description:** Enables (`1`) or disables (`0`) use of OpenRouter API for LLM access.

---

### **AIRUNNER_OPENROUTER_API_KEY**
- **Values:** A valid OpenRouter API key  
- **Example:** `sk-...`  
- **Description:** Required when `AIRUNNER_USE_OPENROUTER` is enabled.

---

### **AIRUNNER_LLM_MODEL**
- **Values:** Model identifier string  
- **Example:** `mistralai/mistral-7b-instruct:free`  
- **Description:** The LLM model to use for generation (local or remote).

---

### **AIRUNNER_PERFORM_ANALYSIS**
- **Values:** `0` | `1`  
- **Example:** `1`  
- **Description:** Enables additional analysis features if set to `1`.

---

### **AIRUNNER_PRINT_LLM_SYSTEM_PROMPT**
- **Values:** `0` | `1`  
- **Example:** `0`  
- **Description:** If `1`, the system prompt will be printed for debugging or transparency.

---

### **DISCORD_TOKEN**
- **Values:** A valid Discord bot token  
- **Example:** `<REDACTED>`  
- **Description:** Required for running the AI Runner Discord bot integration.

---

### **DISCORD_APPLICATION_ID**
- **Values:** A valid Discord application ID  
- **Example:** `123456789012345678`  
- **Description:** Identifies your Discord application.

---

### **DISCORD_PUBLIC_KEY**
- **Values:** A valid public key  
- **Example:** `<REDACTED>`  
- **Description:** Used for validating interactions with Discord.

---

### **AIRUNNER_DISCORD_URL**
- **Values:** A valid invite or webhook URL  
- **Example:** `https://discord.gg/example`  
- **Description:** The Discord URL used for bot communication or user support.

---

### **AIRUNNER_MESSAGE_BACKEND**
- **Values:** JSON string describing the backend config  
- **Example:** `{"type":"rabbitmq","url":"localhost","port":5672,"username":"guest","password":"guest"}`  
- **Description:** Specifies the messaging backend configuration for communication between AI Runner components.

---

## Notes
- All values must be set in your environment or a `.env` file before running AI Runner.
- Be careful not to share sensitive tokens or API keys publicly.
