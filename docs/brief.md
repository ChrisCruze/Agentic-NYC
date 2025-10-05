# Project Brief: Agentic NYC: Build-Then-Dine

## Executive Summary

Agentic NYC: Build-Then-Dine is a revolutionary web and mobile application that empowers users to create personalized AI agents, which then interact in a simulated social environment to find compatible connections for real-world curated dining experiences. This project serves as both a functional networking platform and a live research experiment exploring how AI agents can mediate authentic human connections. The platform will debut at AI Week New York 2025 (October 8, 2025), where participants will build their agents during a guided workshop and experience AI-facilitated networking firsthand through an optional supper club experience.

---

## Problem Statement

### Current State and Pain Points

Traditional networking events suffer from several fundamental challenges:
- **Inefficient matching**: Attendees rely on chance encounters and surface-level conversations to find meaningful connections
- **Social anxiety barriers**: Many professionals struggle with cold introductions and small talk, leading to missed opportunities
- **Limited depth**: Time constraints prevent attendees from discovering genuine compatibility beyond initial impressions
- **No pre-qualification**: Participants invest time and energy without knowing if compatible connections are even present at the event

### Impact of the Problem

The networking industry generates billions in event revenue annually, yet satisfaction rates remain low. Studies show that 60-70% of networking event attendees leave without making meaningful connections. This represents a massive waste of human potential, time, and resources. For professionals seeking authentic collaboration or friendship, current networking paradigms are fundamentally broken.

### Why Existing Solutions Fall Short

- **Dating apps** focus on romantic matching but fail to address professional or friendship networking
- **LinkedIn networking** provides digital connection without real-world follow-through
- **Traditional networking events** rely entirely on serendipity and social capital
- **Algorithmic matching platforms** lack transparency and fail to capture the nuance of human compatibility

### Urgency and Importance

As AI agent technology matures, we're entering the "agentic internet" era where digital representatives will increasingly mediate human interaction. This project represents a critical opportunity to explore these dynamics in a controlled, human-first environment. The October 2025 event provides a concrete deadline and real-world testing ground for validating the concept while contributing to the broader conversation about AI's role in social systems.

---

## Proposed Solution

### Core Concept and Approach

Agentic NYC creates a three-phase experience:

1. **Agent Creation**: Users define AI agents by specifying their identity, interests, values, and social goals through an intuitive guided interface
2. **Simulation Environment**: These agents interact autonomously in a controlled digital environment, forming connections based on compatibility
3. **Real-World Translation**: The system generates curated dining groups based on agent interactions, with transparent reasoning explaining each match

### Key Differentiators from Existing Solutions

- **Observable Agency**: Unlike black-box algorithms, users can observe their agents interacting and understand the reasoning behind matches
- **Educational Component**: The platform teaches users fundamental principles of agentic systems (perception, cognition, action loops) through experiential learning
- **Physical Manifestation**: Digital connections translate immediately into real-world dining experiences, creating accountability and follow-through
- **Research-Driven**: The system is designed as a research framework exploring multi-agent social dynamics, not just a commercial product

### Why This Solution Will Succeed

The platform addresses the core networking problem (inefficient matching) while simultaneously educating users about AI agency and providing tangible real-world outcomes. By combining transparency, education, and immediate physical follow-through, it creates a complete loop from digital exploration to human connection. The event format provides built-in accountability and creates a shared experience that bonds participants.

### High-Level Vision for the Product

We envision a modular, evolvable platform that can expand beyond single events into a persistent "AI social economy." Users maintain their agents over time, which continue to network on their behalf across multiple contexts (professional events, social gatherings, hobby communities). The system becomes a trusted social mediator that augments—not replaces—human connection.

---

## Target Users

### Primary User Segment: Tech-Savvy Networkers

**Demographic/Firmographic Profile:**
- Professionals aged 25-45 working in tech, startups, AI/ML, or creative industries
- Based in major metropolitan areas (initially NYC)
- Comfortable with technology and curious about AI applications
- Likely to attend industry events, conferences, and meetups

