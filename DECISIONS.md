# DECISIONS.md: PulseTrace Landing Page Design & Technical Rationale

### ### 1. Why this ingestion strategy over the obvious alternative I rejected?

I chose a **client-side simulated ingestion approach** for the PulseTrace landing-page demo instead of building a real backend ingestion pipeline. The obvious alternative was to connect the page to a live telemetry/API stream, but that would have shifted the focus from the premium product experience to backend infrastructure and setup.

For this assessment, the goal was to make the product value immediately understandable within the first few seconds. Simulated trace events let me control the data shown in the demo, making the latency waterfall, P99 metrics, regression states, and JSON payloads predictable and visually clear without pretending they are real production measurements.

This approach also kept the page fast, self-contained, and easy to deploy as a static site. With more time, I would replace the simulated events with a real ingestion layer that accepts telemetry, processes trace data, and streams live events into the monitoring interface.

### 2. One trade-off made under the time limit, and what you would do with a real week.
The primary trade-off was implementing **client-side state mock simulations** for the dashboard visuals rather than a live-streaming data pipeline. Currently, the latency spikes and regressions are hard-coded loops designed to feel alive, but they lack the unpredictability of real network traffic.

With a full week, I would replace these mocks with an **embedded sandbox environment**. This would involve a lightweight backend (or a robust Web Worker simulation) that allows users to trigger "chaos events" in a demo environment and watch PulseTrace catch the regression in real-time. We’d move from a visual loop to a functional playground with real trace payloads and interactive filtering.

### 3. Where did you use AI tools, and what did you personally verify or change afterward?
I leveraged AI to accelerate the **initial component boilerplate and Tailwind color scheme**, particularly for establishing the Zinc/Violet/Emerald palette and mapping the base layout of the dashboard metrics. 

However, the "polish" was manual and surgical. I personally audited the **mobile overflow at 390px** to ensure zero horizontal scroll, tuned the **Framer Motion spring physics** (adjusting stiffness and damping to remove visual lag), and performed a complete **copy audit**. I stripped every AI-generated buzzword ("game-changing," "seamless") and replaced them with authentic developer-first terminology focused on eBPF, kernel-level tracing, and P99 latency distribution.
