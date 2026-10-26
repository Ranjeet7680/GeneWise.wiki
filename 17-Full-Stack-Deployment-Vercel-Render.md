# 17. Full-Stack Deployment Architecture (Vercel & Render)

MediPredict AI is architected for zero-downtime, scalable hybrid cloud deployment with the Next.js frontend hosted on **Vercel** and the FastAPI Python core hosted on **Render** (or **Railway** / **Google Cloud Run**), backed by **PostgreSQL** on **Supabase**.

---

## 1. Hybrid Cloud Deployment Topology (Diagram 35)

```mermaid
flowchart TD
    USERS["Global Healthcare Users<br/>(Mobile & Desktop Browsers)"] --> DNS["Cloudflare / Route 53 Anycast DNS"]

    DNS --> VERCEL["Vercel Global Edge Network<br/>medipredict-k2upabmcy-ranjeet7680s-projects.vercel.app"]

    subgraph Vercel["Vercel Frontend Tier"]
        STATIC["Static Asset CDN (HTML/CSS/JS Chunks)"]
        EDGE_ROUTER["Next.js App Router (29 Pre-rendered Routes)"]
        API_GATEWAY["Dynamic API Route Gateway (/api/v1/[[...slug]])"]
        
        EDGE_ROUTER --> STATIC
        EDGE_ROUTER --> API_GATEWAY
    end

    VERCEL --> Vercel

    subgraph BackendTier["Render / Railway Application Tier"]
        FASTAPI["FastAPI Web Service<br/>(Uvicorn ASGI • Python 3.11 Container)"]
        OCR_WORKER["Background Biomarker Parser & OCR Worker"]
        AI_GATEWAY["Vertex AI & PubMed Knowledge Pipeline"]
        
        FASTAPI --> OCR_WORKER
        FASTAPI --> AI_GATEWAY
    end

    API_GATEWAY -- "Server-to-Server Proxy (BACKEND_URL)" --> FASTAPI

    subgraph DataTier["Data & Cloud Storage Tier"]
        PG["Supabase Managed PostgreSQL<br/>(20+ Tables with Forced RLS)"]
        BUCKET["Supabase Private Storage Bucket<br/>(300s Signed Short URLs)"]
    end

    FASTAPI --> PG
    FASTAPI --> BUCKET
```

---

## 2. Automated Git-Triggered CI/CD Pipeline (Diagram 36)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Full-Stack Engineer
    participant Git as GitHub Repository (Main Branch)
    participant VercelCI as Vercel Automated Build
    participant RenderCI as Render Cloud Blueprint
    participant Test as Pytest Suite & Linting
    participant Live as Production Environment

    Dev->>Git: git push origin main
    
    par Frontend Deployment
        Git->>VercelCI: Trigger Webhook (apps/web)
        VercelCI->>VercelCI: npm run build (Static compile 29 routes + API gateway)
        VercelCI->>Live: Deploy to Vercel Global Edge
    and Backend Deployment
        Git->>RenderCI: Trigger Webhook (render.yaml detected)
        RenderCI->>Test: Run pytest -v (Verify 36/36 tests pass)
        Test-->>RenderCI: All Tests Passed
        RenderCI->>RenderCI: Build Docker image & install dependencies
        RenderCI->>Live: Rolling restart of FastAPI backend service
    end
```

---

## 3. Essential Environment Variables

### A. Vercel Project Settings:
```env
BACKEND_URL=https://medipredict-backend.onrender.com
NEXT_PUBLIC_API_URL=/api/v1
NEXT_PUBLIC_SUPABASE_URL=https://affjbuibhbejzzrwdusw.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOi...
```

### B. Render / Railway Backend Settings:
```env
ENVIRONMENT=production
DATABASE_URL=postgresql://medipredict_admin:secret@db:5432/medipredict
SECRET_KEY=64_character_hex_random_key
AUDIT_SIGNING_SECRET=separate_hmac_sha256_audit_key
BACKEND_CORS_ORIGINS=https://medipredict-k2upabmcy-ranjeet7680s-projects.vercel.app,http://localhost:3000
AI_PROVIDER=clinical_evidence
GEMINI_API_KEY=AIzaSy...
```
