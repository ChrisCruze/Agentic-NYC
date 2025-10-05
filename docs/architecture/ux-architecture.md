# UX/UI Architecture Document
## Agentic NYC: Build-Then-Dine

**Version**: 1.0
**Date**: October 5, 2025
**Author**: UX Expert (based on PRD v1.0)

---

## Table of Contents

1. [Design Philosophy](#design-philosophy)
2. [User Journey Maps](#user-journey-maps)
3. [Information Architecture](#information-architecture)
4. [Screen Specifications](#screen-specifications)
5. [Component Design System](#component-design-system)
6. [Interaction Patterns](#interaction-patterns)
7. [Accessibility Implementation](#accessibility-implementation)
8. [Responsive Design Strategy](#responsive-design-strategy)

---

## Design Philosophy

### Core Principles

**1. Playful Yet Insightful**
- Use visual metaphors that make abstract AI concepts tangible (agents as glowing nodes, interactions as connections)
- Celebrate moments of discovery (agent creation, simulation watching, match reveals) with subtle animations
- Balance entertainment value with educational depth

**2. Transparency Over Mystery**
- Always show *why* the system makes decisions (match reasoning, agent thinking)
- Make the simulation observable, not a black box
- Use progressive disclosure to avoid overwhelming users while keeping details accessible

**3. Time-Conscious Design**
- Users have 20 minutes for agent creation during live event
- Every screen optimized for quick comprehension and completion
- Clear progress indicators reduce anxiety about time investment

**4. Human-First Language**
- AI is the enabler, human connection is the goal
- Copy emphasizes "your agent" (ownership) not "the system's algorithm" (detachment)
- Warm, conversational tone without being overly casual

**5. Educational Through Experience**
- Teach agentic concepts (perception, reasoning, action) through doing, not reading
- Visual feedback loops reinforce learning (see your agent act on its reasoning)
- Context-sensitive help appears when needed, not as blockers

---

## User Journey Maps

### Journey 1: First-Time User → Agent Creation

**User Goal**: Create a personalized AI agent that represents me

| Stage | User Actions | Thoughts/Feelings | Touchpoints | Success Criteria |
|-------|--------------|-------------------|-------------|------------------|
| **Arrival** | Opens app URL from event invite | "What is this about?" (Curious, slightly uncertain) | Welcome screen | Immediately understands the concept |
| **Discovery** | Reads welcome message, sees "Learn More" | "Interesting! How does this work?" (Intrigued) | Onboarding screens | Grasps perception-reasoning-action loop |
| **Authentication** | Clicks "Sign in with Google" | "Easy enough" (Confident) | Login screen | Signs in within 10 seconds |
| **Creation** | Steps through agent wizard (identity → interests → values → goals) | "This is actually fun!" (Engaged, creative) | Agent creation form | Completes form in 15-20 minutes |
| **Preview** | Reviews agent summary | "Does this really represent me?" (Reflective, curious) | Agent preview screen | Feels satisfied with agent representation |
| **Confirmation** | Clicks "Create My Agent" | "Excited to see what happens!" (Anticipation) | Confirmation screen | Agent successfully saved |

**Pain Points to Address**:
- Risk: Users bounce if welcome screen is too text-heavy → Solution: Use video or interactive animation
- Risk: Wizard feels like homework → Solution: Show examples, use playful copy, add progress bar
- Risk: Users uncertain if agent is "right" → Solution: Emphasize editability, show "no wrong answers" messaging

---

### Journey 2: Engaged User → Simulation Observation

**User Goal**: Watch my agent interact and understand what it's doing

| Stage | User Actions | Thoughts/Feelings | Touchpoints | Success Criteria |
|-------|--------------|-------------------|-------------|------------------|
| **Transition** | Sees "Simulation Starting Soon" notification | "When does this happen?" (Anticipation) | Dashboard/notification | Understands timing |
| **Entry** | Opens simulation observer view | "Whoa, what am I looking at?" (Overwhelmed → Curious) | Simulation dashboard | Quickly orients to visual layout |
| **Observation** | Watches agents move/interact, reads activity feed | "Is that my agent? What's it doing?" (Engaged) | Network graph + activity feed | Can identify own agent easily |
| **Deep Dive** | Clicks on own agent to see detail view | "Interesting reasoning!" (Proud, amused) | My Agent detail panel | Understands agent's behavior |
| **Exploration** | Browses other agents' interactions | "I wonder who I'll match with..." (Speculation) | Interaction logs | Discovers patterns and potential matches |
| **Completion** | Sees "Simulation Complete" status | "What's next?" (Anticipation) | Status banner | Knows to wait for match results |

**Pain Points to Address**:
- Risk: Graph too complex, users get lost → Solution: Start with simplified view, progressive zoom
- Risk: Interaction logs scroll too fast → Solution: Pause/play controls, filters
- Risk: Users don't know what they're looking for → Solution: Guided tour overlay on first visit

---

### Journey 3: Matched User → Dining Group Acceptance

**User Goal**: See my match and decide whether to attend the supper club

| Stage | User Actions | Thoughts/Feelings | Touchpoints | Success Criteria |
|-------|--------------|-------------------|-------------|------------------|
| **Alert** | Receives "Your Match is Ready!" notification | "Finally! Let's see..." (Excitement) | In-app notification | Immediately navigates to results |
| **Discovery** | Sees dining group members | "Do we actually have things in common?" (Skeptical curiosity) | Match results screen | Quickly scans profiles |
| **Validation** | Reads match reasoning | "OK, this actually makes sense!" (Trust building) | Match reasoning section | Believes in the quality of match |
| **Exploration** | Expands "Why this match?" details | "Wow, we did interact about that..." (Validation) | Interaction evidence | Connects simulation to outcome |
| **Decision** | Clicks "I'll Be There!" | "Looking forward to this!" (Commitment, excitement) | RSVP button | Confirms attendance |
| **Anticipation** | Notes event details | "See you at 8 PM!" (Planning) | Event details panel | Has all info needed to attend |

**Pain Points to Address**:
- Risk: Users don't trust AI-generated matches → Solution: Show detailed evidence from simulation
- Risk: Match reasoning feels generic → Solution: Use specific interaction excerpts, personalize language
- Risk: Users forget event details → Solution: Calendar export, reminder emails

---

## Information Architecture

### Site Map

```
/ (Root)
├── /welcome (unauthenticated)
│   ├── Welcome message
│   └── Sign In CTA
│
├── /onboarding (authenticated, first-time users)
│   ├── Agent concepts education
│   └── Get Started CTA
│
├── /create-agent (agent creation flow)
│   ├── Step 1: Identity
│   ├── Step 2: Interests
│   ├── Step 3: Values
│   ├── Step 4: Social Goals
│   └── Step 5: Preview & Confirm
│
├── /dashboard (main user view)
│   ├── Agent status card
│   ├── Simulation status card
│   ├── Navigation to observer/results
│   └── Header (profile, logout)
│
├── /simulation (observer interface)
│   ├── Network graph view
│   ├── Activity feed
│   ├── My Agent detail panel (drawer)
│   └── Simulation status banner
│
├── /matches (match results)
│   ├── Match reveal
│   ├── Group member profiles
│   ├── Match reasoning
│   └── RSVP actions
│
└── /admin (organizer tools)
    ├── Dashboard overview
    ├── Agent management
    ├── Simulation controls
    ├── Match results review
    └── Cost monitoring
```

### Navigation Patterns

**Primary Navigation (User)**:
- **Persistent Header**: Logo, User profile (dropdown: My Agent, Settings, Logout)
- **Contextual Navigation**: Bottom nav on mobile (Dashboard, Simulation, Matches)
- **Progressive Disclosure**: Wizard steps shown only in creation flow

**Admin Navigation**:
- **Sidebar**: Sticky navigation with Dashboard, Agents, Simulation, Matches, Costs
- **Top Bar**: Event name, current time, system health indicator

---

## Screen Specifications

### Screen 1: Welcome Screen

**Purpose**: First impression, explain concept, drive sign-in

**Layout**:
```
┌────────────────────────────────────────────┐
│  [Logo: Agentic NYC]    [AI Week NYC 2025] │
├────────────────────────────────────────────┤
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │   [Hero Animation/Video]              │ │
│  │   Agents connecting in network        │ │
│  └──────────────────────────────────────┘ │
│                                            │
│    Build Your AI Agent.                   │
│    Watch It Network.                      │
│    Meet Your Match.                       │
│                                            │
│  AI-Powered Networking & Dining:          │
│  Your New Way to Connect                  │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │    [Sign in with Google] →            │ │
│  └──────────────────────────────────────┘ │
│                                            │
│         [Learn More] (optional)           │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Hero Visual**: Animated network of glowing nodes connecting (agents finding each other)
- **Value Proposition**: Three-part tagline (Build → Watch → Meet) maps to user journey
- **Single CTA**: "Sign in with Google" button, prominent and action-oriented
- **Event Branding**: AI Week NYC logo in top-right, subtle but present

**Accessibility**:
- Hero animation has reduced motion alternative
- High contrast button (4.5:1 minimum)
- Keyboard tab order: Learn More → Sign In button

---

### Screen 2: Onboarding Screen

**Purpose**: Teach agent concepts before creation

**Layout**:
```
┌────────────────────────────────────────────┐
│  [Progress: 1 of 3]          [Skip] (link) │
├────────────────────────────────────────────┤
│                                            │
│  Understanding AI Agents                   │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │  [Visual: Agent with three loops]     │ │
│  │                                       │ │
│  │     👁️ PERCEIVE                        │ │
│  │     Agents observe each other         │ │
│  │            ↓                          │ │
│  │     🧠 REASON                          │ │
│  │     Agents think about compatibility  │ │
│  │            ↓                          │ │
│  │     ⚡ ACT                             │ │
│  │     Agents form connections           │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  Your agent will represent you in a       │
│  simulated social environment, finding    │
│  compatible connections that become       │
│  real dinner groups.                      │
│                                            │
│              [Next] →                      │
│                                            │
└────────────────────────────────────────────┘
```

**Screens in Sequence**:
1. **Agent Concepts** (perception-reasoning-action)
2. **Simulation Preview** (what you'll see)
3. **Outcome** (match results → dining)

**Key Elements**:
- **Visual Diagrams**: Simple icons + arrows show loops
- **Concise Copy**: Max 2 sentences explanation per screen
- **Progress Indicator**: Dots or numbers (1 of 3)
- **Skip Option**: For returning users or impatient new users

---

### Screen 3: Agent Creation Wizard (Step 1: Identity)

**Purpose**: Collect agent name and bio

**Layout**:
```
┌────────────────────────────────────────────┐
│  Creating Your Agent         [Save & Exit] │
│  ●━━━○━━━○━━━○  Step 1 of 4: Identity      │
├────────────────────────────────────────────┤
│                                            │
│  Give Your Agent a Name                    │
│  ┌──────────────────────────────────────┐ │
│  │ Alex (example)                   [?]  │ │
│  └──────────────────────────────────────┘ │
│  This can be your name or a creative      │
│  identity for your digital representative.│
│                                            │
│  Write a Short Bio                         │
│  ┌──────────────────────────────────────┐ │
│  │ I'm a product designer passionate     │ │
│  │ about ethical AI and human-centered   │ │
│  │ tech. I love exploring new ideas...   │ │
│  │                                       │ │
│  │                    [See Example] (→)  │ │
│  └──────────────────────────────────────┘ │
│  50-300 characters. Be yourself!          │
│  [145 characters]                         │
│                                            │
│                        [Continue] →        │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Progress Bar**: Visual indicator (filled circles + line) shows step 1 of 4
- **Inline Help**: [?] icons trigger contextual tooltips
- **Examples**: "See Example" shows sample bio in modal
- **Character Counter**: Real-time validation feedback
- **Save & Exit**: Users can pause and return later

**Validation**:
- Name: 2-50 characters, required
- Bio: 50-300 characters, required
- "Continue" button disabled until valid

---

### Screen 4: Agent Creation Wizard (Step 2: Interests)

**Purpose**: Collect interest tags

**Layout**:
```
┌────────────────────────────────────────────┐
│  Creating Your Agent         [Save & Exit] │
│  ○━━━●━━━○━━━○  Step 2 of 4: Interests     │
├────────────────────────────────────────────┤
│                                            │
│  What Are You Interested In?               │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │ Add interests... (start typing)  [+] │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  Your Interests:                           │
│  [AI Research ×] [Startup Culture ×]       │
│  [Ethical Tech ×] [Design Thinking ×]      │
│  [Community Building ×]                    │
│                                            │
│  Add 3-10 interests. These help your      │
│  agent find compatible connections.       │
│  (5 of 3-10 added) ✓                      │
│                                            │
│  Popular suggestions:                      │
│  [+ Machine Learning] [+ Web3]             │
│  [+ Social Impact] [+ Creative Tech]       │
│                                            │
│         [← Back]        [Continue] →       │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Tag Input**: Autocomplete suggestions, free text entry
- **Tag Display**: Pills/chips with × delete, color-coded
- **Validation Feedback**: Counter shows progress (5 of 3-10)
- **Suggestions**: Popular tags from other users (dynamic)
- **Back Button**: Return to previous step without losing data

---

### Screen 5: Agent Creation Wizard (Step 3: Values)

**Purpose**: Capture personality dimensions

**Layout**:
```
┌────────────────────────────────────────────┐
│  Creating Your Agent         [Save & Exit] │
│  ○━━━○━━━●━━━○  Step 3 of 4: Values        │
├────────────────────────────────────────────┤
│                                            │
│  Define Your Agent's Personality           │
│                                            │
│  How does your agent approach networking?  │
│                                            │
│  Introverted ━━━●━━━━ Extroverted          │
│           (Balanced, slightly outgoing)    │
│                                            │
│  Professional ━━━━━━━● Casual              │
│              (Very casual and friendly)    │
│                                            │
│  Listener ━━━━●━━━ Sharer                  │
│         (Balanced, enjoys both)            │
│                                            │
│  Depth ━━━━━●━━ Breadth                    │
│       (Prefers deep dives into topics)     │
│                                            │
│  Collaborative ━━━━━━●━ Independent        │
│                  (Enjoys collaboration)    │
│                                            │
│         [← Back]        [Continue] →       │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Sliders**: 5 personality dimensions, labeled extremes
- **Real-Time Interpretation**: Text below each slider describes current position
- **Default Position**: Center (neutral) to avoid bias
- **Accessible Alternative**: Keyboard arrow keys move sliders

**Dimensions Explained**:
1. Introvert/Extrovert: Energy source for networking
2. Professional/Casual: Communication style preference
3. Listener/Sharer: Conversation role preference
4. Depth/Breadth: Topic exploration style
5. Collaborative/Independent: Work style preference

---

### Screen 6: Agent Creation Wizard (Step 4: Social Goals)

**Purpose**: Understand user's networking objectives

**Layout**:
```
┌────────────────────────────────────────────┐
│  Creating Your Agent         [Save & Exit] │
│  ○━━━○━━━○━━━●  Step 4 of 4: Social Goals  │
├────────────────────────────────────────────┤
│                                            │
│  What Do You Hope to Gain?                 │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │ I'm looking to meet other founders    │ │
│  │ and designers who care about ethical  │ │
│  │ AI. Hoping to find collaborators or   │ │
│  │ just interesting people to grab       │ │
│  │ coffee with.                          │ │
│  │                    [See Example] (→)  │ │
│  └──────────────────────────────────────┘ │
│  20-200 characters. Be specific!          │
│  [87 characters]                          │
│                                            │
│  Examples of good goals:                   │
│  • Find potential co-founders for AI      │
│    startup ideas                          │
│  • Connect with others exploring ethical  │
│    implications of AI                     │
│  • Meet creative technologists for        │
│    weekend project collaborations         │
│                                            │
│         [← Back]        [Preview] →        │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Textarea**: Larger input for longer response
- **Examples**: Concrete examples help users be specific
- **Character Counter**: 20-200 range, visible validation
- **"Preview" Button**: Final step leads to preview, not "Continue"

---

### Screen 7: Agent Preview Screen

**Purpose**: Review and confirm agent before creation

**Layout**:
```
┌────────────────────────────────────────────┐
│  Your Agent is Ready                  [×]  │
├────────────────────────────────────────────┤
│                                            │
│       ┌─────────────────┐                 │
│       │   [Agent Avatar] │                 │
│       │      (icon)      │                 │
│       └─────────────────┘                 │
│              Alex                          │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │ BIO                                   │ │
│  │ I'm a product designer passionate     │ │
│  │ about ethical AI and human-centered   │ │
│  │ tech. I love exploring new ideas...   │ │
│  │                                       │ │
│  │ INTERESTS                             │ │
│  │ [AI Research] [Startup Culture]       │ │
│  │ [Ethical Tech] [Design Thinking]      │ │
│  │ [Community Building]                  │ │
│  │                                       │ │
│  │ PERSONALITY                           │ │
│  │ • Balanced, slightly outgoing         │ │
│  │ • Very casual and friendly            │ │
│  │ • Enjoys both listening and sharing   │ │
│  │ • Prefers deep dives into topics      │ │
│  │ • Enjoys collaboration                │ │
│  │                                       │ │
│  │ GOALS                                 │ │
│  │ I'm looking to meet other founders... │ │
│  └──────────────────────────────────────┘ │
│                                            │
│      [Edit]  [Confirm & Create Agent] →   │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Visual Summary**: Agent avatar (generated or placeholder)
- **Organized Sections**: Bio, Interests, Personality, Goals clearly labeled
- **Edit Button**: Returns to wizard at any step
- **Primary CTA**: "Confirm & Create Agent" large, prominent
- **Celebration Ready**: After confirmation, shows success animation

---

### Screen 8: Simulation Observer Dashboard

**Purpose**: Watch agents interact in real-time

**Layout (Desktop)**:
```
┌──────────────────────────────────────────────────────────────┐
│  [Logo]  Simulation         [Status: Running - Round 5/10]   │
├──────────────────────────────────────────────────────────────┤
│                            │                                  │
│                            │  ACTIVITY FEED                   │
│    [NETWORK GRAPH]         │  ─────────────────               │
│                            │                                  │
│       ●─────●              │  Just now                        │
│       │  ╲  │              │  ● Sarah → Alex, Maya            │
│       ●   ●─●              │  "Interesting! Both exploring    │
│      YOU  │ │              │   ethical AI applications..."    │
│       │   ● ●              │   [Approached]                   │
│       ●─────●              │                                  │
│                            │  2 min ago                       │
│  [Zoom Controls]           │  ● Your Agent → Sarah            │
│  [Filter Agents]           │  "Shared interest in design      │
│                            │   thinking detected..."          │
│                            │   [Engaged]                      │
│                            │                                  │
│                            │  [Load More...]                  │
│                            │                                  │
│                            │  [Pause] [Filter ▼] [Search]    │
└──────────────────────────────────────────────────────────────┘
│  [My Agent Details] (drawer - slides up/in when clicked)      │
└──────────────────────────────────────────────────────────────┘
```

**Mobile Layout**:
```
┌────────────────────────────────┐
│  Simulation  [Status: Running] │
├────────────────────────────────┤
│  [Tabs: Graph | Feed | My Agent]
│                                │
│  [Currently showing: Feed]     │
│                                │
│  Just now                      │
│  ● Sarah → Alex, Maya          │
│  "Interesting! Both exploring  │
│   ethical AI applications..."  │
│   [Approached]                 │
│                                │
│  2 min ago                     │
│  ● Your Agent → Sarah          │
│  [...]                         │
│                                │
│  [Auto-scroll: ON/OFF]         │
│                                │
└────────────────────────────────┘
```

**Key Elements**:
- **Network Graph**: Force-directed graph, agents as nodes, connections as edges
  - User's agent highlighted (different color, pulsing)
  - Edges show connection strength (thickness)
  - Nodes clickable for details
- **Activity Feed**: Real-time scrolling list
  - Timestamp, agent names, action type
  - Truncated reasoning (expand for full text)
  - Icons for action types (👁️ perceive, 💬 engage, 🤝 group)
- **Status Banner**: Round counter, progress bar, estimated time remaining
- **Controls**: Pause/play, filter by action type, search agents by name

**Real-Time Updates**:
- Firebase listener on `/interactions/{simulationId}`
- New interactions appear at top of feed with subtle slide-in animation
- Graph updates with new connections (animated edge draw)
- Max 1 second latency (NFR3)

---

### Screen 9: My Agent Detail View (Drawer/Panel)

**Purpose**: Deep dive into user's own agent's behavior

**Layout**:
```
┌────────────────────────────────────────────┐
│  My Agent: Alex                       [×]  │
├────────────────────────────────────────────┤
│  ┌──────────────────────────────────────┐ │
│  │ [Agent Avatar]                        │ │
│  │                                       │ │
│  │ Status: Actively Networking           │ │
│  │ Interactions: 12                      │ │
│  │ Connections Formed: 3                 │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  INTERACTION HISTORY                       │
│  ────────────────────────                  │
│                                            │
│  ▼ 2:35 PM - Approached Sarah, Maya       │
│    Perception: "Both profiles mention     │
│    ethical AI and design. Sarah's bio     │
│    mentions human-centered tech."         │
│                                            │
│    Reasoning: "Strong alignment on values │
│    (ethics, human-first). Sarah's focus   │
│    on UX complements my PM background.    │
│    Maya's startup experience relevant to  │
│    my goals. High compatibility."         │
│                                            │
│    Action: Approached both for group      │
│    formation consideration.               │
│    Result: ✓ Both engaged back            │
│                                            │
│  ▼ 2:33 PM - Observed David               │
│    [Collapsed - click to expand]          │
│                                            │
│  [Scroll for more...]                     │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Summary Stats**: Quick overview at top
- **Expandable Interactions**: Each interaction shows full P-R-A loop
- **Color Coding**: Successful connections highlighted in green
- **Chronological Order**: Most recent first
- **Export Option**: Download my agent's full history (optional)

---

### Screen 10: Match Results Screen

**Purpose**: Reveal dining group and build excitement

**Layout**:
```
┌────────────────────────────────────────────┐
│  Your Match is Ready! 🎉              [×]  │
├────────────────────────────────────────────┤
│                                            │
│  Your Dining Group                         │
│  ────────────────────────                  │
│                                            │
│  ┌───┬───┬───┬───┐                        │
│  │[P]│[P]│[P]│[P]│  [P] = Profile photos  │
│  └───┴───┴───┴───┘                        │
│                                            │
│  • Alex (You)  • Sarah  • Maya  • David   │
│                                            │
│  WHY THIS MATCH?                           │
│  ────────────────────────                  │
│  This group shares strong interests in AI  │
│  research, ethical tech, and startup       │
│  culture. During the simulation, your      │
│  agents had meaningful interactions about  │
│  human-centered design and responsible AI  │
│  development.                              │
│                                            │
│  Key Connections:                          │
│  • You & Sarah: Both passionate about      │
│    ethical AI and design thinking          │
│  • You & Maya: Shared interest in startup  │
│    culture and community building          │
│  • Sarah & David: Complementary skills in  │
│    UX research and engineering             │
│                                            │
│  ▼ See Detailed Reasoning                 │
│    [Expandable section with interaction    │
│     excerpts and compatibility scores]     │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │        [I'll Be There! 🎉] →          │ │
│  │        (Can't Make It This Time)      │ │
│  └──────────────────────────────────────┘ │
│                                            │
│  📍 The Brazen Tavern, 356 W 44th St      │
│  🕗 Wednesday, October 8, 8:00 PM         │
│                                            │
│  [Learn More About Your Group] ↓          │
│                                            │
└────────────────────────────────────────────┘
```

**Key Elements**:
- **Visual Group Display**: Profile photos in row, names listed
- **Match Reasoning**: 2-3 paragraphs, specific to this group
- **Evidence**: Expandable "Detailed Reasoning" with simulation excerpts
- **Primary CTA**: "I'll Be There!" prominent, exciting
- **Secondary CTA**: "Can't Make It" visible but de-emphasized
- **Event Details**: Location, date, time clearly displayed
- **Group Exploration**: Link to see full member profiles

**Expandable "Learn More About Your Group"**:
```
┌────────────────────────────────────────────┐
│  Meet Your Group Members                   │
│  ────────────────────────                  │
│                                            │
│  [Profile Photo] Sarah Chen                │
│  Interests: [Ethical AI] [UX Research]     │
│  Goals: "Looking to connect with founders  │
│  building socially responsible tech..."    │
│                                            │
│  Your Connection:                          │
│  During simulation, Sarah's agent said:    │
│  "Alex's focus on human-centered design    │
│  aligns perfectly with my UX background."  │
│                                            │
│  [Similar cards for Maya and David]        │
│                                            │
└────────────────────────────────────────────┘
```

---

### Screen 11: Admin Dashboard

**Purpose**: Event organizer control center

**Layout**:
```
┌──────────────────────────────────────────────────────────────┐
│  Agentic NYC Admin        System Health: ✓     [Logout]      │
├──────┬───────────────────────────────────────────────────────┤
│      │  DASHBOARD                                            │
│ Dash │  ──────────────────────────────────────               │
│ Agnt │                                                        │
│ Simu │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │
│ Mtch │  │ Agents  │ │ Active  │ │ Simul.  │ │ Matches │    │
│ Cost │  │   87    │ │ Users   │ │ Running │ │ Ready   │    │
│      │  │ created │ │   45    │ │ Rd 5/10 │ │   19    │    │
│      │  └─────────┘ └─────────┘ └─────────┘ └─────────┘    │
│      │                                                        │
│      │  AGENT CREATION OVER TIME                             │
│      │  ┌────────────────────────────────────────────────┐  │
│      │  │     /|                                         │  │
│      │  │    / |                                         │  │
│      │  │   /  |___                                      │  │
│      │  │  /       \___                                  │  │
│      │  │ /            \_                                │  │
│      │  │──────────────────────────────────────────────  │  │
│      │  │ 6:00  6:20  6:40  7:00  7:20  7:40            │  │
│      │  └────────────────────────────────────────────────┘  │
│      │                                                        │
│      │  RECENT ACTIVITY                                      │
│      │  • Alex created agent (2 min ago)                     │
│      │  • Simulation round 5 completed (3 min ago)           │
│      │  • Sarah confirmed attendance (5 min ago)             │
│      │                                                        │
└──────┴───────────────────────────────────────────────────────┘
```

**Sidebar Navigation**:
- Dashboard (overview)
- Agents (list, search, details)
- Simulation (controls, status, logs)
- Matches (review, publish, RSVPs)
- Costs (spending, alerts)

**Key Admin Features**:
- Real-time metrics cards (auto-update every 5 seconds)
- Timeline chart shows agent creation spikes
- Quick actions: "Start Simulation", "Generate Matches", "Publish Results"
- System health indicator (green/yellow/red)

---

## Component Design System

### Visual Design Tokens

**Color Palette**:
```
Primary Colors:
- Primary Blue: #3B82F6 (buttons, links, active states)
- Primary Purple: #8B5CF6 (accents, highlights)
- Success Green: #10B981 (confirmations, positive states)
- Warning Amber: #F59E0B (alerts, caution states)
- Error Red: #EF4444 (errors, critical alerts)

Neutral Colors:
- Gray 50: #F9FAFB (backgrounds)
- Gray 100: #F3F4F6 (secondary backgrounds)
- Gray 300: #D1D5DB (borders)
- Gray 500: #6B7280 (secondary text)
- Gray 900: #111827 (primary text)

Agent/Network Colors:
- User Agent: #F59E0B (amber - stands out)
- Other Agents: #8B5CF6, #EC4899, #10B981 (variety)
- Connections: #3B82F6 (blue edges)
```

**Typography**:
```
Font Families:
- Headings: Inter, -apple-system, sans-serif
- Body: Inter, -apple-system, sans-serif
- Code/Data: 'JetBrains Mono', monospace

Sizes:
- Display: 48px / 3rem (hero headings)
- H1: 36px / 2.25rem
- H2: 30px / 1.875rem
- H3: 24px / 1.5rem
- Body: 16px / 1rem
- Small: 14px / 0.875rem
- Tiny: 12px / 0.75rem

Weights:
- Bold: 700 (headings, emphasis)
- Semibold: 600 (subheadings, buttons)
- Regular: 400 (body text)
```

**Spacing Scale** (Tailwind-style):
```
0: 0px
1: 4px
2: 8px
3: 12px
4: 16px
5: 20px
6: 24px
8: 32px
10: 40px
12: 48px
16: 64px
20: 80px
```

**Border Radius**:
```
sm: 4px (inputs, small chips)
md: 8px (cards, buttons)
lg: 12px (modals, panels)
xl: 16px (large cards)
full: 9999px (pills, avatars)
```

**Shadows**:
```
sm: 0 1px 2px rgba(0,0,0,0.05)
md: 0 4px 6px rgba(0,0,0,0.1)
lg: 0 10px 15px rgba(0,0,0,0.1)
xl: 0 20px 25px rgba(0,0,0,0.1)
```

---

### Core Components

#### 1. Button Component

**Variants**:
- **Primary**: Blue background, white text (main CTAs)
- **Secondary**: White background, blue border and text (alternative actions)
- **Ghost**: Transparent, blue text (tertiary actions)
- **Danger**: Red background, white text (destructive actions)

**Sizes**:
- Small: 32px height, 12px padding
- Medium: 40px height, 16px padding (default)
- Large: 48px height, 24px padding (hero CTAs)

**States**:
- Default
- Hover: Darker background
- Active: Even darker, slight scale down
- Disabled: Gray, 50% opacity, no pointer
- Loading: Spinner replaces text

**Accessibility**:
- Min 44px tap target on mobile
- Focus ring: 2px offset, blue outline
- ARIA labels for icon-only buttons

**Example Implementation**:
```tsx
<Button
  variant="primary"
  size="large"
  onClick={handleCreateAgent}
  loading={isSubmitting}
>
  Confirm & Create Agent →
</Button>
```

---

#### 2. Input Component

**Variants**:
- Text input (single line)
- Textarea (multi-line)
- Tag input (chips)
- Slider (range)

**States**:
- Default
- Focus: Blue border, glow
- Error: Red border, error message below
- Disabled: Gray, no interaction
- Success: Green checkmark icon

**Accessibility**:
- Labels associated with `for` attribute
- Error messages linked via `aria-describedby`
- Required fields marked with `aria-required`

**Example**:
```tsx
<Input
  label="Agent Name"
  placeholder="Alex"
  value={name}
  onChange={setName}
  error={nameError}
  required
  helpText="This can be your name or a creative identity"
/>
```

---

#### 3. Card Component

**Usage**: Container for grouped content (agent preview, match results, admin metrics)

**Structure**:
```
┌────────────────────────┐
│  [Header/Title]        │
├────────────────────────┤
│  [Content Area]        │
│                        │
│                        │
├────────────────────────┤
│  [Footer/Actions]      │
└────────────────────────┘
```

**Variants**:
- Default: White background, subtle border
- Elevated: White with medium shadow
- Highlighted: Colored border (for user's agent)

**Responsive**: Stacks vertically on mobile, grid on desktop

---

#### 4. Tag/Chip Component

**Usage**: Interest tags, filters, status indicators

**Structure**: `[Label ×]` (label + optional close button)

**Colors**: Auto-assigned from palette for variety, or semantic (green for success)

**States**:
- Default
- Hover: Slightly darker
- Removable: Shows × on hover
- Disabled: Gray, no interaction

**Example**:
```tsx
<Tag
  label="AI Research"
  onRemove={handleRemove}
  color="purple"
/>
```

---

#### 5. Status Badge Component

**Usage**: Simulation status, system health, RSVP status

**Variants**:
- Success: Green background, "✓ Completed"
- Warning: Amber background, "⚠ Running"
- Error: Red background, "✗ Error"
- Info: Blue background, "ⓘ Pending"

**Size**: Small (fits inline with text)

---

#### 6. Network Graph Component

**Technology**: D3.js or React-Force-Graph

**Features**:
- Force-directed layout (agents repel, connections attract)
- Zoom and pan
- Node click to open detail
- Real-time updates (smooth animations for new connections)

**Accessibility Challenge**: Graph is inherently visual
- **Solution**: Provide alternative "List View" toggle showing same data as text list
- Screen reader: Announce node count, connection count

---

#### 7. Activity Feed Component

**Structure**: Vertical list of interaction cards

**Each Item**:
```
┌────────────────────────────────┐
│ [Icon] Agent → Targets         │
│ "Reasoning excerpt..."         │
│ [Action Type Badge]            │
│ 2 min ago                      │
└────────────────────────────────┘
```

**Features**:
- Auto-scroll (toggleable)
- Infinite scroll (load more on scroll)
- Filter by action type
- Search by agent name

---

#### 8. Progress Indicator Component

**Variants**:
- **Linear Bar**: For wizard steps, simulation rounds
- **Dots**: For onboarding screens
- **Spinner**: For loading states
- **Percentage**: For match generation progress

**Accessibility**:
- `role="progressbar"`
- `aria-valuenow`, `aria-valuemin`, `aria-valuemax`
- Text alternative for screen readers

---

#### 9. Modal/Drawer Component

**Usage**: Agent detail view, confirmation dialogs, examples

**Variants**:
- **Modal**: Center overlay (desktop)
- **Drawer**: Slide from bottom (mobile) or side (desktop)

**Structure**:
```
[Overlay - semi-transparent gray]
  ┌────────────────────────┐
  │  [× Close]             │
  │  [Header]              │
  ├────────────────────────┤
  │  [Scrollable Content]  │
  │                        │
  │                        │
  ├────────────────────────┤
  │  [Actions]             │
  └────────────────────────┘
```

**Accessibility**:
- Focus trap (Tab cycles within modal)
- ESC key closes
- `aria-modal="true"`
- Focus returns to trigger element on close

---

#### 10. Toast Notification Component

**Usage**: Success messages, error alerts, system updates

**Position**: Top-right (desktop), top-center (mobile)

**Auto-dismiss**: 5 seconds for success, 10 seconds for warnings, manual dismiss for errors

**Variants**:
- Success: Green icon + message
- Error: Red icon + message + retry button
- Info: Blue icon + message

---

## Interaction Patterns

### Micro-Interactions

**1. Button Click Feedback**
- Scale down slightly on click (0.98)
- Ripple effect from click point
- Haptic feedback on mobile (if supported)

**2. Form Validation**
- Real-time validation (on blur)
- Shake animation for errors
- Checkmark icon for valid inputs

**3. Loading States**
- Skeleton screens for initial load (avoid blank white screen)
- Inline spinners for button actions
- Progress bars for long operations (match generation)

**4. Celebration Moments**
- Confetti animation on agent creation success
- Gentle pulse on match results reveal
- Checkmark with bounce on RSVP confirmation

**5. Agent Interaction Animation**
- In network graph: When agent interacts, draw line between nodes with animated stroke
- Activity feed: New items slide in from top with fade
- My Agent: Highlight pulse when my agent acts

**6. Real-Time Updates**
- Smooth transitions, not jarring replacements
- Toast notification for important updates while on other screens
- Badge count on navigation items (e.g., "3 new interactions")

---

### Transitions

**Page Transitions**:
- Fade + slight slide up (100ms) for route changes
- Shared element transitions where possible (agent avatar from preview to dashboard)

**Modal/Drawer**:
- Modal: Fade overlay + scale up content (200ms)
- Drawer: Slide in from edge (250ms)

**List Items**:
- Stagger animation when list first loads (each item 50ms delay)
- Remove: Slide out + fade (150ms)

---

### Error Handling UX

**Principles**:
1. **Prevent errors**: Validation, clear labels, examples
2. **Explain errors**: Plain language, not technical codes
3. **Provide recovery**: Clear next steps, retry buttons

**Error Message Format**:
```
[❌ Icon] [Error Title]
[Explanation of what went wrong]
[What user should do next]
[Retry Button / Contact Support]
```

**Examples**:
- **OpenAI API Timeout**: "⏱️ The simulation is taking longer than expected. We're working on it! Try refreshing in 30 seconds or contact support if this persists."
- **Invalid Form Input**: "Agent name must be 2-50 characters. Please adjust and try again."
- **Database Connection Loss**: "Connection lost. Reconnecting... (auto-retry in 5 seconds)"

---

### Empty States

**Principles**: Empty states are opportunities to guide users

**Examples**:

**No Agents Created Yet**:
```
┌────────────────────────────────┐
│   [Illustration: Empty folder]  │
│                                 │
│   No Agents Yet                 │
│   Ready to create your first    │
│   AI agent?                     │
│                                 │
│   [Create Agent →]              │
└────────────────────────────────┘
```

**Simulation Not Started**:
```
Simulation hasn't started yet.
Check back at 7:00 PM when the simulation begins!
```

**No Match Results**:
```
Match results will appear here after the simulation completes.
Sit tight! We're analyzing agent interactions...
```

---

## Accessibility Implementation

### WCAG AA Compliance Checklist

**1. Perceivable**

✓ **Text Alternatives**:
- All images have alt text
- Icon-only buttons have aria-label
- Network graph has text alternative (list view)

✓ **Color Contrast**:
- Body text: 4.5:1 minimum (Gray 900 on White = 13.6:1)
- Large text (18pt+): 3:1 minimum
- Interactive elements: 3:1 minimum

✓ **Responsive Text**:
- Text resizable up to 200% without loss of function
- No horizontal scrolling at 320px viewport width

✓ **Non-Text Content**:
- Animations have reduced-motion alternatives
- Video/audio content has captions (if applicable)

**2. Operable**

✓ **Keyboard Accessible**:
- All interactive elements reachable via Tab
- Tab order follows visual order
- Focus indicators visible (2px blue outline)
- No keyboard traps

✓ **Timing**:
- No time limits on form completion (users can save and exit)
- Auto-scrolling can be paused
- Users control simulation playback (pause/play)

✓ **Navigation**:
- Skip to main content link
- Breadcrumbs in wizard show current location
- Heading hierarchy logical (H1 → H2 → H3)

✓ **Input Modalities**:
- All pointer interactions have keyboard equivalents
- Gestures (swipe) not required (alternatives provided)

**3. Understandable**

✓ **Readable**:
- Language attribute set on <html lang="en">
- Uncommon words explained (e.g., "agentic" defined in onboarding)
- Reading level: 8th grade or below for primary content

✓ **Predictable**:
- Consistent navigation across pages
- Interactive elements behave consistently
- No unexpected context changes (e.g., auto-submit)

✓ **Input Assistance**:
- Labels for all form fields
- Error messages clear and specific
- Inline help available via [?] icons

**4. Robust**

✓ **Compatible**:
- Valid HTML5 markup
- ARIA attributes used correctly
- Tested on screen readers (NVDA, VoiceOver)

---

### Screen Reader Optimizations

**Semantic HTML**:
```html
<nav>
<main>
<article>
<aside>
<header>
<footer>
```

**ARIA Landmarks**:
```html
<div role="region" aria-label="Simulation Activity Feed">
<button aria-pressed="false" aria-label="Pause simulation">
<input aria-required="true" aria-invalid="false" aria-describedby="name-error">
```

**Live Regions** (for real-time updates):
```html
<div aria-live="polite" aria-atomic="true">
  New interaction: Sarah approached Alex
</div>
```

**Skip Links**:
```html
<a href="#main-content" class="sr-only-focusable">
  Skip to main content
</a>
```

---

### Keyboard Navigation Map

**Global**:
- `Tab`: Next interactive element
- `Shift + Tab`: Previous interactive element
- `Enter`: Activate button/link
- `Space`: Activate button, toggle checkbox
- `Esc`: Close modal/drawer

**Wizard**:
- `Tab`: Move through form fields
- `Enter`: Submit current step (if valid)
- `Alt + Left Arrow`: Go back to previous step

**Network Graph**:
- `Tab`: Cycle through agent nodes
- `Enter`: Open agent detail
- `Arrow Keys`: Pan view
- `+ / -`: Zoom in/out

**Activity Feed**:
- `Tab`: Navigate interaction items
- `Enter`: Expand interaction details
- `P`: Pause/play auto-scroll

---

## Responsive Design Strategy

### Breakpoints

```
Mobile Small:  < 640px  (phones in portrait)
Mobile Large:  640-767px (phones in landscape)
Tablet:        768-1023px (tablets, small laptops)
Desktop:       1024-1279px (standard laptops)
Desktop Large: ≥ 1280px (large monitors)
```

### Mobile-First Approach

**Design from smallest screen up**:
1. Start with mobile layout (320px base)
2. Add complexity as screen size increases
3. Never hide critical features on mobile

---

### Layout Adaptations

**Agent Creation Wizard**:
- Mobile: Full-screen steps, vertical layout
- Desktop: Centered 600px width card, more whitespace

**Simulation Observer**:
- Mobile: Tabbed interface (Graph | Feed | My Agent)
- Tablet: Split view (Graph 50% | Feed 50%)
- Desktop: Three-column (Graph 60% | Feed 30% | Status 10%)

**Match Results**:
- Mobile: Stacked profiles (one per row)
- Desktop: Grid of profiles (4 columns)

**Admin Dashboard**:
- Mobile: Not optimized (admin tools expected on desktop)
- Tablet/Desktop: Sidebar + main content

---

### Touch Targets

**Minimum Size**: 44x44px (Apple HIG) or 48x48px (Material Design)

**Spacing**: 8px minimum between adjacent touch targets

**Examples**:
- Buttons: 48px height on mobile
- Tag close buttons: 32px tap area (even if icon is 16px)
- Network graph nodes: 40px diameter

---

### Performance Optimizations for Mobile

**Image Optimization**:
- Use WebP format with JPEG/PNG fallbacks
- Lazy load images below the fold
- Serve responsive images (`srcset`)

**Code Splitting**:
- Lazy load routes (simulation, admin not loaded until accessed)
- Defer non-critical JavaScript

**Network Graph on Mobile**:
- Reduce node count on small screens (show top 20 active agents)
- Simplify rendering (fewer animation frames)

**Real-Time Updates**:
- Throttle updates on mobile (1 update/2 seconds vs. real-time on desktop)
- Batch database queries

---

### Testing Matrix

| Device | Browser | Viewport | Priority |
|--------|---------|----------|----------|
| iPhone 12 | Safari | 390x844 | High |
| Pixel 5 | Chrome | 393x851 | High |
| iPad Air | Safari | 820x1180 | Medium |
| Laptop | Chrome | 1280x720 | High |
| Desktop | Firefox | 1920x1080 | Medium |

**Test Scenarios**:
- Create agent on mobile
- Watch simulation on desktop
- View match results on tablet
- Admin controls on desktop only

---

## Design Deliverables Checklist

**Phase 1: Foundation (Before Dev Starts)**
- [ ] Complete design system documentation (this document)
- [ ] Color palette finalized with accessibility verification
- [ ] Typography scale and font loading strategy
- [ ] Component library mockups (Figma/Sketch)
- [ ] Iconography set (custom or from library like Heroicons)

**Phase 2: High-Fidelity Screens (Week 1-2)**
- [ ] All 11 screens designed in hi-fi (mobile + desktop)
- [ ] Interactive prototype for user testing (optional but recommended)
- [ ] Design handoff to developers (Figma → Code, with specs)

**Phase 3: Motion & Micro-Interactions (Week 2-3)**
- [ ] Animation specifications documented
- [ ] Loading states designed
- [ ] Error states designed
- [ ] Empty states designed

**Phase 4: Accessibility Audit (Week 3-4)**
- [ ] Color contrast verified with tools (Stark, Colorblind simulator)
- [ ] Keyboard navigation flows tested
- [ ] Screen reader testing completed (NVDA/VoiceOver)
- [ ] WCAG AA checklist signed off

**Phase 5: Responsive Validation (Week 4)**
- [ ] Mobile designs validated on real devices
- [ ] Tablet breakpoint edge cases resolved
- [ ] Touch target sizes verified
- [ ] Cross-browser testing (Chrome, Safari, Firefox)

---

## Next Steps for Implementation

**Recommended Tools**:
- **Design**: Figma (collaborative, dev-friendly)
- **Prototyping**: Figma prototypes or Framer
- **Handoff**: Figma Inspect or Zeplin
- **Icons**: Heroicons (Tailwind-compatible) or Feather Icons
- **Animation**: Framer Motion (React) or GSAP

**Frontend Stack Alignment**:
- Use **Tailwind CSS** for utility-first styling (aligns with design tokens)
- Use **Headless UI** (by Tailwind) for accessible components
- Use **D3.js** or **React-Force-Graph** for network visualization

**Developer Collaboration**:
- Weekly design review sessions during implementation
- Shared Figma file with developer access
- Design QA before each deployment (compare build to designs)

---

**End of UX/UI Architecture Document**

*This document provides the complete visual and interaction blueprint for the Agentic NYC: Build-Then-Dine platform. For technical implementation details, refer to the Technical Architecture Document.*
