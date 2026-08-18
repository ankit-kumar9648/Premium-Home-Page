# DECISIONS.md: PulseTrace Landing Page Design & Technical Rationale

### 1. Why this presentation/layout strategy over the obvious alternative?
The standard "SaaS landing page" template relies on generic feature cards and stock illustrations to explain value. I rejected this in favor of a **"Show, Don't Tell"** strategy centered around a high-fidelity interactive latency trace card above the fold. 

For a developer-first product like PulseTrace, the value isn't in a promise; it's in the granularity of the data. By placing a realistic trace waterfall and a JSON regression snippet front-and-center, we immediately satisfy the technical curiosity of the visitor. This approach builds instant credibility by demonstrating exactly what the tool captures—eBPF-level insights—rather than hiding behind marketing abstractions.

### 2. One trade-off made under the time limit, and what you would do with a real week.
The primary trade-off was implementing **client-side state mock simulations** for the dashboard visuals rather than a live-streaming data pipeline. Currently, the latency spikes and regressions are hard-coded loops designed to feel alive, but they lack the unpredictability of real network traffic.

With a full week, I would replace these mocks with an **embedded sandbox environment**. This would involve a lightweight backend (or a robust Web Worker simulation) that allows users to trigger "chaos events" in a demo environment and watch PulseTrace catch the regression in real-time. We’d move from a visual loop to a functional playground with real trace payloads and interactive filtering.

### 3. Where did you use AI tools, and what did you personally verify or change afterward?
I leveraged AI to accelerate the **initial component boilerplate and Tailwind color scheme**, particularly for establishing the Zinc/Violet/Emerald palette and mapping the base layout of the dashboard metrics. 

However, the "polish" was manual and surgical. I personally audited the **mobile overflow at 390px** to ensure zero horizontal scroll, tuned the **Framer Motion spring physics** (adjusting stiffness and damping to remove visual lag), and performed a complete **copy audit**. I stripped every AI-generated buzzword ("game-changing," "seamless") and replaced them with authentic developer-first terminology focused on eBPF, kernel-level tracing, and P99 latency distribution.
