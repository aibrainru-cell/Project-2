# Полный анализ: Почему ИИ агент отсутствует в локальном запуске n8n

## Резюме

ИИ агент (AI Assistant и AI Builder) в n8n является **Enterprise-функцией**, требующей активной лицензии. В локальной разработке без лицензии эти функции недоступны по умолчанию.

---

## 1. Архитектура ИИ функций в n8n

### 1.1 Типы ИИ функций

n8n имеет три основных ИИ функции:

1. **AI Assistant** (`feat:aiAssistant`) - ИИ помощник для работы с воркфлоу
2. **Ask AI** (`feat:askAi`) - функция "Спроси ИИ"
3. **AI Builder** (`feat:aiBuilder`) - ИИ для построения воркфлоу

### 1.2 Код реализации

**Файлы:**
- `packages/cli/src/services/ai.service.ts` - основной сервис AI Assistant
- `packages/cli/src/services/ai-workflow-builder.service.ts` - сервис AI Builder
- `packages/@n8n/ai-workflow-builder.ee/` - Enterprise модуль для построения воркфлоу
- `packages/cli/src/controllers/ai.controller.ts` - контроллеры API

---

## 2. Система лицензирования

### 2.1 Проверка лицензии

**Ключевой код:** `packages/cli/src/license.ts`

```typescript
isAiAssistantEnabled() {
    return this.isLicensed(LICENSE_FEATURES.AI_ASSISTANT);
}

isLicensed(feature: BooleanLicenseFeature) {
    return this.manager?.hasFeatureEnabled(feature) ?? false;
}
```

**Константы лицензий:** `packages/@n8n/constants/src/index.ts`
```typescript
export const LICENSE_FEATURES = {
    AI_ASSISTANT: 'feat:aiAssistant',
    ASK_AI: 'feat:askAi',
    AI_CREDITS: 'feat:aiCredits',
    AI_BUILDER: 'feat:aiBuilder',
} as const;
```

### 2.2 Инициализация AI Service

**Файл:** `packages/cli/src/services/ai.service.ts`

```typescript
async init() {
    const aiAssistantEnabled = this.licenseService.isAiAssistantEnabled();
    
    if (!aiAssistantEnabled) {
        return; // Выход, если лицензия отсутствует
    }
    
    // Требуется лицензионный сертификат
    const licenseCert = await this.licenseService.loadCertStr();
    const consumerId = this.licenseService.getConsumerId();
    const baseUrl = this.globalConfig.aiAssistant.baseUrl;
    
    this.client = new AiAssistantClient({
        licenseCert,
        consumerId,
        n8nVersion: N8N_VERSION,
        baseUrl,
        logLevel,
    });
}
```

**Вывод:** Без активной лицензии `isAiAssistantEnabled()` возвращает `false`, и клиент не инициализируется.

---

## 3. Настройка для фронтенда

### 3.1 Проверка доступности

**Файл:** `packages/cli/src/services/frontend.service.ts`

```typescript
const isAiAssistantEnabled = this.license.isAiAssistantEnabled();
const isAiBuilderEnabled = this.license.isLicensed(LICENSE_FEATURES.AI_BUILDER);

if (isAiAssistantEnabled) {
    this.settings.aiAssistant.enabled = isAiAssistantEnabled;
    this.settings.aiAssistant.setup =
        !!this.globalConfig.aiAssistant.baseUrl || 
        !!process.env.N8N_AI_ANTHROPIC_KEY;
}

if (isAiBuilderEnabled) {
    this.settings.aiBuilder.enabled = isAiBuilderEnabled;
    this.settings.aiBuilder.setup =
        !!this.globalConfig.aiAssistant.baseUrl || 
        !!this.globalConfig.aiBuilder.apiKey;
}
```

**Условия активации:**
1. ✅ Лицензия должна быть активна (`isAiAssistantEnabled()` или `isAiBuilderEnabled()`)
2. ✅ Должен быть настроен `baseUrl` или API ключ

### 3.2 Фронтенд проверка

**Файл:** `packages/frontend/editor-ui/src/app/stores/settings.store.ts`