**Current Behaviors and Workflows:**
- Attend 2-5 networking events per month
- Maintain active LinkedIn presence but struggle to convert digital connections to real relationships
- Use multiple apps and platforms for professional networking with limited satisfaction
- Value efficiency and are willing to try novel approaches to networking

**Specific Needs and Pain Points:**
- Want to make meaningful professional connections but find traditional networking exhausting
- Desire transparency in how matches are made (tired of opaque algorithms)
- Seek community around shared interests and values, not just transactional professional connections
- Need filtering mechanisms to identify high-quality connections before investing time

**Goals They're Trying to Achieve:**
- Build authentic professional relationships that could lead to collaborations, partnerships, or friendships
- Learn about AI agent technology through hands-on experience
- Efficiently identify compatible people in their network ecosystem
- Reduce the social friction and anxiety associated with cold networking

### Secondary User Segment: AI/Research Enthusiasts

**Demographic/Firmographic Profile:**
- Researchers, students, or professionals working directly in AI/ML fields
- Academics exploring multi-agent systems, social computing, or human-AI interaction
- Developers interested in building agentic applications

**Current Behaviors and Workflows:**
- Actively experiment with AI tools and frameworks
- Participate in hackathons, research workshops, and technical meetups
- Maintain GitHub repositories and engage with open-source AI projects
- Read papers on agent architectures, LLM applications, and emergent behavior

**Specific Needs and Pain Points:**
- Seek real-world applications to test theoretical concepts about agent behavior
- Want to understand how multi-agent systems produce emergent social dynamics
- Need practical examples of agentic design patterns (guardrails, observability, cost tracking)
- Desire hands-on learning opportunities beyond tutorials and documentation

**Goals They're Trying to Achieve:**
- Gain practical experience building observable, controllable AI agents
- Understand the ethical and design challenges in creating autonomous social agents
- Build a working agent repository they can modify and extend
- Contribute to the broader research conversation about AI-mediated social systems

---

## Goals & Success Metrics

### Business Objectives

- **Event Success (Oct 8, 2025)**: 80+ registered attendees, 90% successful agent creation rate, 85% satisfaction score
- **Product Validation**: Demonstrate that AI-mediated matching produces higher satisfaction than random assignment (measured via post-event survey)
- **Platform Scalability**: Architecture supports 500+ concurrent users for future events without degradation
- **Commercial Viability**: Secure 2-3 partnership commitments (venues, event organizers) for future deployments by Q1 2026
- **Research Output**: Publish findings on multi-agent social dynamics and user experience with AI agents (academic paper or technical whitepaper by Q2 2026)

### User Success Metrics

- **Agent Creation Completion**: 90% of users successfully create and preview their agent within 20 minutes
- **Simulation Engagement**: Users spend average 5+ minutes observing agent interactions
- **Match Acceptance**: 80% of users join their assigned dining group
- **Connection Quality**: 70% of participants report meeting at least one person they'd like to stay in touch with
- **Learning Outcomes**: 75% of participants can explain core agent concepts (perception, reasoning, action) in post-event survey

### Key Performance Indicators (KPIs)

- **Agent Creation Success Rate**: Percentage of users who complete agent profile → Target: 90%
- **Simulation Participation**: Percentage of created agents that successfully enter simulation → Target: 95%
- **Match Quality Score**: User-reported satisfaction with their dining group assignment (1-10 scale) → Target: 7.5+ average
- **Conversion to Dining**: Percentage of matched users who attend the supper club → Target: 70%
- **Net Promoter Score (NPS)**: Overall event recommendation likelihood → Target: 50+
- **Technical Reliability**: System uptime during event → Target: 99.5%
- **Cost Per Match**: OpenAI API costs per successful match generated → Target: <$2.00

---

## MVP Scope

### Core Features (Must Have)

