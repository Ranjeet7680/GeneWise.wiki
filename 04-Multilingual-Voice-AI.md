# 04. Multilingual Voice AI Architecture (13 Indian Languages)

![Multilingual Voice AI](assets/voice-ai-pipeline.svg)

> **Watch in Master Walkthrough**: See Act IV (`01:45 - 02:25`) in the [🎬 Official Platform Video Walkthrough (4K60)](Home#-official-platform-video-walkthrough-4k60-master) demonstrating real-time voice consultations, 13 Indian language dialect switching, audio tuning, and Bi-LSTM predictive sequence trajectory forecasting.

GeneWise features a **ChatGPT-style, real-time voice-to-voice assistant** engineered specifically for the multilingual healthcare landscape of India. It natively supports **13 Indian languages** alongside code-mixed dialects (such as **Hinglish**, **Tanglish**, and **Benglish**).

---

## 1. Voice Session State Machine (Diagram 9)

```mermaid
stateDiagram-v2
    [*] --> Idle: Microphone Initialized
    
    Idle --> Listening: User Taps Mic Orb / VAD Triggers
    
    state Listening {
        CapturePCM: Buffer 16kHz Audio Stream
        AnalyzeVAD: Silence / Speech Segmentation
        UpdateEqualizer: Live Soundwave Wave-Bar Reaction
    }
    
    Listening --> Processing: Silence Detected (> 650ms) OR User Stops
    
    state Processing {
        LanguageDetection: Identify primary language / dialect
        ASR_Transcription: Multilingual Speech Recognition
        EmergencyScan: Scan for cardiac/stroke/poison keywords
    }
    
    Processing --> EmergencyIntervention: Emergency keyword detected!
    Processing --> ClinicalReasoning: Normal Health Query
    
    state ClinicalReasoning {
        ExtractContext: Load active patient lab biomarkers
        QueryEvidenceRAG: Retrieve PubMed guidelines
        SynthesizeResponse: Generate structured explanation
    }
    
    EmergencyIntervention --> Speaking: Broadcast Emergency Triage Protocol (Dial 112/108)
    ClinicalReasoning --> Speaking: Synthesize Voice Response in Native Accent
    
    state Speaking {
        TTS_AudioStream: Stream audio frames via Web Speech / Azure
        InterruptionCheck: Listen for user interrupt command
    }
    
    Speaking --> Listening: User interrupts or asks follow-up
    Speaking --> Idle: Audio finished and session pauses
```

---

## 2. Real-Time Emergency Redirection Sequence (Diagram 10)

```mermaid
sequenceDiagram
    autonumber
    actor Patient as User (Hindi / English)
    participant Mic as Client Web Audio VAD
    participant Router as Voice AI Coordinator
    participant Safety as Emergency Interceptor
    participant Emergency as 112 / 108 Emergency Protocol
    participant TTS as Native Speech Synthesizer

    Patient->>Mic: "Mujhe seene mein tezz dard ho raha hai aur saans lene mein takleef hai"
    Mic->>Router: Stream 16kHz Audio Payload (Lang: hi-IN)
    Router->>Router: ASR Transcription -> "Severe chest pain and difficulty breathing"
    Router->>Safety: Evaluate Emergency Lexicon & Critical Patterns
    Safety->>Safety: Match: ACUTE_CORONARY_SYNDROME / RESPIRATORY_FAILURE
    
    Note over Safety,Emergency: Intercepted in < 50ms (Zero-Delay Clinical Bypass)
    
    Safety->>Emergency: Trigger Emergency Triage Event
    Emergency-->>Router: Emergency Response Directive: DIAL_112_IMMEDIATE
    Router-->>TTS: Stream High-Priority Voice Alert
    TTS-->>Patient: "⚠️ यह एक चिकित्सीय आपात स्थिति हो सकती है! कृपया तुरंत 112 या 108 पर कॉल करें या नजदीकी आपातकालीन कक्ष में जाएं।"
    Router-->>Patient: Display Red Emergency Banner with 1-Click Dial 112 Button
```

---

## 3. Supported Indian Languages & Regional Coverage

| Language Code | Language Name | Native Script | Primary States / Regions | Mixed-Language Support |
|---|---|---|---|---|
| `hi-IN` | **Hindi** | हिन्दी | Delhi, UP, MP, Bihar, Rajasthan, Haryana | Hinglish (Hindi + English) |
| `ta-IN` | **Tamil** | தமிழ் | Tamil Nadu, Puducherry | Tanglish (Tamil + English) |
| `te-IN` | **Telugu** | తెలుగు | Andhra Pradesh, Telangana | Tenglish (Telugu + English) |
| `bn-IN` | **Bengali** | বাংলা | West Bengal, Tripura, Assam | Benglish (Bengali + English) |
| `mr-IN` | **Marathi** | मराठी | Maharashtra, Goa | Marathish |
| `gu-IN` | **Gujarati** | ગુજરાતી | Gujarat, Daman & Diu | Gujlish |
| `kn-IN` | **Kannada** | ಕನ್ನಡ | Karnataka | Kanglish |
| `ml-IN` | **Malayalam** | മലയാളം | Kerala, Lakshadweep | Manglish |
| `pa-IN` | **Punjabi** | ਪੰਜਾਬੀ | Punjab, Chandigarh | Punglish |
| `or-IN` | **Odia** | ଓଡ଼ିଆ | Odisha | Odia-English |
| `as-IN` | **Assamese** | অসমীয়া | Assam | Assamese-English |
| `ur-IN` | **Urdu** | اردو | Jammu & Kashmir, Telangana, UP | Urdu-English |
| `en-IN` | **Indian English** | English (India) | Pan-India Metropolitan | Neutral Medical English |

---

## 4. Voice Streaming & Latency SLA

1. **Time-to-First-Audio (TTFA)**: Optimized to `< 950ms` on broadband connections and `< 1.4s` on 4G cellular links.
2. **Barge-in / Interruption Latency**: Micro-audio listeners capture speech while TTS plays; utterance halts within `120ms` of user vocalization.
3. **Bandwidth Optimization**: Opus-encoded compressed audio streams require less than `24 kbps` uplink bandwidth.
