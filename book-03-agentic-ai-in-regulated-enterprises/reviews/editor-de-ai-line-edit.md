---
id: editor-de-ai-line-edit
type: editorial_report
style: de_ai_line_edit
style_label: De-AI & Line-Edit (Sepia / Humanizer)
title: De-AI & Line-Edit (Sepia / Humanizer) — Agentic AI Inside Regulated Enterprises
book_id: book-03-agentic-ai-in-regulated-enterprises
status: open
open_actions: 12
completed_actions: 0
chapters_reviewed:
- 01-inside-the-late-2026-ai-security-crisis
- 02-why-slideware-fails-bank-security-reviews-the-90
has_markup: true
updated_at: '2026-12-30T02:04:16.160510+00:00'
chapter_path: enterprise-architecture/book-03-agentic-ai-in-regulated-enterprises/chapters/02-why-slideware-fails-bank-security-reviews-the-90.md
latest_diff_path: enterprise-architecture/book-03-agentic-ai-in-regulated-enterprises/reviews/.diffs/02-why-slideware-fails-bank-secu-de-ai-line-edit.diff.json
applied: true
quality_score: 94
quality_score_before: 94
added_words: 224
removed_words: 357
---

# Editor Report: De-AI & Line-Edit (Sepia / Humanizer)
**Book:** Agentic AI Inside Regulated Enterprises (`book-03-agentic-ai-in-regulated-enterprises`)
**Status:** Open Actions · **Open Actions:** 12 (0 done) · **Chapters Reviewed:** 2

## Chapter Critiques, Editor Actions & Markup Effects

<!-- CHAPTER:01-inside-the-late-2026-ai-security-crisis -->
### Inside the Late-2026 AI Security Crisis (`01-inside-the-late-2026-ai-security-crisis`)
*Score:* 100 -> 100/100 · *Markup:* +0 / -0 words (0 passages) · *Status:* Applied · *Updated:* 2026-12-30 02:03 UTC

### **Developmental & Continuity Editorial Audit**
**Project:** *Enterprise Architecture in Practice* (Book 3)
**Chapter:** 1. Inside the Late-2026 AI Security Crisis
**Status:** High-Level Narrative Draft (Requires significant "De-Novelisation" and Architectural Grounding)

---

### **1. Executive Summary: The "Novelistic Trap"**
The current draft suffers from a significant **Genre Mismatch**. While the prompt asks for a professional non-fiction book for CIOs and Enterprise Architects, the prose is currently written as a **Techno-Thriller novel**. 

The "Grey dawn over London," "hushed corridors," and "fingers flying over the keyboard" are classic AI-generated narrative tropes (Slop). For an audience of CTOs and Architects, these descriptions are distracting and diminish the author's authority. We need to pivot from *storytelling* to *analytical narrative*—where the "story" is a high-fidelity case study used to illustrate a systemic architectural failure.

---

