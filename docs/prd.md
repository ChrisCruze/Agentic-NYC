# Agentic NYC: Build-Then-Dine Product Requirements Document (PRD)

## Goals and Background Context

### Goals

- Enable 80+ AI Week NYC attendees to successfully create personalized AI agents that represent their identity, interests, and social goals
- Demonstrate AI-mediated social matching that produces higher satisfaction than random assignment or traditional networking
- Build observable simulation environment where users can watch their agents interact and form connections in real-time
- Generate curated dining groups (4-6 people) with transparent reasoning that users trust and attend
- Deliver educational experience teaching core agentic system principles (perception, reasoning, action loops) through hands-on creation
- Validate technical architecture (Firebase + OpenAI) at scale supporting 100+ concurrent users during live event
- Establish modular, extensible foundation for future multi-event platform and persistent AI social economy

### Background Context

Traditional networking events suffer from inefficient matching, relying on chance encounters and surface-level conversations that often fail to identify genuine compatibility. The Agentic NYC: Build-Then-Dine platform addresses this by empowering users to create AI agents that interact in a simulated social environment, discovering compatibility through observable interactions before translating those digital connections into real-world curated dining experiences.

This project serves dual purposes: (1) a functional networking platform debuting at AI Week New York 2025 (October 8, 2025) where participants will build agents during a guided workshop and experience AI-facilitated networking through an optional supper club, and (2) a research experiment exploring how AI agents can mediate authentic human connections in the emerging "agentic internet" era. The platform combines transparency (users observe agent interactions), education (teaching agentic system design), and immediate physical manifestation (AI-generated matches become real dinner groups) to create a complete loop from digital exploration to human connection.

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2025-10-05 | 1.0 | Initial PRD creation based on Project Brief | Mary (Business Analyst) |

---

## Requirements

### Functional Requirements

**FR1**: The system shall provide Google Sign-In authentication via Firebase Auth, allowing users to create accounts and log in securely with their Google credentials.

**FR2**: The system shall provide a guided agent creation interface that collects user input for agent identity (name, bio), interests (tags/keywords), values (personality dimensions), and social goals (what user wants from connections).

**FR3**: The system shall generate and display an agent preview showing a visual or textual summary of the newly created agent before the user confirms submission.

**FR4**: The system shall store agent profiles in Firebase Realtime Database with user association, enabling retrieval and modification.

**FR5**: The system shall execute a simulation engine via Firebase Cloud Functions that runs periodic interaction loops where agents perceive each other, reason about compatibility using OpenAI API, and take actions (approach, engage, group formation).

**FR6**: The system shall provide a real-time simulation observer UI displaying agents as visual entities (avatars/nodes) with live interaction logs showing agent "thoughts" and "conversations" as they interact.

**FR7**: The system shall generate curated dining groups (4-6 people per group) based on analysis of agent interaction logs, with transparent reasoning explaining why each group was formed.

**FR8**: The system shall display match results to users showing their assigned group members with profiles and detailed match rationale.

**FR9**: The system shall provide an admin dashboard for event organizers to monitor agent creation progress, view simulation status, and manually trigger match generation.

**FR10**: The system shall log all agent interactions (perception, reasoning, actions) to Firebase Realtime Database for analysis and debugging.

**FR11**: The system shall allow users to view their own agent's interaction history and reasoning process during and after the simulation.

**FR12**: The system shall support user opt-out from the supper club while maintaining their participation in the agent creation and simulation experience.

**FR13**: The system shall provide onboarding screens explaining core agent concepts (perception, reasoning, action loops) before users begin agent creation.

**FR14**: The system shall validate agent profile inputs to prevent empty or invalid submissions (e.g., minimum bio length, at least one interest tag).

**FR15**: The system shall display simulation status indicators (running, completed, error states) to users in real-time.

### Non-Functional Requirements

**NFR1**: The system shall support 100+ concurrent users during peak event hours without performance degradation or crashes.

**NFR2**: Agent profile creation shall complete in under 3 seconds from form submission to confirmation.

**NFR3**: Simulation view shall update in real-time with less than 1 second latency between agent actions and UI updates.

**NFR4**: Match generation shall complete for 100 agents in under 5 minutes.

**NFR5**: The system shall maintain 99.5% uptime during the October 8, 2025 event (6:00 PM - 9:00 PM EDT).

**NFR6**: OpenAI API costs shall not exceed $2.00 per successful match generated.

**NFR7**: The system shall implement rate limiting on OpenAI API calls to prevent cost overruns and stay within budget constraints ($15K total development budget).

**NFR8**: The web application shall be responsive and functional on desktop, tablet, and mobile browsers (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+).

**NFR9**: The system shall implement secure API key management using Firebase environment configuration, with no secrets exposed in client-side code.

**NFR10**: User data shall be stored with minimal PII collection, with clear consent for simulation participation displayed during onboarding.

**NFR11**: The system shall implement content moderation for user-generated agent profiles to detect and flag offensive or inappropriate content before entering simulation.

