# AspireShop — .NET Aspire sample

A small distributed application orchestrated with **.NET Aspire**. It contains:

| Resource (dashboard name) | Project / image | Role |
|---|---|---|
| — | `AspireShop.AppHost` | **Orchestrator.** Declares every resource, wires them together, starts them, and hosts the Aspire dashboard. |
| — | `AspireShop.ServiceDefaults` | **Shared library.** Adds OpenTelemetry (logs, traces, metrics), health checks, service discovery, and HTTP resilience to every service. |
| `webfrontend` | `AspireShop.Web` | **Web frontend.** Blazor Server app. Calls the API and caches rendered pages in Redis. |
| `apiservice` | `AspireShop.ApiService` | **API backend.** ASP.NET Core minimal API exposing `/weatherforecast`. |
| `cache` | `redis` container | **Redis cache.** Used by the frontend as a distributed output cache. |

Tech: .NET 10, Aspire 17.0.2 packages, Redis 8 (container).

---

## Architecture and request flow

```mermaid
flowchart LR
    subgraph AppHost["AspireShop.AppHost (orchestrator)"]
        direction LR
        Dash["Aspire Dashboard<br/>:15033 / :17247"]
    end

    User((Browser)) -->|GET /weather| Web["webfrontend<br/>AspireShop.Web"]
    Web -->|"1. output-cache lookup"| Redis[("cache<br/>Redis container")]
    Web -->|"2. on miss: GET https+http://apiservice/weatherforecast"| Api["apiservice<br/>AspireShop.ApiService"]
    Web -.->|"3. store page (5s TTL)"| Redis

    Web -. OTLP logs/traces/metrics .-> Dash
    Api -. OTLP logs/traces/metrics .-> Dash
    AppHost -->|starts & injects config| Web
    AppHost -->|starts & injects config| Api
    AppHost -->|runs container| Redis
```

### What happens when you run it

1. **AppHost starts** (`AspireShop.AppHost/AppHost.cs`) and builds the app model:
   ```csharp
   var cache = builder.AddRedis("cache");

   var apiService = builder.AddDotnetProject("apiservice", "../AspireShop.ApiService/AspireShop.ApiService.csproj")
       .WithHttpHealthCheck("/health");

   builder.AddDotnetProject("webfrontend", "../AspireShop.Web/AspireShop.Web.csproj")
       .WithExternalHttpEndpoints()
       .WithHttpHealthCheck("/health")
       .WithReference(cache).WaitFor(cache)
       .WithReference(apiService).WaitFor(apiService);
   ```
2. **The dashboard comes up first.** The AppHost then pulls and starts the Redis container and launches both .NET projects.
3. **Ordering via `WaitFor`.** `webfrontend` stays in the *Waiting* state until `cache` and `apiservice` report **healthy**.
4. **Configuration is injected via `WithReference`.** The AppHost passes environment variables to the frontend:
   - `ConnectionStrings__cache` gives the Redis host, port, password and TLS settings.
   - `services__apiservice__http__0` / `services__apiservice__https__0` give the API URLs.
5. **Service discovery.** The frontend's `HttpClient` uses the logical address `https+http://apiservice`, which `AddServiceDiscovery()` (from ServiceDefaults) resolves to the real URL (HTTPS preferred).
6. **Redis output caching.** `builder.AddRedisOutputCache("cache")` plus `[OutputCache(Duration = 5)]` on `Weather.razor` means the rendered `/weather` page is stored in Redis for 5 seconds. Repeat requests within that window are served from Redis without calling the API.
7. **Telemetry.** ServiceDefaults configures OpenTelemetry and exports over OTLP to the endpoint the AppHost injects (`OTEL_EXPORTER_OTLP_ENDPOINT`). The dashboard shows each service's logs, traces and metrics.

---

## Project structure

```
AspireDemo/
├── AspireShop.sln
├── aspire.config.json                  # Points the Aspire CLI at the AppHost
├── AspireShop.AppHost/
│   ├── AppHost.cs                      # The app model (resources + wiring)
│   └── Properties/launchSettings.json  # https / http profiles, dashboard ports
├── AspireShop.ServiceDefaults/
│   └── Extensions.cs                   # AddServiceDefaults(), MapDefaultEndpoints()
├── AspireShop.ApiService/
│   └── Program.cs                      # GET /, GET /weatherforecast, /health, /alive
└── AspireShop.Web/
    ├── Program.cs                      # Redis output cache + typed HttpClient
    ├── WeatherApiClient.cs             # Calls apiservice via service discovery
    └── Components/Pages/Weather.razor  # Page that is output-cached for 5s
```

---

## Prerequisites

| Tool | Version | Check |
|---|---|---|
| .NET SDK | 10.0 or later | `dotnet --version` |
| Container runtime | Docker Desktop (or Podman), **running** | `docker info` |
| Aspire project templates | 17.x (only needed to create new projects) | `dotnet new list aspire` |
| (Optional) Aspire CLI | latest | `aspire --version` |

> Redis runs as a container, so a container runtime must be running before you start the AppHost.

---

## Step-by-step setup

### 1. Install the .NET 10 SDK
Download it from <https://dotnet.microsoft.com/download> and verify:
```bash
dotnet --version     # 10.0.x
```

### 2. Install and start Docker Desktop
Download it from <https://www.docker.com/products/docker-desktop>, start it, and verify:
```bash
docker info --format '{{.ServerVersion}}'
```

