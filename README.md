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