**NFR12**: Firebase Realtime Database usage shall stay within free tier limits where feasible (10GB/month storage, appropriate indexing for query performance).

**NFR13**: The system shall provide clear error messages and recovery paths when failures occur (e.g., OpenAI API timeout, database connection loss).

**NFR14**: The codebase shall be maintainable with clear separation of concerns, modular components, and inline documentation for key functions.

---

## User Interface Design Goals

### Overall UX Vision

The user experience should feel **playful yet insightful**—combining the curiosity of watching a simulation unfold with the tangible value of making real-world connections. Users should feel a sense of ownership and agency over their AI representative while understanding that the system operates transparently, not as a black box. The interface should teach agentic concepts experientially through intuitive visual metaphors (agents as entities that perceive, think, and act) rather than technical jargon. Above all, the UX must minimize friction during the live event where users have limited time and attention.

### Key Interaction Paradigms

- **Guided Progressive Disclosure**: Agent creation uses a step-by-step wizard that reveals complexity gradually, teaching concepts as users progress
- **Passive Observation Mode**: During simulation, users watch rather than control—emphasizing agent autonomy while maintaining transparency
- **Real-Time Feedback**: Live updates and status indicators keep users engaged and informed about simulation progress
- **Transparent Reasoning**: Match results display detailed explanations (not just recommendations) to build trust
- **Mobile-First Responsive**: Interface adapts gracefully across device sizes since users may be using phones during the event

### Core Screens and Views

1. **Welcome/Onboarding Screen**: Explains core agent concepts (perception, reasoning, action loops) and sets expectations for the experience
2. **Login Screen**: Simple Google Sign-In button with event branding
3. **Agent Creation Wizard**: Multi-step form collecting identity, interests, values, and social goals with inline help and examples
4. **Agent Preview Screen**: Visual/textual summary of created agent with option to edit before confirming
5. **Simulation Observer Dashboard**: Main view showing all agents as visual entities (nodes/avatars) with interaction logs, activity feed, and status indicators
6. **My Agent Detail View**: Focused view of user's own agent showing its interaction history and reasoning
7. **Match Results Screen**: Display of assigned dining group with member profiles and detailed match reasoning
8. **Admin Dashboard**: Event organizer view with agent creation progress, simulation controls, and match generation trigger

### Accessibility

**WCAG AA compliance** for core user flows (agent creation, simulation viewing, match results). Specific requirements:
- Keyboard navigation support for all interactive elements
- Sufficient color contrast ratios (4.5:1 for text)
- Alt text for visual agent representations
- Screen reader compatible labels and ARIA attributes
- Responsive text sizing without breaking layout

### Branding

- **Event-Aligned Visual Identity**: Incorporate AI Week New York 2025 branding elements (logos, colors) to create cohesive festival experience
- **Playful Tech Aesthetic**: Modern, clean design with subtle sci-fi/simulation motifs (think glowing nodes, network graphs, minimal animations)
- **Human-First Messaging**: Copy and microcopy emphasize human connection as the goal, AI as the enabler
- **Color Palette**: TBD—coordinate with Pulse NYC brand guidelines; suggest tech-forward colors (blues, purples, teals) with warm accent colors for human connection aspects
- **Typography**: Clean, readable sans-serif for body text; potentially a distinctive display font for headings that conveys innovation

### Target Device and Platforms

**Web Responsive (all device sizes)**
- Primary: Desktop/laptop browsers (users building agents during workshop)
- Secondary: Mobile browsers (users checking simulation status, viewing matches on-the-go)
- Minimum supported viewport: 320px width (small phones)
- Optimized breakpoints: Mobile (<768px), Tablet (768-1024px), Desktop (>1024px)

---

## Technical Assumptions

### Repository Structure

**Monorepo**: Single repository containing frontend application, Firebase Cloud Functions (backend), and shared TypeScript types/utilities. This choice supports rapid development with a small team, ensures type safety across client and server code, and simplifies deployment coordination for the tight October deadline.

**Rationale**: With a 4-month timeline and small team (1-2 engineers), a monorepo reduces context switching and dependency management overhead. Shared types between frontend and backend prevent integration bugs.

### Service Architecture

**Serverless Architecture within Monorepo**:
- **Frontend**: React/Next.js application deployed to Firebase Hosting or Vercel
- **Backend**: Firebase Cloud Functions (Node.js/TypeScript) for simulation engine, match generation, and admin operations
- **Database**: Firebase Realtime Database for agent profiles, interaction logs, and real-time simulation updates
- **Authentication**: Firebase Auth with Google Sign-In provider
- **External Services**: OpenAI API for agent reasoning and compatibility analysis

**Event-Driven Design**:
- Database triggers (onWrite, onCreate) initiate cloud functions
- Simulation engine runs as scheduled function or manual trigger
- Real-time listeners in frontend update UI automatically

**Rationale**: Serverless eliminates infrastructure management, scales automatically for event traffic spikes, and leverages Firebase's real-time capabilities essential for live simulation updates. OpenAI API integration is straightforward via HTTP requests from cloud functions.

### Testing Requirements

