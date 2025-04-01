# System Architecture (C4 Model)

## Context
- AURA interacts with users, Vercel, Chart.js, and LocalStorage. Future: Stripe integration.

## Containers
- **Web App**: Client-side SPA.
- **Vercel**: Hosts static files.
- **Chart.js CDN**: Graphing lib.
- **LocalStorage**: Data store.
- **(Future) Backend API/Database**: For auth and payments.

## Components
- **UI Layer**: Renders interface.
- **Logic Layer**: Core functionality.
- **Storage Adapter**: LocalStorage bridge.
- **Chart Renderer**: Graphing logic.
- **Premium Controller**: Signup/premium logic.

## Code
- **script.js**: Event listeners, functions (e.g., updateMoodChart), variables (e.g., isPremium).