```typescript
const isAiAssistantEnabled = computed(
    () => settings.value.aiAssistant?.enabled && 
          settings.value.aiAssistant?.setup,
);

const isAiBuilderEnabled = computed(
    () => settings.value.aiBuilder?.enabled && 
          settings.value.aiBuilder?.setup,
);
```

**Вывод:** Фронтенд показывает ИИ функции только если:
- Лицензия активна (`enabled: true`)
- Настроена конфигурация (`setup: true`)

---

## 4. Конфигурация

### 4.1 Переменные окружения

**Файл:** `packages/@n8n/config/src/configs/ai.config.ts`
```typescript
@Config
export class AiConfig {
    /** Whether AI features are enabled. */
    @Env('N8N_AI_ENABLED')
    enabled: boolean = false; // По умолчанию отключено
}
```

**Файл:** `packages/@n8n/config/src/configs/ai-assistant.config.ts`
```typescript
@Config
export class AiAssistantConfig {
    /** Base URL of the AI assistant service */
    @Env('N8N_AI_ASSISTANT_BASE_URL')
    baseUrl: string = ''; // По умолчанию пусто
}
```

**Файл:** `packages/@n8n/config/src/configs/ai-builder.config.ts`
```typescript
@Config
export class AiBuilderConfig {
    @Env('N8N_AI_BUILDER_API_KEY')
    apiKey: string = ''; // По умолчанию пусто
}
```

### 4.2 Значения по умолчанию

**Файл:** `packages/cli/src/services/frontend.service.ts`
```typescript
aiAssistant: {
    enabled: false,
    setup: false,
},
aiBuilder: {
    enabled: false,
    setup: false,
},
```

---

## 5. Почему ИИ агент недоступен в локальном запуске

### 5.1 Основные причины

#### Причина 1: Отсутствие лицензии
- **Проблема:** В локальной разработке нет активной Enterprise лицензии
- **Код:** `license.isAiAssistantEnabled()` возвращает `false`
- **Результат:** Функции не активируются

#### Причина 2: Нет настройки сервиса
- **Проблема:** Даже с лицензией требуется `baseUrl` или API ключи
- **Требования:**
  - `N8N_AI_ASSISTANT_BASE_URL` - URL сервиса AI Assistant
  - `N8N_AI_ANTHROPIC_KEY` - ключ Anthropic (альтернатива)
  - `N8N_AI_BUILDER_API_KEY` - ключ для AI Builder

#### Причина 3: Зависимость от внешнего сервиса
- **Проблема:** AI Assistant требует подключения к внешнему сервису n8n
- **Код:** Используется `AiAssistantClient` из `@n8n_io/ai-assistant-sdk`
- **Требования:** 
  - Лицензионный сертификат
  - Consumer ID
  - Base URL сервиса

### 5.2 Специальный случай: E2E тесты

**Файл:** `packages/cli/src/config/index.ts`
```typescript
if (inE2ETests) {
    process.env.N8N_AI_ENABLED = 'true';
}
```

**Вывод:** В E2E тестах ИИ функции могут быть включены, но это не влияет на обычную локальную разработку.

---

## 6. Лицензионная модель

### 6.1 Enterprise License

**Файл:** `LICENSE_EE.md`

> "This software and associated documentation files (the "Software") may only be used in production, if you (and any entity that you represent) hold a valid n8n Enterprise license corresponding to your usage."

> "Notwithstanding the foregoing, you may copy and modify the Software for development and testing purposes, without requiring a subscription."

**Вывод:** 
- Для production требуется Enterprise лицензия
- Для разработки и тестирования лицензия не требуется, **НО** функции остаются недоступными без активной лицензии

### 6.2 Fair-Code модель

**Файл:** `README.md`

> "n8n is fair-code distributed under the Sustainable Use License and n8n Enterprise License."

**Особенности:**
- Исходный код доступен
- Можно развернуть локально
- Enterprise функции требуют лицензию

---

## 7. Решения для локальной разработки

### 7.1 Вариант 1: Получить Enterprise лицензию

**Шаги:**
1. Связаться с n8n: `license@n8n.io`
2. Получить лицензионный сертификат
3. Настроить переменные окружения:
   ```bash
   N8N_AI_ENABLED=true
   N8N_AI_ASSISTANT_BASE_URL=https://ai-assistant.n8n.io
   # Или использовать Anthropic напрямую:
   N8N_AI_ANTHROPIC_KEY=your_key_here
   ```