- **User Authentication**: Google Sign-In integration via Firebase Auth for simple, secure onboarding
- **Agent Profile Creation**: Guided form-based interface capturing identity (name, bio), interests (tags/keywords), values (personality dimensions), and social goals (what user wants from connections)
- **Agent Preview**: Visual or textual summary showing user what their agent "looks like" before entering simulation
- **Simulation Engine**: Backend cloud functions (Firebase Functions + OpenAI API) that run periodic interaction loops where agents perceive each other, reason about compatibility, and take actions (approach, engage, group formation)
- **Simulation View (Observer UI)**: Real-time interface displaying agents as visual entities (avatars/nodes) with interaction logs showing what agents are "saying" or "thinking" as they interact
- **Match Generation**: Algorithm that analyzes interaction logs and produces curated dining groups (4-6 people) with transparent reasoning explaining why each group was formed
- **Match Results Display**: Clean interface showing users their assigned group members with profiles and match rationale
- **Basic Admin Dashboard**: Event organizer view to monitor agent creation progress, simulation status, and trigger match generation manually

### Out of Scope for MVP

- Voice interaction capabilities (VAPI integration deferred to Phase 2)
- Mobile native apps (web-responsive only for MVP)
- Persistent multi-event agent profiles (single-use agents for MVP)
- User-to-user direct messaging before the event
- Post-event follow-up features or connection management
- Advanced simulation controls (user intervention in agent behavior mid-simulation)
- Integration with calendar/scheduling systems for dining RSVPs
- Payment processing for paid events
- Multi-language support (English only for MVP)

### MVP Success Criteria

The MVP is successful if, on October 8, 2025:
1. 80+ users can create agents without technical assistance
2. The simulation runs without crashing and produces observable interactions
3. Match generation completes within 30 minutes and creates groups that users accept
4. At least 50 users attend the curated supper club based on their AI-generated matches
5. Post-event survey shows 70%+ users found the experience valuable and would recommend it

---

## Post-MVP Vision

### Phase 2 Features

- **Voice Interactions (VAPI)**: Enable users to create agent profiles through conversational voice interfaces rather than forms, making creation more natural and accessible
- **Mobile Native Apps**: iOS and Android apps for on-the-go agent monitoring and interaction
- **Enhanced Simulation Control**: Allow users to provide mid-simulation guidance or constraints to their agents
- **Post-Event Connection Tools**: In-app messaging, calendar integration, and follow-up facilitation for matched groups
- **Multi-Event Persistence**: Users maintain and evolve their agents across multiple events, building richer interaction histories
- **Custom Simulation Environments**: Themed environments (professional networking, hobby-based, location-specific) with different interaction rules

### Long-Term Vision (1-2 Years)

Transform from a single-event platform into a **persistent AI social economy** where:
- Users maintain AI representatives that network continuously across digital and physical spaces
- Agents negotiate on behalf of users for meeting times, venues, and group activities
- The platform becomes infrastructure for community organizers, event hosts, and social clubs
- Multi-agent interaction data generates insights into social dynamics and compatibility science
- The system evolves into a trusted social operating layer that augments human connection at scale

### Expansion Opportunities

- **B2B Licensing**: Sell white-label versions to corporate event organizers, conferences, and professional associations
- **Vertical Specialization**: Purpose-built variants for dating, alumni networking, coworking spaces, or hobby communities
- **Research Partnerships**: Collaborate with universities studying multi-agent systems, computational social science, or human-AI interaction
- **API Platform**: Open up agent interaction engine as developer platform for third-party applications
- **Geographic Expansion**: Deploy in additional cities (SF, London, Berlin, Tokyo) with local event partnerships

---

## Technical Considerations

### Platform Requirements

- **Target Platforms**: Web application (responsive design for desktop, tablet, mobile browsers)
- **Browser/OS Support**: Modern browsers (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+); iOS 14+ and Android 10+ for mobile web
- **Performance Requirements**:
  - Agent profile creation completes in <3 seconds
  - Simulation view updates in real-time with <1 second latency
  - Support 100+ concurrent users during peak event hours
  - Match generation completes for 100 agents in <5 minutes

