# SiteLeads — WordPress Lead Generation & AI Chatbot Platform

**Role:** Core Architect & Lead Full-Stack Developer (70% Development Ownership)  
**Project Type:** Advanced WordPress Plugin & SaaS Integration

---

## 🚀 Executive Summary

**SiteLeads** is a professional WordPress lead generation and messaging plugin that transforms websites into 24/7 client-acquisition machines. It combines a multi-channel floating contact widget (integrating WhatsApp, Messenger, Telegram, email, and call triggers) with a custom AI Assistant that automatically greets visitors, answers their questions, and qualifies leads.

As the **Lead Developer**, I architected and built the entire plugin from the ground up. I was responsible for designing the core plugin lifecycle, custom database extensions, the server-side targeting/scheduling engine, and all client-side behaviors. While the raw AI LLM conversational backend and initial design mockups were provided, I engineered all backend dashboard configurations, visual customization modules, real-time live preview simulators, and personally implemented the vast majority of the frontend widgets design and responsive layouts.

### 🏆 Key Accomplishments
*   **End-to-End Plugin Infrastructure & Settings Control Panel:** Architected the database schemas, secure REST endpoints, and the complete 4-step administrative dashboard featuring a real-time live-preview widget simulator.
*   **High-Performance Server-Side Targeting Engine:** Engineered a latency-free rule evaluation system supporting geographic IP lookups, referrer source tracking, specific URL routing, and temporal business hours scheduling.
*   **Interactive Frontend Widgets & Behavioral Trigger Suite:** Developed exit-intent cursor vectors, scroll depth percentage triggers, and responsive custom layouts (e.g., Channels Bar, CTA Bar) with low performance budgets.

---

## 🛠️ Tech Stack & Architecture

- **Languages & Core Tech:** PHP (WordPress Plugin API, OOP, Custom Database Tables), JavaScript.
- **Storage & Database:** WordPress Custom Database schemas optimized for high-concurrency event tracking.
- **REST API:** Custom WP REST API routes for non-blocking asynchronous event capture.
- **Security & Guidelines:** Secure Nonces validation, strict capability checks (`manage_options`), SQL injection protection (`$wpdb->prepare`), and rigorous input/output sanitization (`wp_kses`, `sanitize_text_field`).

---

## 🧠 Core Engineering Achievements

### 1. Unified Admin Dashboard & Live Preview Simulator

I built the entire backend settings dashboard, split into a clear 4-step wizard structure (Channel Selection, Visual Customization, Targeting & Display Triggers, and AI Assistant Settings):

- **Live Preview Interface:** Developed a real-time JS-powered viewport simulator in the dashboard that shows changes to widgets (colors, layouts, buttons, icons, avatars, and positioning) instantly before saving.
- **Analytics & Leads Tracking:** Built the dashboard sections for **Analytics**, **Messages**, and **Leads**, enabling business owners to gather interaction statistics, count messages sent to AI agents, and manage qualified contact details in a single view.

### 2. High-Performance Server-Side Rule & Targeting Engine

To support pro features without introducing page-load latency, I built a highly optimized server-side rule evaluation engine. It filters widget visibility based on several complex vectors dynamically on every request:

- **Geographic Targeting:** Detects visitor location (Country, State, City) using server-side IP lookup caches.
- **Traffic Source Attributions:** Evaluates HTTP referrers to serve specific layouts for traffic coming from Google Ads, social networks, or organic searches.
- **Temporal Constraints:** Day & time schedules (showing widgets only during local business hours) and calendar ranges for marketing campaigns.
- **Page Targeting:** Precise inclusion/exclusion rules mapping to Page IDs, URL parameters, categories, or post types.

### 3. Non-Blocking Client-Side Trigger Suite

Created a lightweight client-side JavaScript engine to monitor visitor behaviour and fire greeting cards or widgets dynamically:

- **Exit Intent Detection:** Tracks the mouse vector velocity and trajectory to trigger widgets instantly when a user's cursor attempts to exit the viewport.
- **Scroll Depth Tracking:** Evaluates real-time scrolling percentages and triggers greetings at precise thresholds.
- **Execution Queues:** Manages delay triggers using requestAnimationFrame/non-blocking loops to preserve PageSpeed and Core Web Vitals performance.

### 4. Custom Database & REST Lead Pipeline

Designed the WordPress database extension structure to write multi-channel click events and qualified leads securely:

```
+-------------------+      +-------------------------+      +-----------------------+
|  Visitor Browser  | ---> | Custom WP REST Endpoint | ---> | Database Persistence  |
| (Widget Triggers) |      | (Nonce & Security Sift) |      |  (Leads & Messages)   |
+-------------------+      +-------------------------+      +-----------------------+
```

- Ensured transactional integrity and zero data loss under concurrent traffic spikes.

---

## 💡 Key Benefits of the Plugin

- **Centralized Multi-Channel Support:** Consolidates 14+ channels (WhatsApp, phone, Messenger, Instagram, SMS, WeChat, Discord, etc.) in a single, visually appealing floating layout.
- **Automated Customer Qualification:** Integrates AI chatbot statistics with direct lead capture, feeding contacts directly to the local WordPress database.
- **Premium Visual Configurations:** Renders distinct desktop and mobile layouts (CTA bar, Channels bar) adapting to brand colors without heavy stylesheet footprints.