### 7.2 Вариант 2: Использовать LangChain ноды напрямую

**Альтернатива:** Использовать LangChain ноды без AI Assistant/Builder

**Доступные ноды:**
- `packages/@n8n/nodes-langchain/` - LangChain интеграция
- AI Agent, LLM Chain, Vector Store и др.

**Преимущества:**
- Не требуют лицензии
- Полный контроль над ИИ воркфлоу
- Работают локально

### 7.3 Вариант 3: Модификация кода (для разработки)

**Внимание:** Только для локальной разработки, не для production!

Можно временно обойти проверку лицензии в коде:

```typescript
// packages/cli/src/services/ai.service.ts
async init() {
    // Временно: всегда возвращать true для разработки
    const aiAssistantEnabled = true; // Вместо this.licenseService.isAiAssistantEnabled();
    
    if (!aiAssistantEnabled) {
        return;
    }
    // ... остальной код
}
```

**⚠️ Предупреждение:** Это нарушает лицензионное соглашение для production использования!

---

## 8. Технические детали

### 8.1 Зависимости

**Пакеты:**
- `@n8n_io/ai-assistant-sdk` - SDK для AI Assistant
- `@n8n_io/license-sdk` - SDK для управления лицензиями
- `@n8n/ai-workflow-builder.ee` - Enterprise модуль

### 8.2 Архитектура

```
┌─────────────────┐
│  Frontend UI    │
│  (Vue.js)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ FrontendService │ ◄─── Проверяет лицензию
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   License       │ ◄─── Проверяет LicenseManager
│   Service       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ LicenseManager  │ ◄─── Требует активную лицензию
│ (@n8n_io/...)   │
└─────────────────┘

┌─────────────────┐
│   AiService      │ ◄─── Инициализируется только
│   /              │      при наличии лицензии
│ AiBuilderService │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ AiAssistantClient│ ◄─── Подключается к внешнему
│ (@n8n_io/...)    │      сервису n8n
└─────────────────┘
```

---

## 9. Выводы

### 9.1 Основная причина

**ИИ агент отсутствует в локальном запуске потому что:**

1. ✅ **Требуется Enterprise лицензия** - функции `feat:aiAssistant` и `feat:aiBuilder` являются лицензионными
2. ✅ **Нет активной лицензии** - в локальной разработке `LicenseManager` не находит валидную лицензию
3. ✅ **Проверка лицензии блокирует инициализацию** - `isAiAssistantEnabled()` возвращает `false`
4. ✅ **Требуется внешний сервис** - даже с лицензией нужен `baseUrl` или API ключи

### 9.2 Альтернативы

1. **LangChain ноды** - работают без лицензии, полный контроль
2. **Enterprise лицензия** - для production использования
3. **Модификация кода** - только для локальной разработки (нарушает лицензию для production)

### 9.3 Рекомендации

- **Для разработки:** Используйте LangChain ноды напрямую
- **Для production:** Получите Enterprise лицензию
- **Для тестирования:** Используйте E2E тестовую конфигурацию

---

## 10. Ссылки на код

### Ключевые файлы:

1. **Лицензирование:**
   - `packages/cli/src/license.ts` - проверка лицензий
   - `packages/@n8n/constants/src/index.ts` - константы лицензий

2. **ИИ сервисы:**
   - `packages/cli/src/services/ai.service.ts` - AI Assistant
   - `packages/cli/src/services/ai-workflow-builder.service.ts` - AI Builder

3. **Конфигурация:**
   - `packages/@n8n/config/src/configs/ai.config.ts`
   - `packages/@n8n/config/src/configs/ai-assistant.config.ts`
   - `packages/@n8n/config/src/configs/ai-builder.config.ts`

4. **Фронтенд:**
   - `packages/cli/src/services/frontend.service.ts` - настройки для UI
   - `packages/frontend/editor-ui/src/app/stores/settings.store.ts` - проверка доступности

5. **Документация:**
   - `README.md` - общая информация
   - `LICENSE_EE.md` - Enterprise лицензия
   - `CONTRIBUTING.md` - руководство по разработке

---

**Дата анализа:** 2024
**Версия n8n:** Текущая (из репозитория)