### Technology Preferences

- **Frontend**: React or Next.js for component-based UI with real-time data binding; Tailwind CSS for rapid, consistent styling
- **Backend**: Firebase suite (Authentication, Realtime Database, Cloud Functions) for serverless, scalable infrastructure
- **Database**: Firebase Realtime Database for low-latency agent state and interaction logs; potential Firestore for structured match results
- **Hosting/Infrastructure**: Firebase Hosting for static assets; Vercel or Netlify as alternative for Next.js deployment; OpenAI API for LLM-based reasoning; VAPI for optional voice features (Phase 2)

### Architecture Considerations

- **Repository Structure**: Monorepo preferred (frontend, cloud functions, shared types in single repo) for easier coordination during rapid development
- **Service Architecture**: Event-driven serverless (Firebase Cloud Functions triggered by database changes); simulation engine runs as scheduled function or manual trigger; stateless API design for scalability
- **Integration Requirements**:
  - OpenAI API for agent reasoning (GPT-4 or GPT-3.5-turbo)
  - Firebase Realtime Database listeners for live updates
  - Google OAuth for authentication
  - Potential webhook integration with Cuculi booking system for dining RSVPs
- **Security/Compliance**:
  - Secure API key management (Firebase environment config)
  - User data privacy (minimal PII collection, clear consent for simulation participation)
  - Rate limiting on OpenAI API calls to control costs
  - Content moderation for user-generated agent profiles to prevent abuse

---

## Constraints & Assumptions

### Constraints

- **Budget**: Development budget capped at $15K (covers Firebase infrastructure, OpenAI API credits, development tooling); Event hosting costs covered separately by Pulse NYC partnership
- **Timeline**: MVP must be feature-complete by September 15, 2025 (3 weeks before event) to allow for testing and iteration; Event fixed on October 8, 2025
- **Resources**: Small team (1 PM, 1-2 engineers, 1 designer, 1 AI/research lead); Limited availability of team members (likely part-time or volunteer contributors)
- **Technical**: Firebase free tier limits (10GB/month Realtime Database storage, 125K/month function invocations); OpenAI API rate limits and cost constraints (~$0.002-0.01 per agent interaction at current pricing)

### Key Assumptions

- Users attending AI Week NYC are tech-savvy enough to create agents without extensive hand-holding
- OpenAI API provides sufficient reasoning quality for believable agent interactions
- Firebase Realtime Database can handle 100+ concurrent connections without performance degradation
- Participants will trust AI-generated matches enough to attend assigned dining groups
- The venue (The Brazen Tavern) can accommodate flexible seating for dynamically-generated groups
- Cuculi partnership provides dining logistics support (reservations, seating, etc.)
- Google Sign-In is acceptable authentication method for target audience (no email/password needed)
- Simulation can produce interesting observable behavior within 60-90 minute timeframe during event
- Team can deliver MVP in ~4 months (June-September 2025) with part-time effort

---

## Risks & Open Questions

### Key Risks

- **Technical Reliability During Event**: If Firebase or OpenAI API experiences downtime during the October 8 event, the entire experience fails. *Mitigation: Build fallback manual matching process; load test infrastructure beforehand; have backup simulation data pre-generated*
- **Agent Interaction Quality**: If simulated agent conversations are nonsensical or boring, users will disengage. *Mitigation: Invest heavily in prompt engineering; conduct user testing of simulation outputs; allow manual curation of interaction quality*
- **Low Supper Club Attendance**: If matched users don't trust AI recommendations and skip dining, the core value prop fails. *Mitigation: Set expectations clearly; provide transparent match reasoning; offer opt-out but encourage participation*
- **Runaway API Costs**: OpenAI costs could spike unexpectedly if simulation design is inefficient. *Mitigation: Implement cost tracking dashboard; set hard budget limits; optimize prompts for token efficiency*
- **The Hybrid Experience Fallacy**: Event tries to be both technical workshop and social mixer, satisfying neither audience. *Mitigation: Clearly segment event phases; provide opt-out paths for those less interested in building; focus UX on simplicity*

