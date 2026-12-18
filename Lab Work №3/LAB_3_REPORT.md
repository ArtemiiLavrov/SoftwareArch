# Лабораторная работа №3. Принципы проектирования на уровне методов и классов

## Титульный блок

| Поле | Значение |
|---|---|
| **Учащийся** | Лавров Артемий Павлович |
| **Группа** | РИС-23-2 |
| **Вариант** | Собственная тема ВКР – tAInder |
| **Ссылка на работу №1** | [Лабораторная работа №1](https://github.com/ArtemiiLavrov/SoftwareArch/pull/2) |
| **Ссылка на работу №2** | [Лабораторная работа №2](https://github.com/ArtemiiLavrov/SoftwareArch/pull/3) |
| **Хранилище** | [SoftwareArch](https://github.com/ArtemiiLavrov/SoftwareArch) |
| **Выбранный вариант использования** | UC-05 [FR-05] Выполнять ИИ-анализ тендера |

**Тема** – использование принципов проектирования на уровне методов и классов.

**Цель** – получить опыт проектирования и реализации модулей с использованием принципов KISS, YAGNI, DRY, SOLID и других.

---

## Краткое описание выбранного варианта использования

Специалист отдела закупок запускает ИИ-анализ тендера. Система анализирует документацию с учётом профиля и критериев оценки, выявляет риски и сохраняет результат. Сценарий выбран из-за объёма бизнес-логики и взаимодействия Tainder.Api и Tainder.Worker.

---

## Оглавление

1. [Диаграмма контейнеров](#1-диаграмма-контейнеров)
2. [Диаграмма компонентов](#2-диаграмма-компонентов)
3. [Диаграмма последовательности](#3-диаграмма-последовательности)
4. [Модель базы данных](#4-модель-базы-данных)
5. [Применение основных принципов разработки](#5-применение-основных-принципов-разработки)
6. [Дополнительные принципы разработки](#6-дополнительные-принципы-разработки)

---

## 1. Диаграмма контейнеров

На диаграмме контейнеров из ЛР №2 выделены Web, Tainder.Api, Tainder.Worker, PostgreSQL, MinIO и внешний сервис ИИ-инференса, участвующие в выполнении UC-05.

![Диаграмма контейнеров](./docs/c4/02-containers.png)

[Исходник Draw.io](./docs/c4/02-containers.drawio)

Для детализации выбраны Tainder.Api и Tainder.Worker. API регистрирует запрос, а Worker выполняет анализ в фоне.

---

## 2. Диаграмма компонентов

На диаграммах компонентов из ЛР №2 выделены и пронумерованы компоненты, участвующие в UC-05.

**Tainder.Api**

![Диаграмма компонентов API](./docs/c4/03-components-api.png)

[Исходник Draw.io](./docs/c4/03-components-api.drawio)

**Tainder.Worker**

![Диаграмма компонентов Worker](./docs/c4/04-components-worker.png)

[Исходник Draw.io](./docs/c4/04-components-worker.drawio)

| № | Компонент | Роль | Функциональное требование | Файл с кодом |
|---|---|---|---|---|
| [1] | HTTP API | Программный интерфейс | FR-05, FR-08 | [TendersController.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Api/Controllers/TendersController.cs) |
| [2] | Доступ и учётные записи | Контроль доступа | FR-12 | [TenderAccessPolicy.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderAccessPolicy.cs) |
| [3] | Управление закупками | Прикладная служба | FR-05, FR-08 | [RequestTenderAnalysisUseCase.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/Tenders/RequestTenderAnalysisUseCase.cs), [TenderQueryService.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderQueryService.cs) |
| [4] | Доступ к данным | Хранилище | – | [ITainderDbContext.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/Data/ITainderDbContext.cs) |
| [5] | Worker | Фоновая служба | FR-05 | [Worker.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Worker/Worker.cs) |
| [6] | Обработка анализа | Прикладная служба | FR-05, FR-06 | [TenderEvaluationProcessor.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderEvaluationProcessor.cs), [TenderProcessingCoordinator.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderProcessingCoordinator.cs), [MethodologyService.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/MethodologyService.cs) |
| [7] | Подготовка документов | Прикладная служба | FR-05 | [DocumentPreparationService.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/DocumentPreparationService.cs) |
| [8] | ИИ-анализ и расчёт | Прикладная служба и предметная область | FR-05, FR-06 | [TenderAiAnalyzer.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderAiAnalyzer.cs), [TenderScoringService.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Application/Scoring/TenderScoringService.cs), [TenderScoringEngine.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Application/Scoring/TenderScoringEngine.cs) |
| [9] | Результаты и PDF | Прикладная служба | FR-08 | [TenderEvaluationWriter.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderEvaluationWriter.cs), [TenderReportService.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderReportService.cs) |
| [10] | Доступ к данным | Хранилище | – | [TainderDbContext.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/Data/TainderDbContext.cs) |
| [11] | Инфраструктурные адаптеры | Интеграции | FR-05 | [OpenAiCompatibleLlmProvider.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/Llm/OpenAiCompatibleLlmProvider.cs) |

---

## 3. Диаграмма последовательности

Диаграмма показывает три этапа UC-05. Клиент запускает анализ методом `analyzeTender()` из файла [tenderDocumentActions.ts](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/web/src/features/tenders/tenderDocumentActions.ts).

![Диаграмма последовательности](./docs/sequence.png)

[Исходник Draw.io](./docs/sequence.drawio)

**Пояснения к сценарию**

API проверяет доступ и состояние закупки, возвращает HTTP 404 или 409 при невозможности запуска, иначе сохраняет запрос и возвращает HTTP 202. Worker получает задание, подготавливает документы и выполняет анализ. При невозможности извлечь текст из документов система фиксирует необходимость ручной проверки, а при ошибке анализа сохраняет статус ошибки. Пользователь получает сохранённый результат отдельным запросом к API. Вспомогательные вызовы, включая формирование PDF и запись диагностических событий, опущены.

---

## 4. Модель базы данных

![Модель базы данных](./docs/db-classes.png)

[Исходник Draw.io](./docs/db-classes.drawio)

**Пояснения**

Показаны основные атрибуты восьми сущностей. Закупка имеет не более одной оценки и может содержать документы, фрагменты текста и события обработки. Документ может содержать несколько логических источников и фрагментов RAG. TenderUserAccess реализует связь многие ко многим между пользователями и закупками.

---

## 5. Применение основных принципов разработки

| Принцип | Где | Фрагмент | Что даёт |
|---|---|---|---|
| KISS | RequestTenderAnalysisUseCase | Проверка состояния закупки (5.1) | Простой порядок запуска анализа |
| YAGNI | TenderProcessingCoordinator | Выборка заданий из БД (5.2) | Отсутствие отдельного брокера сообщений |
| DRY | LlmTenderAnalysisResponse | ToAnalysis (5.3) | Единые правила преобразования результата LLM |
| SRP | TenderProcessingCoordinator | Вызовы служб анализа (5.4) | Разделение подготовки, анализа и сохранения |
| OCP | ILlmProvider | Регистрация реализаций (5.5) | Подключение новых провайдеров без изменения анализатора |
| LSP | LlmProviderContractTests | Проверка отмены операции (5.6) | Соблюдение общего условия контракта провайдеров |
| ISP | ILlmProvider, IDocumentSummaryGenerator | Раздельные интерфейсы (5.7) | Независимость потребителей от лишних операций |
| DIP | TenderAiAnalyzer | Зависимости конструктора (5.8) | Независимость логики анализа от конкретных адаптеров |

### 5.1 KISS – «делай проще»

**Где** – [RequestTenderAnalysisUseCase.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/Tenders/RequestTenderAnalysisUseCase.cs).

```csharp
if (tender.ProcessingStatus == ProcessingStatus.Uploading)
{
    return new TenderMutationResult(TenderMutationStatus.Conflict);
}

if (tender.ProcessingStatus is not (ProcessingStatus.Queued or ProcessingStatus.Processing))
{
    tender.ProcessingStatus = ProcessingStatus.Queued;
    tender.ErrorMessage = string.Empty;
    tender.UpdatedAt = timeProvider.GetUtcNow();
}
```

**Что даёт** – простые проверки состояния заменяют отдельный механизм управления переходами.

### 5.2 YAGNI – «не понадобится – не делай»

**Где** – [TenderProcessingCoordinator.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderProcessingCoordinator.cs), метод `ProcessPendingAsync`.

```csharp
var tenderIds = await db.Tenders
    .Where(x => !x.IsMarkedForDeletion
        && x.ProcessingStatus == ProcessingStatus.Queued)
    .OrderBy(x => x.UpdatedAt)
    .Take(maxItems)
    .Select(x => x.Id)
    .ToListAsync(cancellationToken);
```

**Что даёт** – задания хранятся в PostgreSQL. Отдельный брокер сообщений для текущего сценария не требуется.

### 5.3 DRY – «не повторяйся»

**Где** – [LlmTenderAnalysisResponse.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/Llm/LlmTenderAnalysisResponse.cs), [HttpJsonLlmProvider.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/Llm/HttpJsonLlmProvider.cs) и [OpenAiCompatibleLlmProvider.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/Llm/OpenAiCompatibleLlmProvider.cs).

```csharp
public LlmTenderAnalysis ToAnalysis(string provider)
    => new(
        Summary ?? "Нет резюме.",
        Requirements ?? [],
        RequiredActions ?? [],
        RequiredStack ?? [],
        Risks ?? [],
        PositiveFactors ?? [],
        NegativeFactors ?? [],
        Recommendations ?? [],
        Math.Clamp(Confidence ?? 0.5m, 0m, 1m),
        DocumentIntelligenceVersions.AnalysisPipelineVersion,
        provider);
```

Обе реализации HTTP-провайдеров используют один вызов.

```csharp
return dto.ToAnalysis(Name);
```

**Что даёт** – правила преобразования и ограничения уверенности задаются в одном месте для обоих HTTP-провайдеров.

### 5.4 SRP – принцип единственной ответственности

**Где** – [TenderProcessingCoordinator.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderProcessingCoordinator.cs), метод `ProcessClaimedTenderAsync`.

```csharp
var preparation = await documentPreparation.PrepareAsync(tender, cancellationToken);
// Проверка результата подготовки и получение методики.
var result = await analyzer.AnalyzeAsync(
    tender,
    profile,
    criteria,
    preparation,
    cancellationToken);
// Регистрация этапа сохранения.
await evaluationWriter.WriteSuccessAsync(tender, result, cancellationToken);
```

**Что даёт** – координатор задаёт порядок обработки. Подготовка, анализ и сохранение разделены между службами.

### 5.5 OCP – принцип открытости/закрытости

**Где** – [InfrastructureServiceCollectionExtensions.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/Services/InfrastructureServiceCollectionExtensions.cs).

```csharp
var llmProvider = configuration["Llm:Provider"] ?? "mock";
if (llmProvider.Equals("mock", StringComparison.OrdinalIgnoreCase))
{
    services.AddScoped<ILlmProvider, MockLlmProvider>();
}
else if (LlmProviderConfiguration.IsOpenAiCompatible(configuration))
{
    services.AddHttpClient<ILlmProvider, OpenAiCompatibleLlmProvider>();
}
else
{
    services.AddHttpClient<ILlmProvider, HttpJsonLlmProvider>();
}
```

**Что даёт** – новый провайдер подключается через ILlmProvider без изменения TenderAiAnalyzer.

### 5.6 LSP – принцип подстановки Барбары Лисков

**Где** – [LlmProviderContractTests.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/tests/Tainder.Tests/Infrastructure/LlmProviderContractTests.cs).

```csharp
[Theory]
[InlineData("mock")]
[InlineData("http-json")]
[InlineData("openai-compatible")]
public async Task AnalyzeTenderAsync_HonorsCancellation(string providerName)
{
    using var httpClient = new HttpClient(LlmProviderTestFixture.CreateHandler(providerName, rejectRequests: true));
    var provider = LlmProviderTestFixture.CreateProvider(providerName, httpClient);
    using var cancellation = new CancellationTokenSource();
    cancellation.Cancel();

    await Assert.ThrowsAnyAsync<OperationCanceledException>(
        () => provider.AnalyzeTenderAsync("prompt", "text", cancellation.Token));
}
```

**Что даёт** – один контрактный тест проверяет реакцию трёх провайдеров на предварительно отменённый CancellationToken. Это проверка конкретного условия взаимозаменяемости.

### 5.7 ISP – принцип разделения интерфейсов

**Где** – [ILlmProvider.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Application/Abstractions/ILlmProvider.cs) и [DocumentIntelligenceModels.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Application/Abstractions/DocumentIntelligenceModels.cs).

```csharp
public interface ILlmProvider
{
    string Name { get; }
    Task<LlmTenderAnalysis> AnalyzeTenderAsync(string prompt, string redactedTenderText, CancellationToken cancellationToken);
}

public interface IDocumentSummaryGenerator
{
    string ModelIdentity { get; }
    Task<StructuredDocumentSummary> SummarizeChunkAsync(
        DocumentSummaryChunkRequest request,
        CancellationToken cancellationToken);
    Task<StructuredDocumentSummary> MergeSummariesAsync(
        DocumentSummaryMergeRequest request,
        CancellationToken cancellationToken);
}
```

**Что даёт** – потребитель анализа закупок зависит только от ILlmProvider. Провайдер, выполняющий анализ, не обязан поддерживать суммаризацию документов.

### 5.8 DIP – принцип инверсии зависимостей

**Где** – [TenderAiAnalyzer.cs](https://github.com/ArtemiiLavrov/tAInder/blob/28fa1c9f93703f863e49fc77f94b21ec28ad60b9/src/Tainder.Infrastructure/ApplicationServices/TenderAiAnalyzer.cs).

```csharp
public sealed class TenderAiAnalyzer(
    ILlmProvider llmProvider,
    ITenderRagService ragService,
    IDocumentSummaryService documentSummaryService,
    IRedactionService redactionService,
    TenderScoringService scoringService,
    TenderAnalysisContextBuilder contextBuilder,
    ILogger<TenderAiAnalyzer> logger)
{
    // Реализация методов анализатора.
}
```

**Что даёт** – анализатор зависит от интерфейсов LLM, RAG и суммаризации. Это позволяет заменять реализации при тестировании.

---

## 6. Дополнительные принципы разработки

### 6.1 BDUF – масштабное проектирование прежде всего

**Что это** – разработка подробного проекта системы до начала реализации.

**Применимость в проекте** – границы контейнеров и модель данных проектируются заранее. Алгоритмы ИИ-анализа уточняются после проверки качества результатов.

**Заключение** – отклоняем BDUF как общий подход. Уточняем проектные решения по мере проверки сценариев.

### 6.2 SoC – разделение ответственности

**Что это** – разделение системы на части, отвечающие за разные аспекты её работы.

**Применимость в проекте** – пользовательский интерфейс, API, фоновая обработка, предметная логика и инфраструктурные интеграции разделены по ответственности.

**Заключение** – применяем. Разделение уменьшает связанность компонентов и упрощает сопровождение системы.

### 6.3 MVP – минимально жизнеспособный продукт

**Что это** – версия продукта с минимальным набором возможностей, достаточным для решения основной задачи пользователя.

**Применимость в проекте** – первая версия включает получение закупок, оценку и просмотр результатов. OCR не входит в текущий объём MVP.

**Заключение** – применяем. Ограничение объёма первой версии позволяет проверить основной сценарий работы специалиста отдела закупок.

### 6.4 PoC – доказательство концепции

**Что это** – ограниченный эксперимент для проверки технической реализуемости решения.

**Применимость в проекте** – на выборке документов проверяется возможность получения структурированного результата LLM для расчёта оценки.

**Заключение** – применяем для проверки реализуемости ИИ-анализа до расширения функциональности.
