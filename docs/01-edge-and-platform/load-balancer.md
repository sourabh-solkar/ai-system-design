# Load Balancer

A load balancer (LB) distributes traffic across agent/API instances so no single node is a bottleneck and unhealthy nodes are removed from rotation.

## Why it matters for agents

Agent traffic is often:

- **Long-lived** (SSE / WebSocket streams)
- **Uneven** (one chat does 10 tool loops; another is a one-shot FAQ)
- **Stateful** (in-memory conversation unless you externalize state)

## Where it sits

```mermaid
flowchart LR
  Clients --> LB[LoadBalancer]
  LB --> A1[Agent_pod_1]
  LB --> A2[Agent_pod_2]
  LB --> A3[Agent_pod_3]
  A1 --> Redis[(Session_store)]
  A2 --> Redis
  A3 --> Redis
```

## Algorithms (quick map)

| Algorithm | Behavior | Good for |
| --- | --- | --- |
| Round robin | Even spread | Homogeneous short requests |
| Least connections | Prefer quieter nodes | Long SSE streams |
| Least response time | Prefer faster nodes | Mixed latency backends |
| Consistent hashing | Same key → same node | Sticky sessions without full affinity table |
| Weighted | Bigger nodes get more | Heterogeneous fleet |

## OSI model (why people say L4 and L7)

The **OSI model** (Open Systems Interconnection) is a 7-layer mental map of how data moves from your app down to the wire and back. Engineers say “L4 load balancer” or “L7 routing” by referring to these layers.

You do **not** need to memorize every protocol—focus on **which layer sees what**, because that decides what an LB or gateway can do.

```mermaid
flowchart TB
  L7[L7_Application_HTTP_gRPC]
  L6[L6_Presentation_encryption_formats]
  L5[L5_Session_connections_dialogs]
  L4[L4_Transport_TCP_UDP_ports]
  L3[L3_Network_IP_routing]
  L2[L2_Data_Link_MAC_Ethernet]
  L1[L1_Physical_cables_radio]
  L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

| Layer | Name | Job | Examples | Load balancing relevance |
| --- | --- | --- | --- | --- |
| **7** | Application | What the user/app means | HTTP, gRPC, DNS, SMTP, WebSocket (over HTTP) | **ALB / API gateway**: path, headers, cookies, status codes |
| **6** | Presentation | Encoding, encryption (classic OSI) | TLS/SSL, JSON vs binary, compression | TLS terminate often discussed here / at L7 in practice |
| **5** | Session | Dialogs / sessions (classic OSI) | NetBIOS, RPC session concepts | Rarely used alone in modern LB talk; “sessions” in apps are usually L7 cookies |
| **4** | Transport | End-to-end delivery, ports | **TCP**, **UDP**, QUIC (often described near L4/L7) | **NLB**: balance by connection / IP+port |
| **3** | Network | Route across networks | **IP**, ICMP, routers | Routing, some firewalls; GWLB-style paths |
| **2** | Data link | Local network frame | Ethernet, MAC, switches | Same subnet switching |
| **1** | Physical | Bits on the medium | Cables, Wi‑Fi, fiber | Hardware |

### How a request looks down the stack

When a browser calls `https://api.acme.com/v1/chat`:

1. **L7** — HTTP: `POST /v1/chat`, headers, JSON body  
2. **L6/L4-ish** — TLS encrypts that HTTP  
3. **L4** — TCP segments to destination port 443  
4. **L3** — IP packets to the server’s address  
5. **L2/L1** — Ethernet/Wi‑Fi frames on the local link  

An **NLB** mainly acts at **L4**: “this TCP connection → that target.”  
An **ALB** acts at **L7**: “this HTTP path `/v1/chat` → agent service.”

### OSI vs TCP/IP (don’t get stuck)

Real networks are often taught with the simpler **TCP/IP model** (4 layers: Link, Internet, Transport, Application). People still say **L4/L7** using OSI numbers:

| OSI | Everyday meaning in cloud |
| --- | --- |
| L4 | TCP/UDP load balancing |
| L7 | HTTP-aware load balancing / API gateways |

### Why this matters for agents

