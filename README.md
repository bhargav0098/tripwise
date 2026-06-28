# 🧭 TripWise AI — Smart Student Travel Planner

TripWise is a premium, AI-powered travel planning application designed to help students and budget-conscious travelers design perfect adventures. It transforms high-level goals into detailed, dependency-aware itineraries with interactive maps and high-performance offline PDF export capabilities.

🔗 **Live Demo:** [https://trip-wise-vert.vercel.app/](https://trip-wise-vert.vercel.app/)

---

## 🚀 Key Features

* **📅 30-Day Itinerary Support:** Unlike standard planners, TripWise uses a dynamic backend chunking engine to generate detailed plans for extended trips up to a full month without timing out[cite: 3].
* **🗂️ Tabbed Navigation UI:** A sleek, focused frontend layout that replaces endless scrolling with optimized, interactive daily views[cite: 3].
* **📄 High-Performance PDF Export:** Export your entire multi-day trip into a beautifully styled, high-resolution PDF document for seamless offline access while traveling[cite: 3].
* **🗺️ Interactive Visual Routes:** Powered by Leaflet and OpenStreetMap, every suggested activity is dynamically geocoded and pinned on an interactive visual route map[cite: 3].
* **🛡️ Survival Budget Guardrails:** Built-in mathematical validation ensures travel plans never drop below an absolute "survival baseline" of $10/day per person[cite: 3].
* **💰 Dynamic Budget Allocation:** Funds are intelligently distributed across the entire trip timeline to prevent early budget exhaustion in the final days[cite: 3].

---

## 🛠️ Technical Challenges & Solutions

### 1. The "OKLAB" PDF Crash
* **Problem:** Modern Tailwind v4 styling uses sophisticated high-gamut color spaces (`oklab()` / `oklch()`) that caused standard `html2canvas` builds to crash or render completely blank canvases during PDF generation[cite: 3].
* **Solution:** Migrated the export layer to `html2canvas-pro`, a specialized modern fork that correctly parses high-resolution color space functions, and implemented an absolute off-screen capture wrapper for perfect, reliable rendering[cite: 3].

### 2. API Token Limit Constraints
* **Problem:** Requesting a comprehensive 30-day itinerary in a single inference call regularly exceeded LLM output token limits, resulting in truncated JSON structures or shallow, low-quality descriptions[cite: 3].
* **Solution:** Built a frontend **Windowed Output Loop**[cite: 3]. TripWise now sequentially requests iterative 5-day "chunks" from the AI engine, intelligently merging the responses while subtracting expenses from a rolling budget ledger[cite: 3].

### 3. Layout Containment & Z-Indexing Issues
* **Problem:** Complex portal overlays (like the Developer Profile modal) were getting visually clipped by parent containers with `overflow: hidden` rules or pinning incorrectly to layout viewports[cite: 3].
* **Solution:** Refactored critical global UI elements to use **React Portals**, decoupling them completely from the local component DOM sub-tree and mounting them directly to the main document body for robust layout-independent positioning[cite: 3].

---

## 📦 Tech Stack

* **Frontend:** Next.js 16 (App Router), Tailwind CSS v4, Lucide Icons[cite: 3]
* **Backend:** Next.js API Routes (Serverless Architecture)[cite: 3]
* **AI Engine:** gemini (Llama 3.3 70B) & Together AI (Llama 3.1 8B)[cite: 3]
* **Mapping UI:** Leaflet.js & OpenStreetMap API[cite: 3]
* **PDF Compilers:** html2canvas-pro & jsPDF[cite: 3]

---

## ⚙️ Local Development Setup

To get a local instance up and running, follow these simple installation steps:

```bash
# 1. Clone the repository
git clone [https://github.com/bhargav-ram/tripwise-ai.git](https://github.com/bhargav-ram/tripwise-ai.git)

# 2. Navigate to the project directory
cd tripwise-ai

# 3. Install project dependencies
npm install

# 4. Set up environment variables (.env.local)
GROQ_API_KEY=your_groq_api_key
TOGETHER_API_KEY=your_together_api_key

# 5. Start the local development server
npm run dev