**Unit + Integration Testing**:
- **Unit Tests**: Jest for critical business logic (agent profile validation, match generation algorithms, cost tracking utilities)
- **Integration Tests**: Firebase Emulator Suite for testing cloud functions with database interactions locally
- **Manual E2E Testing**: Playwright or Cypress for critical user flows (agent creation wizard, simulation viewing) run manually before deployment
- **Load Testing**: Artillery or similar tool to validate 100+ concurrent user target before October event

**Coverage Targets**:
- 70%+ coverage for backend cloud functions (simulation engine, match generation)
- Key frontend components tested (agent creation form validation, real-time listeners)
- At least one full E2E flow tested per core user journey

**Rationale**: Given the tight timeline and research nature, we prioritize testing critical paths (simulation logic, match generation) over 100% coverage. Manual E2E testing reduces tooling setup overhead while ensuring core flows work. Load testing is essential given the live event dependency.

### Additional Technical Assumptions and Requests

- **TypeScript Everywhere**: Both frontend and cloud functions use TypeScript for type safety and developer productivity
- **Code Formatting**: Prettier + ESLint configured for consistent code style across team
- **Version Control**: Git with GitHub, standard branch protection on main, PR-based workflow
- **CI/CD**: GitHub Actions for automated testing and deployment to Firebase (staging and production environments)
- **Environment Management**: Separate Firebase projects for development, staging, and production; environment variables managed via Firebase config
- **Cost Monitoring**: Implement custom dashboard or alerts tracking Firebase and OpenAI API usage in real-time to prevent budget overruns
- **Logging and Observability**: Firebase Cloud Functions logging + custom structured logs for debugging simulation behavior; consider basic error tracking (Sentry free tier)
- **Data Retention**: Interaction logs and match results stored for post-event analysis; user profiles deleted 30 days post-event per privacy policy
- **API Rate Limiting**: Implement exponential backoff and retry logic for OpenAI API calls; circuit breaker pattern if API becomes unavailable
- **Simulation Configuration**: Simulation parameters (interaction frequency, duration, group size targets) exposed as configurable constants for easy tuning

---

## Epic List

### Epic 1: Foundation & Agent Creation
**Goal**: Establish project infrastructure with Firebase authentication, database setup, and a functional agent creation flow that allows users to define their AI agents. Deliver a working agent profile creation system that persists data and provides user confirmation.

### Epic 2: Simulation Engine & Observer Interface
**Goal**: Build the core simulation engine that executes agent interaction loops using OpenAI API and create a real-time observer UI where users can watch agents interact. Deliver observable multi-agent social dynamics with transparent reasoning.

### Epic 3: Match Generation & Results Display
**Goal**: Implement the match generation algorithm that analyzes interaction logs to form curated dining groups and build the UI to present match results with transparent reasoning. Deliver the complete matching experience from simulation to dining group assignment.

### Epic 4: Admin Tools & Event Operations
**Goal**: Provide event organizers with administrative controls to monitor the system, manage simulation execution, and handle edge cases during the live event. Ensure operational readiness for October 8, 2025.

---

## Epic 1: Foundation & Agent Creation

**Epic Goal**: Establish the foundational project infrastructure including repository setup, Firebase configuration, authentication, database schema, and deployment pipeline. Deliver a complete agent creation flow that allows users to define their AI agents through a guided interface, preview their creation, and persist it to the database. This epic provides the essential building blocks and first tangible user-facing value (users can successfully create agents).

### Story 1.1: Project Bootstrap & Firebase Setup

As a **developer**,
I want **a properly initialized monorepo with Firebase project configuration, TypeScript setup, and basic deployment pipeline**,
so that **the team can begin building features with a solid foundation and consistent tooling**.

**Acceptance Criteria**:
1. Monorepo created with package.json, TypeScript configuration, and folder structure for frontend (`/app`), cloud functions (`/functions`), and shared code (`/shared`)
2. Firebase project initialized with development and production environments configured
3. Firebase Realtime Database and Firebase Auth services enabled in both environments
4. Environment variable management set up using Firebase config with placeholders for OpenAI API key
5. Basic CI/CD pipeline configured with GitHub Actions to run linting and type checking on PRs
6. README.md includes setup instructions for new developers (install dependencies, Firebase login, deploy to dev)
7. A basic "Hello World" cloud function deploys successfully and is callable

### Story 1.2: Google Sign-In Authentication

As a **user**,
I want **to sign in with my Google account**,
so that **I can securely access the platform and create my AI agent**.

**Acceptance Criteria**:
1. Firebase Auth configured with Google Sign-In provider enabled
2. Frontend displays a welcome/login screen with "Sign in with Google" button
3. Clicking sign-in button triggers Google OAuth flow and authenticates user
4. Upon successful authentication, user's UID and basic profile (name, email, photo) are available in frontend application state
5. Frontend displays authenticated user's name and profile photo in a header/navigation area
6. Unauthenticated users are redirected to login screen when attempting to access protected routes
7. Sign-out functionality allows users to log out and clears authentication state

