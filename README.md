# gleam-lustre-uui
Playing round with lustre server components

```
[Server Component in Gleam]
         │
         ▼
   Initial JSON Tree
         │
         ├──> Web client (Lustre runtime) applies patches → DOM
         │
         └──> iOS client (Swift renderer) applies patches → SwiftUI views
         │
         └──> Android client (Jetpack renderer) applies patches → Compose views
```

```
          ┌───────────────────────────────┐
          │         Gleam Server           │
          │  (Business Logic + State)      │
          └───────────────────────────────┘
                        │
                        ▼
          ┌───────────────────────────────┐
          │       Server Component / IR    │
          │  - Platform-agnostic Node tree│
          │  - Minimal patches / deltas   │
          │  - Initial snapshot           │
          └───────────────────────────────┘
                        │
          ┌─────────────┴─────────────┐
          │                           │
          ▼                           ▼
 ┌─────────────────┐         ┌─────────────────┐
 │ Web Renderer    │         │ Native Renderer │
 │ (Lustre client) │         │ (iOS / SwiftUI  │
 │                 │         │  or Android)    │
 │ - Receives JSON │         │                 │
 │   patches       │         │ - Receives same │
 │ - Applies DOM   │         │   patches       │
 │   diff / patch  │         │ - Maps IR nodes │
 │ - Sends events  │         │   → native views│
 │   back to server│         │ - Applies minimal│
 │                 │         │   updates       │
 └─────────────────┘         └─────────────────┘

```