### 3. (Optional) Trust the ASP.NET Core HTTPS dev certificate
Needed for the default `https` profile:
```bash
dotnet dev-certs https --trust
```

### 4. Restore and build
```bash
cd AspireDemo
dotnet build AspireShop.sln
```

### 5. Run the AppHost
Always run the **AppHost**. It starts every other resource for you.

```bash
# HTTPS (default profile)
dotnet run --project AspireShop.AppHost

# or plain HTTP (no certificates needed)
dotnet run --project AspireShop.AppHost --launch-profile http

# or, with the Aspire CLI installed
aspire run
```

The console prints a dashboard login URL that includes a one-time token, for example:
```
Dashboard:  http://localhost:15033/login?t=<token>
```
Open that URL. With the `https` profile the dashboard is at `https://localhost:17247`.

### 6. Use the app
| What | URL (http profile) |
|---|---|
| Dashboard | `http://localhost:15033` |
| Web frontend | `http://localhost:5146` (open **Weather** in the nav) |
| API | `http://localhost:5544/weatherforecast` |
| Health checks | `/health` and `/alive` on both services (Development only) |

The https profile uses `https://localhost:7284` (web) and `https://localhost:7402` (API). The Redis host port is assigned randomly; you can see it on the dashboard.

### 7. Stop
Press **Ctrl+C** in the AppHost terminal. Aspire stops both services and removes the Redis container.

> If the terminal is killed instead (closed window, `kill -9`), the AppHost's orchestrator (`dcp`) may keep the services and Redis running briefly. Check with `docker ps` and `ps aux | grep AspireShop` before moving or deleting the project folder.

---

## Observing the dashboard

| Page | What to look at |
|---|---|
| **Resources** | `cache`, `apiservice`, `webfrontend` with state (*Running*), health (*Healthy*), endpoints and source. Click a resource to see its injected environment variables (for example `ConnectionStrings__cache`, `services__apiservice__…`). The **Graph** view shows the reference arrows `webfrontend → cache` and `webfrontend → apiservice`. |
| **Console** | Raw stdout/stderr per resource, including Redis server output. |
| **Structured logs** | OpenTelemetry logs from both .NET services. Filter by resource or level. |
| **Traces** | Open the Weather page and you'll see a trace `webfrontend: GET /weather` → `GET apiservice/weatherforecast` spanning both services. Reload within 5 seconds and the trace has **no** API span, because the page came from Redis. |
| **Metrics** | ASP.NET Core / HttpClient / runtime metrics per service (request duration, active requests, GC, and so on). |

### Startup order you'll observe
From a verified run of this project:
```
apiservice   Starting -> Waiting -> Running -> ready (healthy)
cache        Starting -> Running -> ready (healthy)
webfrontend  Starting -> Waiting -> Running -> ready   # waited for cache + apiservice
```

---

## Verifying the Redis cache yourself

```bash
# 1. Hit the page a few times with a cookie jar (like a browser does).
#    Within 5 s the rows are identical (served from Redis); after 5 s they change.
curl -s -c jar.txt -b jar.txt -o /dev/null http://localhost:5146/weather
for i in 1 2 3; do curl -s -c jar.txt -b jar.txt http://localhost:5146/weather | grep -oE '<td>[A-Za-z]+</td>' | head -5 | tr -d '\n'; echo; done

# 2. Look at the key in Redis (Aspire exposes TLS on 6379 and plain TCP on 6380 inside the container)
C=$(docker ps -qf name=cache-)
docker exec $C sh -c 'redis-cli -p 6380 --no-auth-warning -a "$REDIS_PASSWORD" KEYS "*"'
# -> __MSOCV_GETHTTPLOCALHOST:5146/WEATHERQ*=
```

> Why the cookie jar? Blazor sets an antiforgery cookie on a client's first response, and ASP.NET Core never output-caches a response that contains `Set-Cookie`. A browser keeps the cookie, so caching works normally. A cookie-less `curl` would bypass the cache on every request.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `The 'applicationUrl' setting must be an https address unless the 'ASPIRE_ALLOW_UNSECURED_TRANSPORT' environment variable is set to true` | You ran an HTTP profile without opting in. This repo's `http` profile already sets `ASPIRE_ALLOW_UNSECURED_TRANSPORT=true`; if you use your own profile, add it there. |
| `cache` stuck in *Starting* / container runtime errors | Docker isn't running. Start Docker Desktop and confirm with `docker info`. |
| `webfrontend` stays in *Waiting* | It waits for `cache` **and** `apiservice` to be healthy. Check their logs in the dashboard's **Console** page. |
| Browser certificate warnings on the https profile | Run `dotnet dev-certs https --trust`, or use `--launch-profile http`. |
| Port already in use (15033, 5146, 5544, …) | Stop the other process, or change the ports in the relevant `Properties/launchSettings.json`. |
| Dashboard asks for a token | Use the full `login?t=…` URL printed in the AppHost console. |

---

## How this project was created

```bash
dotnet new install Aspire.ProjectTemplates
dotnet new aspire-starter -n AspireShop -o . --use-redis-cache
dotnet new gitignore
```
After generating it, one change was made: `ASPIRE_ALLOW_UNSECURED_TRANSPORT=true` was added to the AppHost's `http` launch profile so it can run without HTTPS.