### Story 1.3: Database Schema & Agent Profile Model

As a **developer**,
I want **a well-defined database schema for storing user and agent profile data**,
so that **we can persist agent information reliably and query it efficiently**.

**Acceptance Criteria**:
1. Firebase Realtime Database schema designed with paths for `/users/{uid}` (basic user info) and `/agents/{agentId}` (agent profile data)
2. Agent profile model defined with fields: agentId (unique), userId (creator), name, bio, interests (array), values (object/array), socialGoals (string), createdAt (timestamp), status (draft/active)
3. TypeScript interfaces for User and AgentProfile created in `/shared` and exported for use in frontend and functions
4. Database security rules configured to allow authenticated users to read/write their own user data and agents
5. Index rules defined for efficient queries (e.g., query agents by userId)
6. Sample agent profile data can be written to database and read back successfully via Firebase console or test function

### Story 1.4: Agent Creation Form UI

As a **user**,
I want **a guided form interface to define my AI agent's identity, interests, values, and goals**,
so that **I can easily create a personalized agent that represents me**.

**Acceptance Criteria**:
1. Multi-step wizard UI implemented with steps: (1) Identity (name, bio), (2) Interests (tags/keywords), (3) Values (personality dimensions), (4) Social Goals
2. Each step includes clear labels, placeholder examples, and inline help text explaining what to enter
3. Identity step collects agent name (text input, required, 2-50 characters) and bio (textarea, required, 50-300 characters)
4. Interests step provides tag input interface allowing users to add multiple interests (minimum 3, maximum 10)
5. Values step presents personality dimensions (e.g., sliders or multiple choice) capturing attributes like openness, sociability, professional vs. casual preferences
6. Social Goals step collects text describing what user wants from networking connections (textarea, required, 20-200 characters)
7. Form validation prevents progression to next step until current step's requirements are met
8. "Back" navigation allows users to edit previous steps without losing data
9. Responsive design works on mobile, tablet, and desktop viewports

### Story 1.5: Agent Preview & Confirmation

As a **user**,
I want **to see a preview of my AI agent before finalizing it**,
so that **I can review my inputs and confirm my agent is ready for the simulation**.

**Acceptance Criteria**:
1. After completing all wizard steps, user sees an agent preview screen displaying all entered information in a formatted, readable layout
2. Preview shows agent name prominently as a heading
3. Preview displays bio, interests (as tags/chips), values summary, and social goals in clearly labeled sections
4. Visual representation of agent (avatar or placeholder icon) is displayed
5. "Edit" button allows user to return to wizard to modify any section
6. "Confirm & Create Agent" button is clearly visible and actionable
7. User cannot proceed without explicitly confirming (no auto-submission)

### Story 1.6: Agent Profile Persistence

As a **user**,
I want **my confirmed agent profile to be saved to the database**,
so that **it can participate in the simulation and I can retrieve it later**.

**Acceptance Criteria**:
1. Clicking "Confirm & Create Agent" triggers creation of agent profile document in Firebase Realtime Database at `/agents/{agentId}`
2. Agent document includes all user-entered data plus system fields (agentId generated via push key, userId from auth context, createdAt timestamp, status set to "active")
3. User document at `/users/{uid}` is updated with reference to created agentId
4. Success confirmation message displays to user after successful database write
5. User is redirected to a "Your Agent is Ready" screen showing their agent summary
6. Error handling displays user-friendly message if database write fails, allowing retry
7. Loading state/spinner displays during database write operation

### Story 1.7: Onboarding & Agent Concepts Education

As a **user**,
I want **to understand what AI agents are and how they work before creating mine**,
so that **I can create a meaningful agent and know what to expect from the simulation**.

**Acceptance Criteria**:
1. Welcome screen displayed on first visit (before login) explains the Build-Then-Dine concept in 2-3 sentences
2. Post-login onboarding screen (before agent creation) explains core agent concepts: perception (how agents observe each other), reasoning (how they think about compatibility), action (how they form connections)
3. Visual diagrams or simple animations illustrate the perception-reasoning-action loop
4. Onboarding content emphasizes that users will observe their agents interacting and receive transparent match explanations
5. "Get Started" or "Create My Agent" call-to-action button transitions user to agent creation wizard
6. Onboarding is skippable (but not by default) for users who want to jump directly to creation
7. Content is concise and readable in under 2 minutes

---

## Epic 2: Simulation Engine & Observer Interface

**Epic Goal**: Build the backend simulation engine that orchestrates agent interactions using OpenAI API for reasoning and create a real-time frontend observer interface where users can watch agents interact, think, and form connections. Deliver the core value proposition: observable AI agents discovering compatibility through autonomous social interactions.

### Story 2.1: Simulation Data Model & State Management

As a **developer**,
I want **a database schema for tracking simulation state and agent interactions**,
so that **we can persist interaction logs, manage simulation lifecycle, and enable real-time UI updates**.

