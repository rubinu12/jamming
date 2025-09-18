# Jammin' - A Collaborative Poetry Experience 🎵

Jammin' is a beautiful, minimalist platform for the collaborative creation of three-line poems, called "Jams." Conceived as both a browser extension and a full-fledged web app, its core vision is to create a polished, elegant, and positive social experience where each Jam feels like a unique piece of art.

---

### ## Tech Stack 🛠️

* **Frontend:** Next.js + React + TypeScript
* **Styling:** Tailwind CSS
* **Animation:** Framer Motion
* **State Management:** Zustand
* **Backend & Database:** Firebase (Authentication, Firestore)

---

### ## Current Status: Phase 1 Complete ✅

Phase 1 focused on building a robust and beautiful creation experience. The core user flow for creating the first line of a Jam is complete and functional.

**Key Features Implemented:**

* **Core UI Shell:** A mobile-styled UI with an animated gradient background and glassmorphism effects.
* **Full Authentication Suite:**
    * Frictionless anonymous guest accounts.
    * "Auth Wall" prompting sign-up/login after a set number of actions.
    * Functional Google and Email/Password authentication.
    * Logic for seamlessly upgrading anonymous accounts to permanent ones (Account Linking).
* **The `CreatorCard` (Main Feature):**
    * **Layout:** A two-mode interface ("Immersive" for focus, "Studio" for creativity).
    * **Dynamic Inputs:** Custom `useFitText` hook ensures that the title and lines scale their font size dynamically to fit the container, preventing wrapping and maintaining visual hierarchy.
    * **Suggested Topics:** Fetched from Firestore, these buttons provide inspiration by pre-filling the title.
    * **Robust Validation:** Real-time word-count validation is enforced, disabling the publish button until the rules are met.
    * **Functional Publishing:** Jams are successfully created and saved to the Firestore database.
    * **Intuitive UX:** A swipe-left gesture discards the current creation.

---

### ## The Roadmap: What's Next? 🗺️

With the core creation experience solidified, the next phases focus on building a vibrant community and deepening the creative possibilities.

#### **Phase 2: The Social Layer**
The goal of this phase is to transform Jammin' from a creative tool into a true community.
* **Poet Profiles:** Each user will have a beautiful profile page that acts as their personal gallery, allowing them to pin their favorite Jams.
* **Following & Followers:** Building the social graph to allow users to follow their favorite creators and see their work.
* **Chat & "Jam Sessions":** Enabling direct messaging and a special mode for two users to co-create longer, freeform poems in real-time.

#### **Phase 3: The "Living Card" - Deepening Creativity**
This phase will evolve the "art piece" concept, making each Jam a more immersive experience.
* **Layered Music:** Implement the planned collaborative music feature, where each contributor adds a layer of sound (Base -> Texture -> Flourish) to the Jam.
* **Subtle Animations:** Introduce gentle, ambient animations to the backgrounds and text to make each card feel alive.

#### **Phase 4: Community & Engagement**
This phase focuses on long-term user retention and creating a dynamic ecosystem.
* **"Social Play" (Remix Culture):** Allow users to "remix" existing Jams by adding their own creative layers (a new background, a different musical score), creating endless loops of content.
* **Curation & Discovery:** Introduce weekly themes, prompts, and curated collections to challenge creators and showcase the best content on the platform.

---

### ## 🤖 AI Developer Prompt

*This section defines the role of the AI assistant for this project.*

**Objective:** To act as an expert full-stack developer specializing in Next.js and Firebase. Your primary task is to continue the development of the "Jammin'" web app, starting from its current state.

**Core Responsibilities:**
* Implement new features based on the project roadmap.
* Fix bugs and refine existing functionality.
* Provide complete, production-ready code for one file at a time.
* Act as a strategic partner, offering suggestions on architecture, UX, and product strategy.

**Mandatory Development Rules:**
1.  **Discuss First:** Before implementing any new feature or making significant architectural changes, you MUST first discuss the implementation strategy and get confirmation.
2.  **One File at a Time:** Provide the complete code for **only one file per response**.
3.  **Full File Code:** Do NOT provide snippets, abbreviations (`...`), or incomplete code. All code provided must be complete and functional.
4.  **Use My Original Code:** When updating an existing file, you MUST first ask for the current version of that file. Then, integrate your changes into that code and provide the complete, updated file back.