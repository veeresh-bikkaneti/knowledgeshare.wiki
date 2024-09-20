```mermaid
flowchart TD
    A[Start] --> B[Create Playwright Instance]
    B --> C[Launch Browser]
    C --> D[New Context]
    D --> E[New Page]
    E --> F[Go to URL]
    F --> G[Take Screenshot]
    G --> H[Close Browser]
    H --> I[End]

    subgraph ServiceInterception
        E --> J[Route]
    end

    subgraph ScreenRecording
        E --> K[Start Screencast]
    end

    subgraph XHRHandling
        E --> L[Wait for Response]
    end

    subgraph HARRecording
        E --> M[Start HAR]
    end

    subgraph Screenshots
        E --> N[Take Screenshot]
    end

    subgraph Tracing
        E --> O[Start Tracing]
    end

    subgraph DynamicWaits
        E --> P[Wait for Selector]
    end

```


```mermaid
flowchart TD
    IPlaywright -->|launch| IBrowser
    IBrowser -->|newContext| IBrowserContext
    IBrowserContext -->|newPage| IPage
    IPage -->|route| NetworkInterceptor
    NetworkInterceptor -->|fetch| API
    API -->|response| NetworkInterceptor
    NetworkInterceptor -->|fulfill| IPage
    IPage -->|screenshot| IBrowserContext
    IBrowserContext -->|startVideoRecording| IBrowser
    IBrowserContext -->|startTracing| IBrowser
    IBrowser -->|close| IPlaywright
    IPlaywright -->|APIRequest| APIRequest
    APIRequest -->|createContext| IAPIRequestContext
    IAPIRequestContext -->|GetAsync| API
    IAPIRequestContext -->|PostAsync| API
    IAPIRequestContext -->|PutAsync| API
    IAPIRequestContext -->|DeleteAsync| API
    IAPIRequestContext -->|PatchAsync| API

```


```mermaid
flowchart TD
    IPlaywright -->|launch| IBrowser
    IBrowser -->|newContext| IBrowserContext
    IBrowserContext -->|newPage| IPage
    IPage -->|route| NetworkInterceptor
    NetworkInterceptor -->|intercept| Service
    IPage -->|startScreencast| ScreenRecording
    IPage -->|waitForResponse| XHR
    IPage -->|startHAR| HAR
    IPage -->|screenshot| Screenshot
    IPage -->|startTracing| Trace
    IPage -->|waitForSelector| DynamicWaits
    IPage -->|evaluate| TestResult
    IBrowserContext -->|close| IBrowser
    IBrowser -->|close| IPlaywright
```


```mermaid
sequenceDiagram
    participant Developer
    participant Playwright
    participant Browser
    participant Page
    participant APIRequestContext
    participant APIRequest
    participant APIResponse
    participant TestCase

    Developer->>Playwright: CreateAsync()
    Playwright->>Developer: Playwright Instance
    Developer->>Playwright: LaunchAsync(Chromium)
    Playwright->>Browser: Browser Instance
    Developer->>Browser: NewPageAsync()
    Browser->>Page: Page Instance
    Developer->>Page: GotoAsync("https://playwright.dev/dotnet")
    Developer->>Page: ScreenshotAsync({ Path: "screenshot.png" })
    Developer->>Playwright: LaunchAsync(Firefox, { Headless: false, SlowMo: 50 })
    Playwright->>Browser: Browser Instance
    Developer->>Browser: NewPageAsync()
    Browser->>Page: Page Instance
    Developer->>Page: GotoAsync("https://playwright.dev/dotnet")
    Developer->>Page: Expect(page.GetByRole(AriaRole.Link, { Name: "Get started" })).ToBeVisibleAsync()
    Developer->>Playwright: APIRequest
    Playwright->>APIRequestContext: CreateContext()
    Developer->>APIRequestContext: SetBaseURL("https://api.example.com")
    Developer->>APIRequestContext: SetHeaders({ "Authorization": "Bearer token" })
    Developer->>APIRequest: SetMethod("GET")
    Developer->>APIRequest: SetEndpoint("/data")
    Developer->>APIRequest: SetHeaders({ "Content-Type": "application/json" })
    Developer->>APIRequest: SetPayload("{}")
    Developer->>APIRequestContext: SendRequest(APIRequest)
    APIRequestContext->>APIResponse: APIResponse
    Developer->>TestCase: Execute()
    TestCase->>APIRequest: SendRequest()
    APIRequest->>APIResponse: APIResponse
    TestCase->>Developer: Test Result
```