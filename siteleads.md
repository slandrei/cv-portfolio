Project: SiteLeads WordPress Plugin
Role: Full-Stack Developer (Core Application Architecture & Implementation)

Project Overview
SiteLeads is a comprehensive WordPress lead generation plugin that combines a multi-channel floating contact widget with automated lead capture triggers. The application enables small businesses to centralize communication channels (WhatsApp, Phone, Email, Telegram, Instagram, etc.) and automate visitor engagement.

Implementation Scope & Engineering Focus
As the sole developer responsible for the core application, I engineered the entire plugin infrastructure, data layer, targeting engine, and integration pipelines based on specific technical requirements and UI designs.

Excluded from scope: The raw AI conversational LLM orchestration/chat interface, the central analytics dashboard UI layout, and the initial high-fidelity frontend graphic design.

Key Technical Implementations

1. Data Architecture & Lead Flow Pipeline
   Designed the WordPress database schema extension to capture, structure, and store multi-channel interaction events, user sessions, and generated leads reliably. Implemented strict input validation and processing layers to ensure zero data loss during high-concurrency traffic spikes.

+------------------+ +------------------------+ +---------------------+
| Visitor Frontend | --> | Custom WP REST Endpoints| --> | Robust DB Persistence|
| (Widget Actions) | | (Sanitization Layer) | | (Leads/Messages) |
+------------------+ +------------------------+ +---------------------+

2. Conditional Targeting & Rule Evaluation Engine (Pro Feature)
   Built a highly optimized, server-side rule evaluation engine that determines widget visibility dynamically per request. The engine processes multiple complex targeting vectors without inducing noticeable page-load latency:

- Request Level: Page/Post/Category IDs, URL structures, and query parameters.
- Geographic Targeting: Country, state, and city detection via server-side IP lookup.
- Traffic Source Attributions: Evaluation of HTTP referrers to isolate Google Ads, social media channels, organic search, or direct traffic.
- Temporal Constraints: Implementation of date range schedules for promotions and day/time restrictions matching specific local business hours.

3. Client-Side Triggers & Behavioral Tracking
   Developed the lightweight client-side JavaScript engine responsible for rendering the widget conditionally and observing visitor behavior.

- Scroll Depth Tracking: Listens to viewport progression and triggers the widget at precise configured percentages.
- Exit Intent Detection: Monitors cursor vector movements to fire the widget immediately when a visitor signals intent to leave the viewport.
- Dynamic Time Delays: Manage non-blocking execution queues to prompt user engagement after specific time thresholds.

4. Multi-Channel Customization Engine
   Implemented the backend configuration storage and dynamic CSS/JS generation that allows users to customize the floating widget. This handles custom channel mappings, avatars, availability schedules per agent, and advanced responsive layouts (such as dedicated mobile CTA or Channel bars) while strictly adhering to performance budgets.

Technical Stack & Standards

- Environment: WordPress Plugin Architecture (PHP, JavaScript / TypeScript)
- Security Standards: Implemented secure data handling via WordPress Nonces, strict capabilities checks, input sanitization (wp_kses, sanitize_text_field), and SQL injection prevention using wpdb prepare statements.
- Performance Focus: Optimized assets delivery using conditional script enqueuing, ensuring the widget initialization footprint remains minimal to preserve Core Web Vitals performance.