**Acceptance Criteria**:
1. Database schema defined with paths for `/simulations/{simulationId}` (simulation metadata and status) and `/interactions/{simulationId}/{interactionId}` (individual agent interaction records)
2. Simulation document includes fields: simulationId, eventId (e.g., "ai-week-oct-2025"), status (pending/running/completed/error), startTime, endTime, participatingAgentIds (array)
3. Interaction document includes fields: interactionId, simulationId, timestamp, agentId (initiator), targetAgentIds (array), perception (what agent observed), reasoning (agent's thoughts), action (what agent did), actionType (approach/engage/group-form/ignore)
4. TypeScript interfaces for Simulation and Interaction created in `/shared`
5. Database security rules allow authenticated users to read simulation and interaction data
6. Cloud function can create a new simulation document and retrieve all agents marked as "active" to populate participatingAgentIds

### Story 2.2: OpenAI API Integration & Agent Reasoning

As a **simulation engine**,
I want **to call OpenAI API to generate agent reasoning based on perception inputs**,
so that **agents can intelligently evaluate compatibility and decide on actions**.

**Acceptance Criteria**:
1. Cloud function module created for OpenAI API integration with configurable model (GPT-4 or GPT-3.5-turbo)
2. Function accepts prompt parameters: agent profile (name, bio, interests, values, goals), perceived agent profiles (array of other agents), current simulation context
3. Prompt engineering creates a structured format instructing the LLM to: (1) perceive and summarize other agents, (2) reason about compatibility based on shared interests/values/goals, (3) decide on action (approach specific agents, form group, or wait)
4. API response parsed to extract perception summary, reasoning text, and action decision
5. Error handling with retry logic (exponential backoff) for API timeouts or rate limits
6. Cost tracking: each API call logs token usage and estimated cost to a monitoring collection
7. Response time for single agent reasoning is under 3 seconds on average
8. Unit tests validate prompt construction and response parsing with mocked OpenAI responses

### Story 2.3: Simulation Loop Execution

As a **simulation engine**,
I want **to execute periodic interaction rounds where each agent perceives, reasons, and acts**,
so that **observable multi-agent social dynamics emerge over time**.

**Acceptance Criteria**:
1. Cloud function `runSimulationRound` implemented as HTTP trigger (callable by admin or scheduled)
2. Function retrieves current simulation document and all participating agent profiles
3. For each agent (in randomized order), function executes: (a) perceive other agents in simulation, (b) call OpenAI API for reasoning, (c) determine action, (d) write interaction log to database
4. Actions are processed sequentially: "approach" actions log intent, "engage" actions create connection records, "group-form" actions create tentative group structures
5. Each interaction round writes structured logs to `/interactions/{simulationId}/{interactionId}` in real-time
6. Simulation status updated after each round (round count incremented, timestamp updated)
7. Function respects configurable parameters: max rounds (e.g., 10), round interval (e.g., 30 seconds), max cost per round
8. Simulation auto-completes after reaching max rounds or manual stop trigger
9. Error in processing one agent doesn't crash entire round; errors logged and simulation continues with remaining agents

### Story 2.4: Real-Time Simulation Observer UI

As a **user**,
I want **to watch my agent and others interacting in real-time during the simulation**,
so that **I can observe how AI agents discover compatibility and form connections**.

**Acceptance Criteria**:
1. Simulation observer screen displays all agents as visual entities (nodes or avatars) in a network graph or grid layout
2. Firebase Realtime Database listener subscribes to `/interactions/{simulationId}` and updates UI automatically when new interactions are written
3. Each new interaction displays in an activity feed showing: agent name, action type, reasoning summary (truncated for readability), and timestamp
4. User can click on any agent node to view its full interaction history in a detail panel
5. Visual indicators show agent "status" (e.g., actively engaging, waiting, grouped)
6. Simulation status banner displays current round number, time elapsed, and overall status (running/completed)
7. UI updates within 1 second of new interaction data being written to database
8. Auto-scroll in activity feed keeps latest interactions visible
9. Responsive layout adapts for mobile (list view) and desktop (graph + feed split view)

### Story 2.5: My Agent Detail View

As a **user**,
I want **to see a focused view of my own agent's interactions and reasoning**,
so that **I can understand what my agent is "thinking" and how it's behaving in the simulation**.

**Acceptance Criteria**:
1. "My Agent" section in simulation observer UI highlights user's agent with distinct visual styling
2. Clicking "My Agent" or user's agent node opens a detail panel or dedicated view
3. Detail view displays agent profile summary (name, interests, values, goals) at the top
4. Chronological list of all interactions initiated by user's agent, showing: timestamp, target agents, perception, reasoning, action taken
5. Each interaction entry is expandable to show full reasoning text (not truncated)
6. Visual indicators show which interactions led to successful connections or group formations
7. User can navigate back to full simulation view while keeping detail panel accessible
8. Detail view updates in real-time as new interactions occur

### Story 2.6: Simulation Status & Controls

As a **user**,
I want **to see the current status of the simulation and know when it's completed**,
so that **I know when to expect match results and can follow simulation progress**.

**Acceptance Criteria**:
1. Simulation status displayed prominently in observer UI with states: "Preparing", "Running - Round X/Y", "Completed", "Error"
2. Progress indicator (progress bar or percentage) shows how far simulation has progressed
3. Estimated time remaining calculated and displayed during active simulation
4. When simulation completes, status banner updates with "Simulation Complete - Generating Matches" message
5. Users receive in-app notification or visual cue when simulation finishes
6. Completed simulation view allows users to continue browsing interaction history
7. Error states display user-friendly messages with option to contact support or refresh

---

## Epic 3: Match Generation & Results Display

**Epic Goal**: Implement the algorithm that analyzes agent interaction logs to form curated dining groups and build the user interface to present match results with transparent reasoning. Deliver the payoff: users see their AI-generated dining groups with clear explanations of why they were matched, creating trust and encouraging attendance.

### Story 3.1: Interaction Analysis & Compatibility Scoring

As a **match generation system**,
I want **to analyze all interaction logs and calculate compatibility scores between agents**,
so that **I can identify which users are most compatible for dining groups**.

**Acceptance Criteria**:
1. Cloud function `analyzeInteractions` retrieves all interaction logs for a completed simulation from `/interactions/{simulationId}`
2. Function builds a compatibility matrix tracking interaction quality between all agent pairs
3. Compatibility scoring algorithm considers: (a) mutual approach actions (both agents expressed interest), (b) shared interests/values mentioned in reasoning, (c) frequency of engagement, (d) positive sentiment in reasoning text
4. Each agent pair receives a compatibility score (0-100) and supporting evidence (array of interaction excerpts)
5. Function identifies clusters of highly compatible agents using graph analysis or clustering algorithm
6. Output is a data structure of candidate groups with compatibility metrics
7. Unit tests validate scoring logic with synthetic interaction data

### Story 3.2: Dining Group Formation Algorithm

As a **match generation system**,
I want **to form balanced dining groups of 4-6 people based on compatibility scores**,
so that **each group has high internal compatibility and users have meaningful dinner conversations**.

**Acceptance Criteria**:
1. Cloud function `formDiningGroups` takes compatibility matrix and agent list as input
2. Algorithm forms groups of 4-6 people optimizing for: (a) high average compatibility within groups, (b) balanced group sizes, (c) ensuring every participant is assigned to exactly one group
3. Constraints enforced: no agent in multiple groups, minimum group size of 4 (unless total participants <4), maximum group size of 6
4. Edge case handling: if total participants is odd or doesn't divide evenly, algorithm creates mixed-size groups while maintaining quality
5. For each formed group, algorithm generates reasoning explaining the match (e.g., "This group shares strong interests in AI research, startup culture, and ethical tech. Key connections: Alice & Bob both passionate about multi-agent systems...")
6. Output is array of group objects with: groupId, memberAgentIds (array), compatibilityScore (average), reasoning (text)
7. Groups written to `/matchResults/{simulationId}/groups/{groupId}` in database

### Story 3.3: Match Generation Execution & Trigger

As an **event organizer**,
I want **to manually trigger match generation after the simulation completes**,
so that **I can review simulation quality and control timing of match reveal**.

**Acceptance Criteria**:
1. Admin dashboard includes "Generate Matches" button visible only when simulation status is "completed"
2. Clicking button calls cloud function `generateMatches` which orchestrates interaction analysis and group formation
3. Function sets match generation status to "in-progress" and displays loading indicator in admin UI
4. Match generation logs progress updates (e.g., "Analyzing interactions... Forming groups... Complete") viewable in admin dashboard
5. Upon completion, match generation status updates to "completed" and timestamp is recorded
6. Error handling: if match generation fails, admin sees error message and can retry
7. Generated match results are immediately visible in admin dashboard for review before revealing to users

### Story 3.4: Match Results Display for Users

As a **user**,
I want **to see my assigned dining group and understand why we were matched**,
so that **I trust the AI recommendation and feel excited to meet my group at the supper club**.

**Acceptance Criteria**:
1. After match generation completes, users see a "Your Match is Ready!" notification or status update in app
2. Match results screen displays user's assigned dining group with section heading "Your Dining Group"
3. Each group member shown with: profile photo (if available), agent name, bio (truncated to 2 sentences), interests tags
4. Match reasoning section displays 2-3 paragraphs explaining why this group was formed, highlighting shared interests, complementary values, and specific interaction excerpts
5. "Why this match?" expandable section shows detailed compatibility breakdown (e.g., "You and Sarah both expressed interest in ethical AI during simulation interactions...")
6. Call-to-action button "Join Your Group at The Brazen Tavern (8:00 PM)" with event details
7. Option to "Learn More About Your Group Members" expands to show full agent profiles
8. Visual design creates excitement and anticipation (celebratory tone, clear hierarchy)

### Story 3.5: Match Results Data Model & Notifications

As a **developer**,
I want **a database schema for storing match results and a notification system to alert users**,
so that **users are promptly informed when their matches are ready**.

**Acceptance Criteria**:
1. Database schema defined with path `/matchResults/{simulationId}/userMatches/{userId}` storing each user's assigned groupId and match details
2. User match document includes: userId, groupId, groupMemberIds (array), reasoning (text), notificationSent (boolean), viewedAt (timestamp or null)
3. Cloud function trigger on `/matchResults/{simulationId}/groups/{groupId}` write automatically creates individual userMatch documents for each group member
4. In-app notification system implemented: when userMatch is created, user sees notification badge or modal on next app visit
5. Email notification (optional, if time permits): send email to users with match summary and event details
6. Database security rules allow users to read only their own match results
7. Admin can view all match results for monitoring purposes

### Story 3.6: Opt-Out & RSVP Handling

As a **user**,
I want **to confirm my attendance at the supper club or politely decline**,
so that **organizers know final headcount and I'm not obligated to attend if I can't make it**.

**Acceptance Criteria**:
1. Match results screen includes two buttons: "I'll Be There!" and "Can't Make It This Time"
2. Clicking "I'll Be There!" updates user match document with rsvp: "attending" and displays confirmation message
3. Clicking "Can't Make It This Time" updates user match document with rsvp: "declined" and displays understanding message (no judgment, thanks for participating)
4. RSVP status stored in database at `/matchResults/{simulationId}/userMatches/{userId}/rsvp`
5. Admin dashboard displays RSVP counts per group and overall attendance rate
6. Users can change their RSVP up until event start time (button states update accordingly)
7. If user declines, their group members are notified of group size change (optional enhancement)

---

## Epic 4: Admin Tools & Event Operations

**Epic Goal**: Provide event organizers with administrative controls to monitor agent creation progress, manage simulation execution, view match results, and handle edge cases during the live October 8 event. Ensure operational readiness with monitoring, manual overrides, and troubleshooting capabilities.

### Story 4.1: Admin Dashboard Foundation

As an **event organizer**,
I want **a protected admin dashboard to monitor system status and control event operations**,
so that **I can ensure the event runs smoothly and intervene if issues arise**.

**Acceptance Criteria**:
1. Admin dashboard route created (e.g., `/admin`) protected by Firebase Auth custom claims or email whitelist
2. Only authorized admin users (configured in Firebase) can access dashboard; unauthorized users redirected with error message
3. Dashboard displays overview cards showing: total agents created, active users, current simulation status, match generation status
4. Real-time data: dashboard subscribes to Firebase Realtime Database and updates automatically
5. Navigation menu provides access to: Agent Management, Simulation Controls, Match Results, Cost Monitoring
6. Responsive layout works on desktop and tablet (mobile support optional for admin tools)
7. Logout button for admin users

### Story 4.2: Agent Creation Monitoring

As an **event organizer**,
I want **to see real-time progress of agent creation during the event**,
so that **I know how many participants have completed onboarding and can prompt stragglers**.

**Acceptance Criteria**:
1. Admin dashboard "Agent Management" section displays list of all created agents with: agent name, creator name (user's display name), creation timestamp, status
2. Summary statistics shown: total agents created, agents created in last 5 minutes, agents by status (draft/active)
3. Timeline chart or progress bar shows agent creation rate over time during event window
4. Ability to search/filter agents by name or creator
5. "Refresh" button to manually update data (in addition to auto-refresh every 10 seconds)
6. Export agent list as CSV for post-event analysis
7. Visual alert if agent creation rate drops significantly (indicates potential issue)

### Story 4.3: Simulation Execution Controls

As an **event organizer**,
I want **to manually start, monitor, and stop the simulation**,
so that **I can control timing based on event schedule and intervene if problems occur**.

**Acceptance Criteria**:
1. Admin dashboard "Simulation Controls" section displays current simulation status and controls
2. "Start Simulation" button initiates new simulation, creating simulation document and triggering first round
3. Simulation parameters configurable before start: max rounds, round interval (seconds), participating agents filter (all active or selected subset)
4. While simulation is running, dashboard displays: current round, time elapsed, rounds remaining, recent interaction count
5. "Pause Simulation" button stops execution temporarily (can be resumed)
6. "Stop Simulation" button ends simulation immediately and sets status to "completed"
7. Real-time activity log shows recent interactions (last 20) with timestamps
8. Error alerts prominently displayed if simulation encounters issues (OpenAI API failures, database errors)
9. "View Full Simulation" link opens observer UI in new tab

### Story 4.4: Match Results Review & Management

As an **event organizer**,
I want **to review generated dining groups before revealing them to users**,
so that **I can verify match quality and manually adjust if necessary**.

**Acceptance Criteria**:
1. Admin dashboard "Match Results" section displays all generated dining groups after match generation completes
2. Each group shown as a card with: group number, member count, member names, compatibility score, reasoning summary
3. Expandable view shows full match reasoning and individual member profiles
4. RSVP status for each group displayed: "X of Y attending"
5. Manual editing capability: admin can reassign users between groups if needed (with confirmation prompt)
6. "Publish Results to Users" button makes matches visible in user-facing app (toggle visibility control)
7. Export match results as CSV or PDF for printing/sharing with venue

### Story 4.5: Cost Monitoring & Budget Alerts

As an **event organizer**,
I want **to track OpenAI API costs in real-time and receive alerts if approaching budget limits**,
so that **we don't exceed the allocated $15K budget due to unexpected usage**.

**Acceptance Criteria**:
1. Cloud function logs every OpenAI API call with: timestamp, model used, prompt tokens, completion tokens, estimated cost
2. Cost tracking aggregated in real-time to `/monitoring/costs` database path with running totals
3. Admin dashboard "Cost Monitoring" section displays: total API spend, cost per agent interaction, cost per match generated, projected total cost
4. Visual cost breakdown: chart showing costs over time, by operation type (simulation vs. match generation)
5. Budget threshold alerts configured (e.g., warn at 80%, critical at 95%)
6. Alert notification shown in admin dashboard and optionally sent via email when thresholds exceeded
7. "Pause All AI Operations" emergency button to halt OpenAI API calls if costs spike unexpectedly

### Story 4.6: Error Handling & Incident Response

As an **event organizer**,
I want **clear visibility into system errors and tools to recover from failures**,
so that **I can quickly resolve issues during the live event without technical expertise**.

**Acceptance Criteria**:
1. Admin dashboard "System Health" section displays: Firebase connection status, OpenAI API status, recent error count
2. Error log table shows recent errors (last 50) with: timestamp, error type, affected component, error message
3. Common error scenarios documented with recovery instructions (e.g., "OpenAI API timeout: Wait 60 seconds and retry simulation round")
4. Manual retry buttons for failed operations: "Retry Last Simulation Round", "Retry Match Generation"
5. "Emergency Contact" panel displays technical support contact info and escalation procedure
6. Database backup trigger: admin can create snapshot of current data state for recovery
7. "Safe Mode" toggle that disables costly operations (OpenAI calls) and runs simulation with mock data for testing

### Story 4.7: Post-Event Analytics & Reporting

As an **event organizer**,
I want **to generate a post-event report with key metrics and insights**,
so that **we can evaluate success against goals and learn for future events**.

**Acceptance Criteria**:
1. Admin dashboard "Post-Event Report" section available after event concludes
2. Report displays KPIs from Project Brief: agent creation success rate (%), simulation participation (%), match acceptance (%), conversion to dining (%), match quality score (average rating)
3. User feedback integration: link to post-event survey and display results if available
4. Interaction analytics: total interactions, average interactions per agent, most active agents
5. Cost summary: total OpenAI spend, cost per user, comparison to budget
6. Timing metrics: agent creation duration (average), simulation duration, match generation time
7. "Export Report" button generates PDF or CSV summary for stakeholders
8. Recommendations section: automated insights based on metrics (e.g., "Agent creation took 25 min average, consider reducing form complexity")

---

## Checklist Results Report

_[Placeholder: This section will be populated after running the pm-checklist to validate PRD completeness and quality. The checklist will verify: (1) all functional/non-functional requirements are testable, (2) epic sequencing is logical, (3) stories are properly sized for AI agent execution, (4) acceptance criteria are unambiguous, (5) technical assumptions align with architectural capabilities.]_

**Checklist execution pending user confirmation to proceed.**

---

## Next Steps

### UX Expert Prompt

You are now entering **UX/UI Design Mode** for the Agentic NYC: Build-Then-Dine platform. Review the complete PRD document above, focusing on the User Interface Design Goals section and all user-facing stories across the four epics.

Your task is to create a comprehensive UX architecture document that includes:
1. User journey maps for all core flows (onboarding, agent creation, simulation observation, match results)
2. Information architecture and navigation structure
3. Wireframes or detailed screen descriptions for the 8 core screens identified in UI Design Goals
4. Component hierarchy and design system recommendations
5. Interaction patterns and micro-interactions that support the "playful yet insightful" UX vision
6. Accessibility implementation guidance for WCAG AA compliance
7. Responsive design breakpoints and mobile-specific considerations

Begin by acknowledging this prompt and presenting your approach to creating the UX architecture.

### Architect Prompt

You are now entering **Technical Architecture Mode** for the Agentic NYC: Build-Then-Dine platform. Review the complete PRD document above, focusing on the Technical Assumptions section and all functional/non-functional requirements.

Your task is to create a comprehensive technical architecture document that includes:
1. System architecture diagram showing all components (frontend, Firebase services, OpenAI API, external integrations)
2. Detailed database schema with all collections/paths, fields, types, and security rules
3. Cloud function specifications with input/output contracts for simulation engine, match generation, and admin operations
4. API integration patterns for OpenAI with prompt templates, error handling, and cost optimization strategies
5. Real-time data flow architecture using Firebase Realtime Database listeners
6. Deployment architecture with CI/CD pipeline, environment management, and rollback procedures
7. Scalability and performance optimization plan to meet NFRs (100+ concurrent users, <3s response times)
8. Security and privacy implementation: authentication, authorization, data protection, content moderation
9. Monitoring and observability strategy: logging, error tracking, cost monitoring, alerting

Begin by acknowledging this prompt and presenting your approach to creating the technical architecture.