### **2. AI Slop & Cliché Detection (The "Tells")**
The following patterns were identified and require immediate removal:
*   **§1 Staging/Drama:** *"The autumn of 2026 dawned grey over London..."* (Pure fluff. A CIO doesn't care about the weather; they care about the breach.)
*   **§2 Inflation:** *"Sent shockwaves through the financial services sector."* (Overused AI cliché. Replace with specific impact: "Triggered a Tier-1 regulatory intervention.")
*   **§3 Rhythm by Rule:** *"The room fell silent, the gravity of their situation hanging thickly in the air."* (Classic "triad" of dramatic tension that adds zero information.)
*   **§4 Leftovers:** *"The question loomed large..."* (A filler phrase that signals a transition without providing a new fact.)

---

### **3. British English & Realism Audit**
*   **Terminology:** The use of "Centre" is correct. However, the "Office for Cybersecurity (OCS)" is a fictional entity in this context; the **NCSC** (National Cyber Security Centre) is the primary authority. Ensure the distinction between the NCSC and the **FCA** (Financial Conduct Authority) is sharp.
*   **Cadence:** The prose is currently too "breathless." British executive non-fiction should be "understated but authoritative." It should move from *description* to *diagnosis*.

---

### **4. Knowledge-Asymmetry & Architectural Depth**
As a 35-year veteran, Gary’s voice should be "spiky"—precise and technically grounded. The current draft is too vague on *how* the breach happened.
*   **Missing Detail:** Was it a "Shadow AI" deployment? A failure in the **CMDB**? A bypass of the **Change Advisory Board (CAB)**? A lack of **Model Governance**?
*   **The "Why":** The draft says "organizational culture and governance gaps." This is too broad. We need to specify: *e.g., "The bypass of the SDLC (Software Development Life Cycle) by a business unit seeking to meet a quarterly KPI."*

---

### **5. Continuity & Transition**
*   **Link to Chapter 2:** The "900-question gauntlet" in Chapter 2 is the *solution* to the chaos in Chapter 1. Chapter 1 must explicitly establish that the "Shadow AI" was deployed because the existing "gatekeeping" was either non-existent or too slow, creating a "security vs. speed" friction point.

---

### **6. Action Items**

- [ ] **Strip the "Purple Prose":** Remove all atmospheric descriptions (weather, "hushed corridors," "fingers flying"). Start the chapter with the incident's technical and regulatory impact.
- [ ] **Shift to "Analytical Narrative":** Rewrite the "Dr. Emma Thompson" scene. Instead of describing her "clouded eyes," describe the specific **metrics** on the screen (e.g., "Unauthorized API calls to a non-sanctioned LLM instance").
- [ ] **Inject Architectural Specifics:** Replace "organizational culture gaps" with specific architectural failures:
    - *Example:* Failure to map Agentic AI workflows to the existing **ServiceNow CMDB**.
    - *Example:* Lack of **Data Custody** controls in the RAG (Retrieval-Augmented Generation) pipeline.
- [ ] **Refine Regulatory Accuracy:** Ensure the interaction between the **NCSC**, **FCA**, and the **ICO** (Information Commissioner's Office) reflects actual UK regulatory workflows.
- [ ] **Strengthen the "Hook" for Ch 2:** End the chapter by explicitly stating that this crisis was the catalyst for the "900-question gauntlet" described in the next chapter.
- [ ] **Tone Check:** Ensure the "British Executive" voice is maintained—sober, precise, and focused on *governance* rather than *drama*.

---

**InkForge Note:** *The draft currently reads like a screenplay for a Netflix drama. We need to move the "camera" back into the boardroom and onto the architecture diagrams. Let’s turn the "shockwaves" into "systemic risks."*

#### Narrative Effect of Markup
No prose passages were altered in this pass; see the **Narrative Report** for the editor's commentary and checklist.
<!-- /CHAPTER:01-inside-the-late-2026-ai-security-crisis -->

<!-- CHAPTER:02-why-slideware-fails-bank-security-reviews-the-90 -->
### Why Slideware Fails Bank Security Reviews (The 900-Question Gauntlet) (`02-why-slideware-fails-bank-security-reviews-the-90`)
*Score:* 94 -> 94/100 · *Markup:* +224 / -357 words (12 passages) · *Status:* Applied · *Updated:* 2026-12-30 02:04 UTC

### **Developmental & Continuity Editorial Audit**

**Current Mode:** CONTINUITY | **Scene Heat Level:** 1/5
**Author Persona Alignment:** Gary Wallage (Chief Architect / Practitioner)

---

### **1. Continuity & Narrative Bridge Audit**
*   **Bridge from Ch 1 (The Crisis):** The transition is functional but lacks "connective tissue." Chapter 1 ends on the *need* for proactive resilience against adversarial attacks. Chapter 2 should immediately frame the "900-question gauntlet" as the **mechanism** by which that resilience is tested. 
    *   *Current State:* It jumps straight into the "whispered tales."
    *   *Required Adjustment:* A brief "connective" paragraph acknowledging that the 2026 crisis isn't just a theoretical threat; it is the reason why the "Gauntlet" has become so impenetrable.
*   **Bridge to Ch 3 (The Engine):** Chapter 3 introduces the "Frontier Deployment Engine" and "Air-Gapped Custody." 
    *   *Current State:* Chapter 2 identifies the *failures* (lack of monitoring, lack of transparency) but doesn't sufficiently "seed" the specific solution of air-gapping. 
    *   *Required Adjustment:* When discussing "Data Management Strategies," explicitly mention that for many regulated entities, "Cloud-native" is a non-starter, setting the stage for the air-gapped hardware solutions in Ch 3.

### **2. Author Voice & British English Audit**
*   **Tone Check:** The current draft leans slightly too far into "Business Storytelling" (e.g., *"Imagine walking into a boardroom..."*). Gary’s persona is a Chief Architect/Practitioner. The voice should be more **authoritative and clinical**, moving from "narrative fiction" to "expert testimony."
*   **Britishisms:** 
    *   *Success:* "Organisations," "Real-time."
    *   *Missed Opportunities:* The text feels slightly "Global English." To ground it in the UK context, ensure we refer to "Regulatory bodies" (FCA/PRA context) and "Data Residency" rather than just "Data Storage."
*   **Cliché Detection (Sloptrim):**
    *   *High Alert:* "Tale is whispered," "Staring down a firing squad," "Build a house on quicksand," "Move beyond mere slideware," "Shift in mindset." 
    *   *Action:* These are standard AI "inflation" patterns. They should be replaced with concrete architectural consequences (e.g., "The failure of a vendor to provide a deterministic data lineage map is a terminal point in a security review").

### **3. Knowledge-Asymmetry & Technical Depth**
*   **The "900 Questions":** For a Chief Architect audience, the "questions" need to feel more specific. Instead of "intricacies of data storage," refer to **"Data Lineage," "Inference Latency," "Model Drift,"** and **"Prompt Injection Mitigation."**
*   **The "Slideware" Definition:** The text defines slideware well as a lack of proof points, but it should more explicitly link this to the **"Proof of Concept (PoC) Trap"**—where a vendor shows a "happy path" demo that fails the moment it hits a production-grade security proxy.

---

### **Action Items**

- [ ] **Refine the Opening:** Remove the "whispered tales" and "firing squad" metaphors. Replace with a direct, authoritative statement on why the security review is the ultimate gatekeeper for Agentic AI.
- [ ] **Strengthen the Bridge from Ch 1:** Insert a transition sentence: *"The 2026 security crisis isn't a distant threat; it is the catalyst that has turned the standard security review into the '900-question gauntlet'."*
- [ ] **Inject Technical Specificity:** In the "Data Management" section, replace "secure, encrypted channels" with "hardened data planes" and "deterministic data lineage."
- [ ] **Seed Chapter 3:** In the "Monitoring Mechanisms" section, add a line about the limitations of "Software-defined" security in high-risk environments, hinting at the necessity of "Hardware-level" custody.
- [ ] **Sloptrim Pass:** Remove all "Imagine..." scenarios and "house on quicksand" analogies. Replace with "The reality is..." and "The architectural consequence is..."
- [ ] **UK Contextualisation:** Ensure "Regulated Financial Services" implies the specific rigour of the FCA/PRA expectations regarding operational resilience.

---

### **Humanised Sample (Opening Revision)**
*To demonstrate the shift from "Storyteller" to "Chief Architect":*

> "In the high-stakes environment of UK Central Government and Tier-1 financial services, the transition from an AI pilot to a production-grade deployment is governed by a formidable gatekeeper: the security review. Often referred to internally as the '900-question gauntlet,' this process is designed to strip away the marketing veneer of 'slideware' and expose the underlying architectural integrity of an agentic system. For many AI vendors, this isn't a mere administrative hurdle; it is a rigorous stress test of their data lineage, custody controls, and fail-safe mechanisms. If the architecture cannot withstand the scrutiny of a seasoned security auditor, the project ends before the first line of production code is ever deployed."

#### Narrative Effect of Markup
**Where / Beat:** Introduction to the regulatory landscape and the compliance barrier.

**What Changed:** Removed the "whispered tale" metaphor and the "firing squad" imagery. Replaced with more grounded, professional terminology ("well-known hurdle," "vetting process," "high-stakes interrogation").

**Narrative Effect:** This edit strips away the "AI-flavored" melodrama—which often relies on over-dramatized tropes like "whispered tales"—and replaces it with a tone of sober, professional gravity. By moving from a mythic struggle to a systemic reality, the text gains credibility with a professional audience. The shift from "staring down a firing squad" to a "high-stakes interrogation" maintains the tension but anchors it in a corporate environment, making the obstacle feel like a tangible, bureaucratic reality rather than a cinematic exaggeration.

***

**Overall Narrative Shift**
The editorial pass moves the piece from a "storyteller" persona to an "authoritative insider" persona. By removing flowery, evocative language in favor of precise, high-impact nouns, the text feels less like a marketing hook and more like a serious industry analysis. The pacing is tightened, and the voice becomes more grounded, ensuring the reader views the "900-question gauntlet" as a formidable professional barrier rather than a fictionalized obstacle.
<!-- /CHAPTER:02-why-slideware-fails-bank-security-reviews-the-90 -->