### Open Questions

- How long should the simulation run before generating matches? (Too short = shallow interactions; too long = users get bored)
- Should users see their agents interacting in real-time, or only receive final results?
- What level of agent customization is optimal? (Too little = feels generic; too much = overwhelming for users)
- How do we handle agents that "don't click" with anyone in the simulation?
- Should groups be optimized for maximum compatibility or interesting diversity?
- What happens if someone creates an offensive or inappropriate agent profile?
- How do we balance agent autonomy with user control/accountability?

### Areas Needing Further Research

- **Multi-agent interaction protocols**: What conversation structure produces emergent group formation most reliably?
- **Identity encoding methods**: What minimal set of attributes captures enough personality for meaningful matching?
- **Transparency vs. mystique trade-off**: How much "under the hood" detail should users see vs. preserving the magic?
- **Comparative baseline**: How do AI-generated groups compare to random assignment or human matchmaking?
- **User mental models**: How do participants conceptualize their relationship to their agents?
- **Ethical considerations**: What happens when AI agents misrepresent their creators or create uncomfortable matches?

---

## Appendices

### A. Research Summary

This project builds on established research in several domains:

**Multi-Agent Systems**: Draws on research into emergent behavior in multi-agent simulations (flocking, consensus formation, social network formation). The simulation design borrows from agent-based modeling traditions in computational social science.

**Human-AI Interaction**: Informed by work on AI transparency, explainable AI, and user trust in algorithmic systems. The decision to make agent interactions observable stems from research showing transparency increases user acceptance of AI recommendations.

**Social Computing**: Related to social matching platforms (dating apps, professional networking) but with explicit focus on AI mediation and educational components.

**Agentic AI Design**: Aligned with emerging frameworks for building LLM-powered agents (ReAct, AutoGPT, etc.), adapted for social rather than task-completion contexts.

**Key Insight from README**: The "Authenticity Paradox" identified in the README is a central research question—does making matching mechanics visible reduce or enhance the authenticity of resulting connections?

### B. Stakeholder Input

**Pulse NYC (Vladimir Shifrin)**: Provided event venue, marketing platform (AI Week New York 2025), and community network. Expects event to drive attendance and engagement for broader festival.

**Cuculi**: Partnership for supper club logistics and potential future white-label opportunities. Interested in validating AI-powered social matching for their business model.

**AI Week Attendees (Target Users)**: Early feedback from community surveys indicates strong interest in hands-on AI experiences and novel networking formats. Concerns raised about complexity and time commitment.

### C. References

- [Firebase Documentation](https://firebase.google.com/docs)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- AI Week New York 2025 event listing
- README.md (project repository)
- Research literature on multi-agent systems and social computing (to be compiled)

---

## Next Steps

### Immediate Actions

1. **Secure technical resources**: Confirm engineering and design team availability/commitment by June 15, 2025
2. **Set up development environment**: Initialize Firebase project, configure authentication, set up GitHub repository structure by June 20, 2025
3. **Define data schema**: Finalize Firebase database structure for User, AgentProfile, InteractionLog, MatchResult, TableGroup objects by June 25, 2025
4. **Create wireframes**: Design team produces UX flows for agent creation, simulation view, and match results by July 1, 2025
5. **Prototype agent interaction logic**: AI/Research team develops initial prompts and interaction protocols, test with 5-10 synthetic agents by July 10, 2025
6. **Establish success metrics tracking**: Implement analytics/logging to measure KPIs defined in this brief by July 15, 2025

### PM Handoff

This Project Brief provides the full context for **Agentic NYC: Build-Then-Dine**. Please start in 'PRD Generation Mode', review the brief thoroughly to work with the user to create the PRD section by section as the template indicates, asking for any necessary clarification or suggesting improvements.