| You need… | Layer you care about | Pick |
| --- | --- | --- |
| Spread TCP connections, static IP | L4 | NLB |
| Route `/v1/chat` vs `/v1/approvals`, WAF, cookies | L7 | ALB / gateway |
| Encrypt in transit | TLS (talked about with L6/L7) | Terminate at ALB, gateway, or service |

## NLB vs ALB (L4 vs L7)

AWS names two common managed balancers. The same idea exists everywhere as **Layer 4 (network/transport)** vs **Layer 7 (application)**—see [OSI model](#osi-model-why-people-say-l4-and-l7) above.

| | **NLB** (Network Load Balancer) | **ALB** (Application Load Balancer) |
| --- | --- | --- |
| OSI layer | **L4** — TCP / UDP / TLS | **L7** — HTTP / HTTPS / gRPC / WebSocket |
| Sees | IP, port, connection | URL path, headers, host, cookies, methods |
| Routing | Forward connection to a target group | Route by path/host/header (e.g. `/v1/chat` vs `/v1/approvals`) |
| Latency / scale | Extremely high throughput, ultra-low latency | Slightly more overhead; rich HTTP features |
| Health checks | TCP / HTTP to target | HTTP/HTTPS path checks (richer) |
| Sticky sessions | Source-IP affinity | Cookie-based stickiness |
| TLS | Can pass-through or terminate | Typically terminates HTTPS, re-encrypts optional |
| Best for | Extreme scale, static IPs, non-HTTP, ultra-low latency, TCP proxy in front of something else | Web/API apps, path-based routing, microservices, SSE/HTTP APIs |
| Auth / rate limit | No (pass-through) | **Partial** — Cognito/OIDC auth; rate limits via **AWS WAF** (see below) |
| Not ideal alone for | Path-based API routing, WAF/auth at LB | Pure TCP; rich API-key / per-tenant quotas (use API gateway) |

```mermaid
flowchart TB
  subgraph nlb [NLB_L4]
    C1[Client] --> NLB[NLB]
    NLB --> T1[Pod_by_connection]
    NLB --> T2[Pod_by_connection]
  end
  subgraph alb [ALB_L7]
    C2[Client] --> ALB[ALB]
    ALB -->|"/v1/chat"| Chat[Agent_service]
    ALB -->|"/v1/approvals"| HITL[HITL_service]
  end
```

### Why NLB is faster than ALB

NLB is not “magic”—it does **less work per packet**.

| Step | NLB (L4) | ALB (L7) |
| --- | --- | --- |
| Read packet | IP + TCP/UDP ports | Same, then keep reading the stream |
| Understand HTTP | No | Yes — parse request line, headers, sometimes body rules |
| Choose backend | Hash of connection (5-tuple) | Rules on host/path/header/method |
| TLS | Often pass-through (backend decrypts) or light terminate | Usually terminate TLS, inspect HTTP, maybe re-encrypt |
| Buffering / features | Minimal | Can buffer, redirect, rewrite, stickiness cookies, WAF hooks |

```mermaid
flowchart LR
  subgraph fast [NLB_fast_path]
    P1[Packet] --> Look[Look_IP_port]
    Look --> Fwd[Forward_bytes]
  end
  subgraph smart [ALB_smart_path]
    P2[Packet] --> Assem[Assemble_HTTP_request]
    Assem --> Parse[Parse_headers_path]
    Parse --> Rules[Match_listener_rules]
    Rules --> Fwd2[Forward_to_target]
  end
```

**Why that makes NLB faster**

1. **Less CPU per request** — no HTTP parsing or rule engine on the hot path.  
2. **Connection-level, not request-level** — once a TCP connection is mapped to a target, packets flow with little extra logic (great for long SSE streams at the LB layer).  
3. **AWS NLB is built on a high-performance path** (historically closer to bare metal / HyperPlane-style forwarding) aimed at millions of connections and very low added latency (often sub-millisecond overhead).  
4. **ALB adds intelligence** — that intelligence costs microseconds-to-milliseconds and limits some extreme connection scales, but unlocks routing and HTTP features you usually need for APIs.

**Important:** For a chat agent, **LLM + RAG + tools dominate latency** (hundreds of ms to seconds). ALB’s extra overhead is tiny next to TTFT. Prefer ALB when you need HTTP features; use NLB when you need L4 scale, static IPs, or non-HTTP—not because “faster LB will fix slow agents.”

### Which one to use when

```mermaid
flowchart TD
  Start[Incoming_traffic] --> Http{HTTP_or_HTTPS_API}
  Http -->|no_TCP_UDP| NLB1[Use_NLB]
  Http -->|yes| NeedPath{Need_path_host_header_routing_or_WAF}
  NeedPath -->|yes| ALB1[Use_ALB]
  NeedPath -->|no| Scale{Static_IP_or_extreme_connections}
  Scale -->|yes| Both[NLB_in_front_then_ALB_or_Envoy]
  Scale -->|no| ALB2[Use_ALB_default_for_APIs]
```

| Situation | Use | Why |
| --- | --- | --- |
| Public REST/SSE agent API, routes like `/v1/chat`, `/v1/approvals` | **ALB** | Needs L7 path/host routing |
| Cookie stickiness, HTTP health on `/readyz`, redirects, HTTP→HTTPS | **ALB** | L7 features |
| Put **AWS WAF** on the balancer | **ALB** | WAF associates with ALB (not NLB) |
| Non-HTTP TCP (custom protocol, DB proxy, MQTT broker) | **NLB** | No HTTP to parse |
| Fixed allowlisted IP for enterprise customers | **NLB** | Static Elastic IPs |
| Tens of millions of concurrent connections / ultra-low LB latency | **NLB** | L4 forwarding scale |
| Need both static IP **and** path routing | **NLB → ALB** (or NLB → Envoy/gateway) | L4 edge + L7 smarts |
| gRPC | **ALB** (HTTP/2) | L7 HTTP/2 support |
| Pure internal service-to-service inside a mesh | Often **Envoy / K8s Service** (L4/L7 elsewhere) | East-west, not public ALB/NLB |

**Acme Support Agent default**

1. **Default:** **ALB** (or cloud L7 equivalent) for chat + SSE + path routing to agent vs HITL.  
2. **Add NLB in front** if a customer requires a static IP allowlist, or you terminate TLS at a high-scale L4 edge.  
3. Do **not** pick NLB alone if you still need `/v1/chat` vs `/v1/approvals` routing at the LB—you will push that logic into another L7 hop anyway.

| Need | Prefer |
| --- | --- |
| Route `/chat` vs `/approvals` | ALB (L7) |
| Sticky cookie for rare in-memory sessions | ALB |
| Preserve client IP simply / static EIP | NLB |
| Non-HTTP TCP service | NLB |
| WAF, header rules, redirects | ALB (+ WAF) |
| Fastest possible LB hop only | NLB — but measure end-to-end; agent work usually dominates |

**Related AWS note:** there is also **CLB** (Classic Load Balancer, legacy) and **GWLB** (Gateway Load Balancer for appliances). Prefer NLB/ALB for new designs.

### Can ALB authenticate and rate-limit?

**Yes—with limits.** ALB is still a load balancer first; an [API gateway](api-gateway.md) is usually richer for agent APIs. But AWS ALB can do both at the edge:

| Capability | How ALB does it | Good for | Weak for |
| --- | --- | --- | --- |
| **Authenticate** | Listener rule actions: **Amazon Cognito** or **OIDC** (login redirect, session cookie) | Browser / user login in front of apps | Machine APIs with raw **JWT/API keys** per request (prefer API Gateway / your gateway) |
| **Rate limit** | Not a built-in “N req/min per API key” on ALB itself → attach **AWS WAF** rate-based rules (and other WAF rules) to the ALB | IP / general flood protection, bot-ish abuse | Fine-grained **per-user / per-tenant / per-route** quotas (API gateway or app) |

```mermaid
flowchart LR
  User --> ALB
  ALB --> Auth{Cognito_or_OIDC}
  Auth -->|fail| Login[Login_redirect]
  Auth -->|ok| WAF[AWS_WAF_rate_rules]
  WAF -->|blocked| Deny[429_or_403]
  WAF -->|ok| Targets[Agent_target_group]
```

**Acme guidance**

- Human admin UI behind Cognito → ALB auth can be enough.  
- Public agent API (`Bearer` JWT, 30 msg/min/user, per-tenant caps) → **API gateway** (or Envoy/Kong) for authZ + quotas; ALB (+ WAF) still fine for L7 routing and coarse IP rate limits.  
- NLB does **not** authenticate or rate-limit HTTP meaningfully—no request visibility.

| Need | Prefer |
| --- | --- |
| “Log in with Google/Cognito then hit the app” | ALB authenticate action |
| JWT/API key on every `/v1/chat` call | API gateway |
| Stop scrapers (1000 req/5 min/IP) | ALB + WAF rate rule |
| 30 messages/min/user, $ budget/tenant | API gateway + [rate limiter](rate-limiter.md) design |

### ALB vs Ingress Controller (related, not the same)

A common mix-up: “ALB is also known as Ingress Controller.” **Almost—but not exactly.**

| Term | What it is | Where it lives |
| --- | --- | --- |
| **ALB** | AWS managed **L7 load balancer** (cloud resource) | AWS account / VPC |
| **Ingress** | Kubernetes API object: HTTP host/path **routes** → Services | Cluster config (`Ingress` YAML) |
| **Ingress Controller** | Software that **watches Ingress objects** and programs a real LB/proxy | Runs in the cluster (or as a cloud controller) |

So:

- **ALB ≠ Ingress Controller**
- In Kubernetes on AWS, the **AWS Load Balancer Controller** (historically called the ALB Ingress Controller) can **create/configure an ALB** from your Ingress (or Gateway API) rules.
- Other Ingress Controllers do the same job with different backends: **NGINX Ingress**, **Traefik**, **Istio Gateway**, etc.—same “routes” idea, not necessarily an ALB.

```mermaid
flowchart LR
  YAML[Ingress_or_Gateway_routes] --> Ctrl[Ingress_Controller]
  Ctrl -->|provisions_or_configures| LB[ALB_or_NGINX_or_Envoy]
  LB -->|"/v1/chat"| Svc[K8s_Service_pods]
```

**What is valid in the learning**

1. **Works with routes** — yes. ALB, Ingress, and API gateways are all **L7 route-based**: host/path (and sometimes headers) decide the backend.  
2. **Backends must be designed for that traffic** — yes. L7 expects backends that speak the protocol being routed (usually **HTTP/HTTPS** or gRPC). You shape services so the balancer can:
   - terminate TLS and forward HTTP
   - health-check an HTTP path (`/readyz`)
   - send `/v1/chat` to the agent Service and `/v1/approvals` to HITL  
   That is the “traffic conversion / contract” idea: **design HTTP services + clear routes**, not a raw TCP blob that ALB cannot understand.

**What to avoid saying**

- “ALB **is** an Ingress Controller” → say “ALB is an L7 LB; an Ingress Controller **may drive** an ALB in Kubernetes.”
- Outside Kubernetes you still use ALB with listener rules—**no Ingress required**.

| Environment | Typical setup |
| --- | --- |
| AWS without K8s | ALB listener rules → target groups |
| EKS / K8s on AWS | Ingress / Gateway API → AWS LB Controller → ALB → Services → pods |
| K8s elsewhere | Ingress → NGINX/Traefik/Envoy (no ALB) |

## Famous load balancers

### Cloud managed

| Product | Provider | Type (typical) | Notes |
| --- | --- | --- | --- |
| **ALB** | AWS | L7 | Path/host routing, HTTP features |
| **NLB** | AWS | L4 | Ultra scale, static IPs |
| **CLB** | AWS | L4/L7 legacy | Avoid for new systems |
| **GWLB** | AWS | L3/L4 appliance | Firewalls/IDS chains |
| **Azure Load Balancer** | Azure | L4 | Regional TCP/UDP |
| **Azure Application Gateway** | Azure | L7 | WAF option, path routing |
| **Azure Front Door** | Azure | L7 global | CDN-like + LB at edge |
| **Google Cloud Load Balancing** | GCP | L4/L7 | External/internal HTTP(S), TCP/UDP, SSL proxy |
| **Cloudflare Load Balancing** | Cloudflare | L7 edge | DNS/HTTP failover, health checks |
| **Akamai / Fastly** | CDN vendors | L7 edge | Global traffic management |

### Open source / self-hosted

| Product | Type | Notes |
| --- | --- | --- |
| **NGINX** / **NGINX Plus** | L7 (+ stream L4) | Very common reverse proxy + LB |
| **HAProxy** | L4/L7 | Battle-tested, high performance |
| **Envoy** | L7 (also TCP) | Service mesh / API gateway data plane |
| **Traefik** | L7 | K8s-friendly, auto-discovery |
| **Caddy** | L7 | Simple TLS, reverse proxy |
| **Kong** | L7 gateway + LB traits | Often used as API gateway |
| **Apache HTTP Server** (`mod_proxy_balancer`) | L7 | Older but still seen |
| **MetalLB** | L4 in K8s | Bare-metal Kubernetes external IPs |
| **kube-proxy / Services** | L4 in-cluster | ClusterIP / NodePort / basic distribution |
| **Istio / Linkerd** (via Envoy or own proxy) | L7 mesh | East-west LB + traffic policy |

### Hardware / appliance (enterprise)

| Product | Notes |
| --- | --- |
| **F5 BIG-IP** | Classic enterprise ADC / LB |
| **Citrix ADC** (NetScaler) | Enterprise ADC |
| **A10 Thunder** | Application delivery |

### Quick pick for agent systems

| Situation | Common choice |
| --- | --- |
| AWS HTTP agent API + SSE | ALB (± API Gateway) |
| AWS extreme connections / static IP | NLB in front |
| Kubernetes on AWS | Ingress/Gateway API → AWS LB Controller → **ALB** (controller ≠ ALB) |
| Kubernetes elsewhere | Ingress → NGINX/Traefik/Envoy |
| Self-hosted VM fleet | HAProxy or NGINX |
| Mesh / advanced L7 | Envoy |

## Worked example: Acme Support Agent

- Peak 5,000 concurrent SSE connections.
- LB uses **least connections** so a pod stuck in a long refund workflow does not keep getting new chats.
- Health check: `/healthz` checks process up; `/readyz` checks Redis + LLM circuit not permanently open.
- Session state lives in Redis → any pod can resume a thread (no sticky required). If you kept state in-process, enable **cookie stickiness** and accept failover pain.

```mermaid
sequenceDiagram
  participant User
  participant LB
  participant PodA
  participant PodB
  participant Redis

  User->>LB: Open_SSE
  LB->>PodA: Connect_least_conns
  PodA->>Redis: Load_thread_state
  Note over PodA: PodA_crashes
  User->>LB: Reconnect_same_thread
  LB->>PodB: New_connection
  PodB->>Redis: Resume_checkpoint
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| L4 / NLB | Extreme scale, static IP, non-HTTP TCP | No path/header routing |
| L7 / ALB | Path-based routing, cookies, HTTP health checks | Slightly more overhead |
| Sticky sessions | In-memory agent state | Uneven load; bad failovers |
| Shared session store | Horizontal scale & resume | Extra latency; Redis HA needed |
| Connection draining | Deployments with open SSE | Longer deploys |

## Agent-specific pitfalls

- **Idle timeouts** kill quiet SSE streams—tune LB and gateway timeouts above max think+tool time, or send heartbeats.
- **Max connections per node** — size pods by concurrent streams, not only CPU.
- **WebSocket/SSE affinity** — if terminated at LB, ensure upgrades and buffering settings are correct.

## Related topics

- [API gateway](api-gateway.md) — often combined with or behind LB
- [Realtime SSE & polling](realtime-sse-polling.md) — connection semantics
- [Memory & sessions](../02-agent-core/memory-and-sessions.md) — why shared state beats sticky
- [Deployment](../05-operations/deployment.md) — draining and rolling updates

## Production checklist

- [ ] L4 (NLB) vs L7 (ALB) chosen on purpose—not by default habit
- [ ] Health and readiness probes distinguish “up” vs “can take traffic”
- [ ] Timeouts and heartbeats match streaming agent lifetimes
- [ ] Strategy chosen for sticky vs externalized state
- [ ] Connection limits and least-connections (or equivalent) for long streams
- [ ] Connection draining enabled for deploys
