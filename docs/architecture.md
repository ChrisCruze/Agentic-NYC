# Technical Architecture Document
## Agentic NYC: Build-Then-Dine

**Version**: 1.0
**Date**: October 5, 2025
**Author**: Technical Architect (based on PRD v1.0)

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Database Schema](#database-schema)
4. [Cloud Functions Specification](#cloud-functions-specification)
5. [Frontend Architecture](#frontend-architecture)
6. [OpenAI Integration](#openai-integration)
7. [Real-Time Data Flow](#real-time-data-flow)
8. [Security & Privacy](#security--privacy)
9. [Deployment Architecture](#deployment-architecture)
10. [Scalability & Performance](#scalability--performance)
11. [Monitoring & Observability](#monitoring--observability)
12. [Development Workflow](#development-workflow)

---

## System Overview

### High-Level Architecture

**Architecture Pattern**: Serverless Event-Driven

**Core Technologies**:
- **Frontend**: Next.js (React 18+) with TypeScript
- **Backend**: Firebase Cloud Functions (Node.js 18 with TypeScript)
- **Database**: Firebase Realtime Database
- **Authentication**: Firebase Auth (Google Sign-In)
- **AI Inference**: OpenAI API (GPT-4 or GPT-3.5-turbo)
- **Hosting**: Vercel (frontend), Firebase Hosting (alternative)
- **Repository**: Monorepo with Turborepo or Nx

### Design Principles

1. **Event-Driven**: Database changes trigger cloud functions automatically
2. **Serverless-First**: No server management, auto-scaling
3. **Real-Time by Default**: Firebase Realtime Database listeners for live updates
4. **Type-Safe**: Shared TypeScript interfaces across frontend and backend
5. **Cost-Conscious**: Optimize for Firebase free tier, monitor OpenAI API costs
6. **Observability**: Structured logging, error tracking, cost monitoring

### Key Architectural Decisions

| Decision | Rationale |
|----------|-----------|
| **Monorepo** | Small team, shared types, coordinated deployments |
| **Firebase Realtime DB (not Firestore)** | Better for real-time updates, simpler queries, lower latency |
| **Next.js (not CRA)** | SSR for better performance, API routes for helpers, easy Vercel deployment |
| **Cloud Functions v2** | Better performance, concurrent requests, lower cold start |
| **OpenAI API (not self-hosted LLM)** | Faster development, no infrastructure management, high quality |
| **Vercel (not Firebase Hosting)** | Better Next.js integration, automatic preview deployments, edge functions |

---

## Architecture Diagram

### System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  Next.js Frontend (TypeScript + React)                        │ │
│  │  ─────────────────────────────────────────                    │ │
│  │  • Pages: Welcome, Onboarding, Agent Creation, Simulation,    │ │
│  │           Matches, Admin Dashboard                            │ │
│  │  • Components: Design System (Buttons, Inputs, Cards, etc.)   │ │
│  │  • State: React Context + Firebase Hooks                      │ │
│  │  • Styling: Tailwind CSS                                      │ │
│  │  • Visualization: D3.js (Network Graph)                       │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                            ↕ HTTPS                                  │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                        HOSTING LAYER                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Vercel Edge Network                                                │
│  • SSR for initial page loads                                       │
│  • Static asset CDN                                                 │
│  • Automatic HTTPS                                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                     FIREBASE SERVICES LAYER                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────────┐  │
│  │ Firebase Auth    │  │ Realtime Database│  │ Cloud Functions │  │
│  │ ──────────────── │  │ ──────────────── │  │ ─────────────── │  │
│  │ • Google OAuth   │  │ • /users         │  │ • createAgent   │  │
│  │ • User sessions  │  │ • /agents        │  │ • runSimulation │  │
│  │ • Custom claims  │  │ • /simulations   │  │ • generateMatch │  │
│  │   (admin role)   │  │ • /interactions  │  │ • moderateAgent │  │
│  │                  │  │ • /matchResults  │  │ • costTracker   │  │
│  │                  │  │ • /monitoring    │  │                 │  │
│  └──────────────────┘  └──────────────────┘  └─────────────────┘  │
│           ↕                     ↕                      ↕            │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      EXTERNAL SERVICES LAYER                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────────┐  │
│  │ OpenAI API       │  │ Sentry           │  │ Analytics       │  │
│  │ ──────────────── │  │ ──────────────── │  │ ─────────────── │  │
│  │ • GPT-4 Turbo    │  │ • Error tracking │  │ • Plausible or  │  │
│  │ • Agent reasoning│  │ • Performance    │  │   Google Analytics│
│  │ • Compatibility  │  │   monitoring     │  │ • Event tracking│  │
│  │   analysis       │  │                  │  │                 │  │
│  └──────────────────┘  └──────────────────┘  └─────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow Example: Agent Interaction

```
User A watches simulation
        ↓
Frontend subscribes to /interactions/{simulationId}
        ↓
Cloud Function (scheduled) runs simulation round
        ↓
For each agent:
  1. Read agent profile from /agents/{agentId}
  2. Read other agents in simulation
  3. Call OpenAI API with agent context
  4. Parse response (perception, reasoning, action)
  5. Write interaction to /interactions/{simulationId}/{interactionId}
        ↓
Firebase Realtime Database triggers listener
        ↓
Frontend receives new interaction data
        ↓
UI updates: Network graph adds edge, Activity feed shows new item
        ↓
User sees agent interaction in <1 second
```

---

## Database Schema

### Firebase Realtime Database Structure

**Key Principles**:
- **Denormalization**: Optimize for read performance (event use case)
- **Shallow Queries**: Structure allows querying specific paths without over-fetching
- **Real-Time Friendly**: Paths designed for efficient listeners
- **Scalability**: Indexed fields for performance

### Complete Schema

```json
{
  "users": {
    "{userId}": {
      "uid": "string (Firebase Auth UID)",
      "email": "string",
      "displayName": "string",
      "photoURL": "string (optional)",
      "agentId": "string (reference to /agents/{agentId})",
      "createdAt": "number (timestamp)",
      "isAdmin": "boolean (optional, for admin users)"
    }
  },

  "agents": {
    "{agentId}": {
      "agentId": "string (push key)",
      "userId": "string (creator)",
      "name": "string (2-50 chars)",
      "bio": "string (50-300 chars)",
      "interests": ["string", "string", ...], // array of 3-10 tags
      "values": {
        "introvertExtrovert": "number (0-100, 50=balanced)",
        "professionalCasual": "number (0-100)",
        "listenerSharer": "number (0-100)",
        "depthBreadth": "number (0-100)",
        "collaborativeIndependent": "number (0-100)"
      },
      "socialGoals": "string (20-200 chars)",
      "status": "string (draft|active|archived)",
      "createdAt": "number (timestamp)",
      "updatedAt": "number (timestamp)",
      "moderationStatus": "string (pending|approved|flagged)",
      "moderationFlags": ["string"] // optional, if content moderation detects issues
    }
  },

  "simulations": {
    "{simulationId}": {
      "simulationId": "string (push key)",
      "eventId": "string (e.g., 'ai-week-oct-2025')",
      "status": "string (pending|running|paused|completed|error)",
      "currentRound": "number (0-indexed)",
      "maxRounds": "number (default 10)",
      "roundInterval": "number (seconds, default 30)",
      "participatingAgentIds": ["agentId1", "agentId2", ...],
      "startTime": "number (timestamp)",
      "endTime": "number (timestamp, null if not completed)",
      "config": {
        "openAIModel": "string (gpt-4-turbo-preview)",
        "maxCostPerRound": "number (dollars)"
      },
      "createdAt": "number (timestamp)",
      "createdBy": "string (admin userId)"
    }
  },

  "interactions": {
    "{simulationId}": {
      "{interactionId}": {
        "interactionId": "string (push key)",
        "simulationId": "string (parent reference)",
        "round": "number (which simulation round)",
        "timestamp": "number (timestamp)",
        "agentId": "string (initiating agent)",
        "agentName": "string (denormalized for display)",
        "targetAgentIds": ["agentId", ...], // agents perceived/engaged
        "perception": "string (agent's observation summary)",
        "reasoning": "string (agent's compatibility analysis)",
        "action": "string (approach|engage|group-form|observe|wait)",
        "actionDetails": {
          "type": "string (same as action)",
          "targets": ["agentId", ...],
          "groupId": "string (if action=group-form)"
        },
        "openAICost": "number (estimated cost in dollars)",
        "tokens": {
          "prompt": "number",
          "completion": "number",
          "total": "number"
        }
      }
    }
  },

  "matchResults": {
    "{simulationId}": {
      "groups": {
        "{groupId}": {
          "groupId": "string (push key)",
          "simulationId": "string",
          "memberAgentIds": ["agentId1", "agentId2", ...], // 4-6 agents
          "memberUserIds": ["userId1", "userId2", ...], // denormalized
          "compatibilityScore": "number (0-100 average)",
          "reasoning": "string (why this group was formed)",
          "evidenceInteractionIds": ["interactionId", ...], // supporting evidence
          "createdAt": "number (timestamp)"
        }
      },
      "userMatches": {
        "{userId}": {
          "userId": "string",
          "simulationId": "string",
          "groupId": "string (reference to /matchResults/{simId}/groups/{groupId})",
          "groupMemberIds": ["userId", ...], // includes self
          "reasoning": "string (personalized match explanation)",
          "rsvp": "string (pending|attending|declined)",
          "notificationSent": "boolean",
          "viewedAt": "number (timestamp, null if not viewed)",
          "rsvpAt": "number (timestamp, null if not responded)",
          "createdAt": "number (timestamp)"
        }
      },
      "metadata": {
        "generatedAt": "number (timestamp)",
        "generatedBy": "string (admin userId or 'system')",
        "totalGroups": "number",
        "totalMatched": "number",
        "algorithm": "string (e.g., 'compatibility-clustering-v1')",
        "status": "string (pending|published|archived)"
      }
    }
  },

  "monitoring": {
    "costs": {
      "{simulationId}": {
        "totalCost": "number (dollars)",
        "openAICost": "number (dollars)",
        "firebaseCost": "number (estimated dollars)",
        "costByRound": {
          "0": "number",
          "1": "number",
          // ... per round
        },
        "updatedAt": "number (timestamp)"
      },
      "overall": {
        "totalBudget": "number (15000 for MVP)",
        "spentToDate": "number (dollars)",
        "projectedTotal": "number (dollars)",
        "lastUpdated": "number (timestamp)"
      }
    },
    "errors": {
      "{errorId}": {
        "errorId": "string (push key)",
        "timestamp": "number",
        "component": "string (simulation|match-gen|frontend|auth)",
        "errorType": "string (openai-timeout|database-error|validation-error)",
        "message": "string (error message)",
        "stack": "string (stack trace, if available)",
        "context": "object (additional debugging info)",
        "resolved": "boolean (default false)"
      }
    },
    "metrics": {
      "agentCreation": {
        "total": "number",
        "byDay": {
          "2025-10-08": "number",
          // ...
        },
        "avgTimeToComplete": "number (seconds)"
      },
      "simulation": {
        "totalRuns": "number",
        "avgDuration": "number (seconds)",
        "avgInteractionsPerAgent": "number"
      },
      "matching": {
        "totalMatches": "number",
        "avgGroupSize": "number",
        "avgCompatibilityScore": "number",
        "rsvpRate": "number (percentage attending)"
      }
    }
  }
}
```

### Database Indexes (for performance)

**Firebase Realtime Database Rules + Indexes**:

```json
{
  "rules": {
    ".read": "false",
    ".write": "false",

    "users": {
      "$userId": {
        ".read": "$userId === auth.uid || root.child('users').child(auth.uid).child('isAdmin').val() === true",
        ".write": "$userId === auth.uid"
      }
    },

    "agents": {
      ".read": "auth != null",
      ".indexOn": ["userId", "status", "createdAt"],
      "$agentId": {
        ".write": "auth != null && (!data.exists() || data.child('userId').val() === auth.uid)"
      }
    },

    "simulations": {
      ".read": "auth != null",
      "$simulationId": {
        ".write": "root.child('users').child(auth.uid).child('isAdmin').val() === true"
      }
    },

    "interactions": {
      "$simulationId": {
        ".read": "auth != null",
        ".indexOn": ["round", "timestamp", "agentId"],
        ".write": "root.child('users').child(auth.uid).child('isAdmin').val() === true"
      }
    },

    "matchResults": {
      "$simulationId": {
        "groups": {
          ".read": "auth != null"
        },
        "userMatches": {
          "$userId": {
            ".read": "$userId === auth.uid || root.child('users').child(auth.uid).child('isAdmin').val() === true",
            ".write": "$userId === auth.uid" // allow users to update RSVP
          }
        }
      }
    },

    "monitoring": {
      ".read": "root.child('users').child(auth.uid).child('isAdmin').val() === true",
      ".write": "root.child('users').child(auth.uid).child('isAdmin').val() === true"
    }
  }
}
```

### Data Size Estimates (for 100 users at event)

| Collection | Records | Avg Size | Total Size |
|------------|---------|----------|------------|
| users | 100 | 200 bytes | 20 KB |
| agents | 100 | 1 KB | 100 KB |
| simulations | 1 | 500 bytes | 0.5 KB |
| interactions | ~1,200 (10 rounds × 100 agents × ~1.2 interactions/agent/round) | 800 bytes | ~960 KB |
| matchResults | ~20 groups + 100 userMatches | 2 KB + 500 bytes each | ~90 KB |
| monitoring | ~100 cost records + errors | Variable | ~50 KB |
| **TOTAL** | | | **~1.2 MB** |

**Conclusion**: Well within Firebase free tier (10GB storage, 1GB/day downloads)

---

## Cloud Functions Specification

### Function Deployment Configuration

**Runtime**: Node.js 18
**Region**: us-central1 (lowest latency for East Coast event)
**Memory**: 256MB (default), 512MB for OpenAI-heavy functions
**Timeout**: 60s (default), 300s for match generation
**Concurrency**: 80 (Cloud Functions v2 default)

### Function List

| Function Name | Trigger | Purpose | Timeout |
|---------------|---------|---------|---------|
| createAgent | HTTPS callable | Create and validate agent profile | 10s |
| moderateAgentContent | onCreate /agents/{id} | Content moderation check | 10s |
| startSimulation | HTTPS callable (admin) | Initialize simulation | 10s |
| runSimulationRound | HTTPS callable or Pub/Sub scheduled | Execute one round of agent interactions | 120s |
| pauseSimulation | HTTPS callable (admin) | Pause running simulation | 5s |
| stopSimulation | HTTPS callable (admin) | Stop and complete simulation | 5s |
| generateMatches | HTTPS callable (admin) | Analyze interactions and form dining groups | 300s |
| updateRSVP | HTTPS callable | User confirms or declines match | 5s |
| trackCost | onCreate /interactions/{simId}/{id} | Update cost monitoring | 5s |
| sendNotifications | onCreate /matchResults/{simId}/userMatches/{userId} | Send match result notifications | 10s |

---

### Function 1: createAgent

**Type**: HTTPS Callable
**Purpose**: Validate and create agent profile with moderation

**Input**:
```typescript
interface CreateAgentInput {
  name: string; // 2-50 chars
  bio: string; // 50-300 chars
  interests: string[]; // 3-10 items
  values: {
    introvertExtrovert: number; // 0-100
    professionalCasual: number;
    listenerSharer: number;
    depthBreadth: number;
    collaborativeIndependent: number;
  };
  socialGoals: string; // 20-200 chars
}
```

**Output**:
```typescript
interface CreateAgentOutput {
  success: boolean;
  agentId?: string;
  error?: string;
}
```

**Logic**:
1. Verify user is authenticated (Firebase Auth context)
2. Validate input fields (length, required fields, value ranges)
3. Check if user already has an active agent (one per user limit)
4. Generate agentId (Firebase push key)
5. Create agent document at `/agents/{agentId}` with status='pending'
6. Update user document at `/users/{userId}` with agentId reference
7. Return agentId to client
8. (Async) moderateAgentContent function triggers on agent creation

**Error Handling**:
- Invalid input → 400 Bad Request with validation errors
- User already has agent → 409 Conflict
- Database write failure → 500 Internal Server Error, log to /monitoring/errors

---

### Function 2: moderateAgentContent

**Type**: Database Trigger (onCreate /agents/{agentId})
**Purpose**: Check agent profile for offensive/inappropriate content

**Logic**:
1. Read newly created agent document
2. Concatenate name, bio, interests, socialGoals into single string
3. Call OpenAI Moderation API: `POST https://api.openai.com/v1/moderations`
4. Parse response for flagged categories (hate, harassment, violence, sexual, etc.)
5. If flagged:
   - Update agent status to 'flagged'
   - Add moderationFlags array with flagged categories
   - Write to /monitoring/errors for admin review
6. If clean:
   - Update agent status to 'active'
7. Write moderation result to agent document

**Fallback**: If Moderation API fails, default to 'active' (don't block users on API error)

**Cost**: Moderation API is free from OpenAI

---

### Function 3: startSimulation

**Type**: HTTPS Callable (admin only)
**Purpose**: Initialize simulation with participating agents

**Input**:
```typescript
interface StartSimulationInput {
  eventId: string; // e.g., 'ai-week-oct-2025'
  maxRounds: number; // default 10
  roundInterval: number; // seconds, default 30
  config: {
    openAIModel: string; // 'gpt-4-turbo-preview' or 'gpt-3.5-turbo'
    maxCostPerRound: number; // dollar limit
  };
}
```

**Output**:
```typescript
interface StartSimulationOutput {
  success: boolean;
  simulationId?: string;
  participatingAgents?: number;
  error?: string;
}
```

**Logic**:
1. Verify user is admin (check `users/{userId}/isAdmin`)
2. Query all agents with status='active'
3. Create simulation document at `/simulations/{simulationId}` with status='pending'
4. Set participatingAgentIds to list of active agent IDs
5. Update status to 'running'
6. Call runSimulationRound for round 0
7. Return simulationId

---

### Function 4: runSimulationRound

**Type**: HTTPS Callable or Pub/Sub Scheduled
**Purpose**: Execute one round of agent interactions

**Input**:
```typescript
interface RunSimulationRoundInput {
  simulationId: string;
}
```

**Logic**:
```typescript
async function runSimulationRound(simulationId: string) {
  // 1. Read simulation document
  const simulation = await db.ref(`/simulations/${simulationId}`).once('value');
  if (simulation.val().status !== 'running') {
    throw new Error('Simulation not running');
  }

  const currentRound = simulation.val().currentRound;
  const participatingAgentIds = simulation.val().participatingAgentIds;

  // 2. Shuffle agent order for fairness
  const shuffledAgents = shuffle(participatingAgentIds);

  // 3. For each agent, execute perception-reasoning-action
  for (const agentId of shuffledAgents) {
    try {
      // 3a. Read agent profile
      const agent = await db.ref(`/agents/${agentId}`).once('value').then(s => s.val());

      // 3b. Read other agents in simulation (sample if too many)
      const otherAgents = participatingAgentIds.filter(id => id !== agentId);
      const perceivedAgents = sampleAgents(otherAgents, 10); // limit to 10 for token efficiency
      const perceivedProfiles = await Promise.all(
        perceivedAgents.map(id => db.ref(`/agents/${id}`).once('value').then(s => s.val()))
      );

      // 3c. Read recent interactions for context
      const recentInteractions = await db.ref(`/interactions/${simulationId}`)
        .orderByChild('agentId').equalTo(agentId)
        .limitToLast(3)
        .once('value').then(s => s.val() || {});

      // 3d. Call OpenAI API for reasoning
      const openAIResponse = await callOpenAIForAgentReasoning({
        agent,
        perceivedAgents: perceivedProfiles,
        recentInteractions: Object.values(recentInteractions),
        round: currentRound
      });

      // 3e. Parse response
      const { perception, reasoning, action, actionDetails } = parseOpenAIResponse(openAIResponse);

      // 3f. Write interaction to database
      const interactionId = db.ref(`/interactions/${simulationId}`).push().key;
      await db.ref(`/interactions/${simulationId}/${interactionId}`).set({
        interactionId,
        simulationId,
        round: currentRound,
        timestamp: Date.now(),
        agentId,
        agentName: agent.name,
        targetAgentIds: actionDetails.targets || [],
        perception,
        reasoning,
        action,
        actionDetails,
        openAICost: estimateCost(openAIResponse.usage),
        tokens: openAIResponse.usage
      });

    } catch (error) {
      // Log error but continue with other agents
      console.error(`Error processing agent ${agentId}:`, error);
      await logError('simulation', 'agent-processing-error', error, { agentId, round: currentRound });
    }
  }

  // 4. Update simulation round counter
  await db.ref(`/simulations/${simulationId}`).update({
    currentRound: currentRound + 1,
    updatedAt: Date.now()
  });

  // 5. Check if simulation should continue
  if (currentRound + 1 >= simulation.val().maxRounds) {
    await db.ref(`/simulations/${simulationId}`).update({
      status: 'completed',
      endTime: Date.now()
    });
  } else {
    // Schedule next round (if using Pub/Sub, publish message with delay)
    // For MVP, admin manually triggers each round via dashboard
  }
}
```

**Performance**: 100 agents × 3 seconds per OpenAI call = ~5 minutes per round (parallel processing needed)

**Optimization**: Process agents in batches of 10 concurrently to reduce round time to ~30 seconds

---

### Function 5: generateMatches

**Type**: HTTPS Callable (admin only)
**Purpose**: Analyze interactions and form dining groups

**Input**:
```typescript
interface GenerateMatchesInput {
  simulationId: string;
  targetGroupSize: number; // default 5 (range 4-6)
}
```

**Output**:
```typescript
interface GenerateMatchesOutput {
  success: boolean;
  groupsCreated?: number;
  totalMatched?: number;
  error?: string;
}
```

**Logic**:
```typescript
async function generateMatches(simulationId: string, targetGroupSize: number = 5) {
  // 1. Read all interactions for this simulation
  const interactions = await db.ref(`/interactions/${simulationId}`).once('value').then(s => s.val());
  const interactionList = Object.values(interactions);

  // 2. Build compatibility matrix
  const compatibilityMatrix = buildCompatibilityMatrix(interactionList);
  // Returns Map<agentPair, {score: number, evidence: Interaction[]}>

  // 3. Run clustering algorithm to form groups
  const groups = formGroups(compatibilityMatrix, targetGroupSize);
  // Returns Group[] where Group = { memberAgentIds, avgCompatibility, evidenceInteractionIds }

  // 4. For each group, generate reasoning explanation
  for (const group of groups) {
    const reasoning = await generateGroupReasoning(group, interactions);
    group.reasoning = reasoning;
  }

  // 5. Write groups to database
  const groupWrites = [];
  for (const group of groups) {
    const groupId = db.ref(`/matchResults/${simulationId}/groups`).push().key;
    groupWrites.push(
      db.ref(`/matchResults/${simulationId}/groups/${groupId}`).set({
        groupId,
        simulationId,
        memberAgentIds: group.memberAgentIds,
        memberUserIds: await getUsersForAgents(group.memberAgentIds),
        compatibilityScore: group.avgCompatibility,
        reasoning: group.reasoning,
        evidenceInteractionIds: group.evidenceInteractionIds,
        createdAt: Date.now()
      })
    );
  }
  await Promise.all(groupWrites);

  // 6. Create user-specific match documents
  // (onCreate trigger will handle notifications)

  // 7. Update metadata
  await db.ref(`/matchResults/${simulationId}/metadata`).set({
    generatedAt: Date.now(),
    generatedBy: 'system',
    totalGroups: groups.length,
    totalMatched: groups.reduce((sum, g) => sum + g.memberAgentIds.length, 0),
    algorithm: 'compatibility-clustering-v1',
    status: 'published'
  });

  return { success: true, groupsCreated: groups.length, totalMatched: /* ... */ };
}
```

**Helper: buildCompatibilityMatrix**:
```typescript
function buildCompatibilityMatrix(interactions: Interaction[]): Map<string, CompatibilityScore> {
  const matrix = new Map<string, CompatibilityScore>();

  for (const interaction of interactions) {
    const { agentId, targetAgentIds, reasoning, action } = interaction;

    for (const targetId of targetAgentIds) {
      const pairKey = [agentId, targetId].sort().join('_'); // symmetric key

      if (!matrix.has(pairKey)) {
        matrix.set(pairKey, { score: 0, evidence: [] });
      }

      const pair = matrix.get(pairKey);

      // Scoring logic
      if (action === 'engage' || action === 'group-form') {
        pair.score += 20; // strong positive signal
      } else if (action === 'approach') {
        pair.score += 10; // moderate positive
      }

      // Sentiment analysis on reasoning (optional: use OpenAI or keyword matching)
      if (reasoning.includes('strong alignment') || reasoning.includes('high compatibility')) {
        pair.score += 15;
      }

      pair.evidence.push(interaction);
    }
  }

  return matrix;
}
```

**Helper: formGroups** (Clustering Algorithm):
```typescript
function formGroups(compatibilityMatrix: Map<string, CompatibilityScore>, targetSize: number): Group[] {
  // Algorithm: Greedy clustering with compatibility optimization
  // 1. Create graph where nodes=agents, edges=compatibility scores
  // 2. Find high-compatibility clusters using community detection (Louvain or similar)
  // 3. Split/merge clusters to reach target group sizes (4-6)
  // 4. Optimize group assignments to maximize internal compatibility

  // Simplified implementation for MVP:
  // - Sort agent pairs by compatibility score
  // - Greedily assign agents to groups, maximizing avg compatibility
  // - Ensure balanced group sizes

  // Pseudocode:
  const agents = getUniqueAgents(compatibilityMatrix);
  const groups: Group[] = [];
  const assigned = new Set<string>();

  while (assigned.size < agents.length) {
    const group: string[] = [];

    // Find best seed agent (highest total compatibility with unassigned agents)
    const seedAgent = findBestSeedAgent(agents, assigned, compatibilityMatrix);
    group.push(seedAgent);
    assigned.add(seedAgent);

    // Add agents to group until target size reached
    while (group.length < targetSize && assigned.size < agents.length) {
      const bestCandidate = findBestCandidateForGroup(group, agents, assigned, compatibilityMatrix);
      if (bestCandidate) {
        group.push(bestCandidate);
        assigned.add(bestCandidate);
      } else {
        break; // no good candidates remaining
      }
    }

    groups.push({
      memberAgentIds: group,
      avgCompatibility: calculateAvgCompatibility(group, compatibilityMatrix),
      evidenceInteractionIds: getEvidenceForGroup(group, compatibilityMatrix)
    });
  }

  return groups;
}
```

---

### Function 6: trackCost

**Type**: Database Trigger (onCreate /interactions/{simulationId}/{interactionId})
**Purpose**: Update cost monitoring in real-time

**Logic**:
```typescript
export const trackCost = functions.database.ref('/interactions/{simulationId}/{interactionId}')
  .onCreate(async (snapshot, context) => {
    const interaction = snapshot.val();
    const { simulationId } = context.params;
    const { openAICost } = interaction;

    // Update simulation-specific costs
    const costRef = db.ref(`/monitoring/costs/${simulationId}`);
    await costRef.transaction((current) => {
      if (!current) {
        return {
          totalCost: openAICost,
          openAICost: openAICost,
          firebaseCost: 0,
          costByRound: { [interaction.round]: openAICost },
          updatedAt: Date.now()
        };
      }

      current.totalCost += openAICost;
      current.openAICost += openAICost;
      current.costByRound[interaction.round] = (current.costByRound[interaction.round] || 0) + openAICost;
      current.updatedAt = Date.now();
      return current;
    });

    // Update overall budget tracking
    const overallRef = db.ref('/monitoring/costs/overall');
    await overallRef.transaction((current) => {
      if (!current) {
        return {
          totalBudget: 15000,
          spentToDate: openAICost,
          projectedTotal: openAICost,
          lastUpdated: Date.now()
        };
      }

      current.spentToDate += openAICost;
      current.lastUpdated = Date.now();
      return current;
    });

    // Check budget alerts (80% and 95% thresholds)
    const overall = await overallRef.once('value').then(s => s.val());
    if (overall.spentToDate > overall.totalBudget * 0.95) {
      await logError('monitoring', 'budget-critical', new Error('95% budget exceeded'), { spentToDate: overall.spentToDate });
    } else if (overall.spentToDate > overall.totalBudget * 0.8) {
      await logError('monitoring', 'budget-warning', new Error('80% budget exceeded'), { spentToDate: overall.spentToDate });
    }
  });
```

---

## OpenAI Integration

### Prompt Engineering for Agent Reasoning

**System Prompt Template**:
```
You are an AI agent representing a person at a networking event. Your goal is to observe other attendees, reason about compatibility, and decide who to approach for meaningful connections.

You will be given:
1. Your profile (identity, interests, values, social goals)
2. Profiles of other agents in the simulation
3. Your recent interactions (if any)

Your task:
1. PERCEIVE: Observe and summarize the other agents
2. REASON: Analyze compatibility based on shared interests, complementary values, and alignment with your social goals
3. ACT: Decide on an action (approach, engage, group-form, wait)

Respond in this JSON format:
{
  "perception": "Brief summary of what you observed about other agents",
  "reasoning": "Your analysis of compatibility and why certain agents interest you",
  "action": "approach|engage|group-form|wait",
  "actionDetails": {
    "targets": ["agentId1", "agentId2"], // agents you want to interact with
    "rationale": "Why you chose this action and these targets"
  }
}
```

**User Prompt Template**:
```
YOUR PROFILE:
Name: {{agent.name}}
Bio: {{agent.bio}}
Interests: {{agent.interests.join(', ')}}
Values: Introvert/Extrovert={{agent.values.introvertExtrovert}}, Professional/Casual={{agent.values.professionalCasual}}, ...
Social Goals: {{agent.socialGoals}}

OTHER AGENTS IN SIMULATION:
{{#each perceivedAgents}}
- Agent ID: {{this.agentId}}, Name: {{this.name}}, Bio: {{this.bio}}, Interests: {{this.interests.join(', ')}}
{{/each}}

YOUR RECENT INTERACTIONS:
{{#each recentInteractions}}
- Round {{this.round}}: You {{this.action}} {{this.targetAgentIds.join(', ')}}. Reasoning: "{{this.reasoning}}"
{{/each}}

CURRENT ROUND: {{round}}

Now, perceive the other agents, reason about compatibility, and decide your action for this round.
```

**Example OpenAI Request**:
```typescript
const completion = await openai.chat.completions.create({
  model: 'gpt-4-turbo-preview',
  messages: [
    { role: 'system', content: systemPrompt },
    { role: 'user', content: userPrompt }
  ],
  response_format: { type: 'json_object' },
  temperature: 0.7, // balanced creativity and consistency
  max_tokens: 500, // limit cost
  user: agentId // for OpenAI abuse monitoring
});

const response = JSON.parse(completion.choices[0].message.content);
```

### Cost Estimation

**Pricing (as of 2025)**:
- GPT-4 Turbo: $0.01/1K prompt tokens, $0.03/1K completion tokens
- GPT-3.5 Turbo: $0.0005/1K prompt tokens, $0.0015/1K completion tokens

**Token Estimates per Interaction**:
- System prompt: ~200 tokens
- User prompt (agent profile + 10 other agents + 3 recent interactions): ~800 tokens
- **Total Prompt**: ~1,000 tokens
- Completion (JSON response): ~200 tokens

**Cost per Interaction**:
- GPT-4 Turbo: (1000 × $0.01/1K) + (200 × $0.03/1K) = $0.016
- GPT-3.5 Turbo: (1000 × $0.0005/1K) + (200 × $0.0015/1K) = $0.0008

**Cost for Full Event (100 agents, 10 rounds)**:
- Total interactions: 100 agents × 10 rounds = 1,000 interactions
- GPT-4 Turbo: 1,000 × $0.016 = **$16** (exceeds budget slightly)
- GPT-3.5 Turbo: 1,000 × $0.0008 = **$0.80** (well within budget)

**Recommendation**: Use **GPT-3.5 Turbo** for MVP to stay within budget; upgrade to GPT-4 Turbo for higher-quality reasoning if budget allows

### Error Handling & Retries

**Common Errors**:
1. **Rate Limit (429)**: Exponential backoff, retry up to 3 times
2. **Timeout (504)**: Reduce max_tokens, retry once
3. **Content Filter (400)**: Log error, skip agent for this round
4. **Invalid JSON Response**: Retry once with stricter prompt

**Retry Logic**:
```typescript
async function callOpenAIWithRetry(prompt: string, maxRetries: number = 3): Promise<any> {
  let lastError;

  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      const response = await openai.chat.completions.create({ /* ... */ });
      return JSON.parse(response.choices[0].message.content);
    } catch (error) {
      lastError = error;

      if (error.status === 429) {
        // Rate limit: exponential backoff
        const delay = Math.pow(2, attempt) * 1000; // 1s, 2s, 4s
        await sleep(delay);
        continue;
      } else if (error.status === 504) {
        // Timeout: retry once
        if (attempt < 1) continue;
        else break;
      } else {
        // Other errors: don't retry
        break;
      }
    }
  }

  throw lastError;
}
```

---

## Frontend Architecture

### Technology Stack

**Core Framework**: Next.js 14 (App Router)
**UI Library**: React 18
**Language**: TypeScript
**Styling**: Tailwind CSS v3
**Components**: Headless UI (accessible primitives)
**State Management**: React Context + Custom Hooks
**Firebase SDK**: Firebase JS SDK v10 (modular)
**Visualization**: D3.js v7 or React-Force-Graph
**Forms**: React Hook Form
**Animations**: Framer Motion

### Folder Structure (Monorepo)

```
/agentic-nyc
├── /apps
│   └── /web                    # Next.js frontend
│       ├── /app                # App Router pages
│       │   ├── /welcome
│       │   ├── /onboarding
│       │   ├── /create-agent
│       │   ├── /dashboard
│       │   ├── /simulation
│       │   ├── /matches
│       │   └── /admin
│       ├── /components         # React components
│       │   ├── /ui             # Design system components (Button, Input, etc.)
│       │   ├── /features       # Feature-specific components
│       │   └── /layouts        # Layout components
│       ├── /hooks              # Custom React hooks
│       ├── /lib                # Utilities, Firebase config
│       ├── /styles             # Global CSS, Tailwind config
│       └── /public             # Static assets
│
├── /packages
│   ├── /shared                 # Shared TypeScript types
│   │   ├── /types              # Agent, Simulation, Match types
│   │   └── /utils              # Shared utilities
│   └── /functions              # Firebase Cloud Functions
│       ├── /src
│       │   ├── /agents         # Agent-related functions
│       │   ├── /simulation     # Simulation functions
│       │   ├── /matching       # Match generation functions
│       │   ├── /monitoring     # Cost tracking, errors
│       │   └── /utils          # OpenAI client, helpers
│       └── /tests              # Function unit tests
│
├── /firebase                   # Firebase config
│   ├── firebase.json
│   ├── .firebaserc
│   └── database.rules.json
│
├── package.json
├── turbo.json                  # Turborepo config
└── README.md
```

### Key Frontend Components

**1. FirebaseProvider** (Context):
```typescript
// /apps/web/lib/firebase/FirebaseProvider.tsx
import { createContext, useContext, useEffect, useState } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, onAuthStateChanged, User } from 'firebase/auth';
import { getDatabase } from 'firebase/database';

const FirebaseContext = createContext<FirebaseContextType | null>(null);

export function FirebaseProvider({ children }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);

    const unsubscribe = onAuthStateChanged(auth, (user) => {
      setUser(user);
      setLoading(false);
    });

    return unsubscribe;
  }, []);

  return (
    <FirebaseContext.Provider value={{ user, loading, auth, database }}>
      {children}
    </FirebaseContext.Provider>
  );
}

export const useFirebase = () => useContext(FirebaseContext);
```

**2. useSimulation Hook**:
```typescript
// /apps/web/hooks/useSimulation.ts
import { useEffect, useState } from 'react';
import { ref, onValue } from 'firebase/database';
import { useFirebase } from '@/lib/firebase';

export function useSimulation(simulationId: string) {
  const { database } = useFirebase();
  const [simulation, setSimulation] = useState(null);
  const [interactions, setInteractions] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const simRef = ref(database, `/simulations/${simulationId}`);
    const interactionsRef = ref(database, `/interactions/${simulationId}`);

    const unsubSim = onValue(simRef, (snapshot) => {
      setSimulation(snapshot.val());
    });

    const unsubInteractions = onValue(interactionsRef, (snapshot) => {
      const data = snapshot.val();
      const interactionList = data ? Object.values(data) : [];
      setInteractions(interactionList);
      setLoading(false);
    });

    return () => {
      unsubSim();
      unsubInteractions();
    };
  }, [simulationId, database]);

  return { simulation, interactions, loading };
}
```

**3. NetworkGraph Component**:
```typescript
// /apps/web/components/features/simulation/NetworkGraph.tsx
import { useEffect, useRef } from 'react';
import * as d3 from 'd3';

interface NetworkGraphProps {
  agents: Agent[];
  interactions: Interaction[];
  onNodeClick: (agentId: string) => void;
}

export function NetworkGraph({ agents, interactions, onNodeClick }: NetworkGraphProps) {
  const svgRef = useRef<SVGSVGElement>(null);

  useEffect(() => {
    if (!svgRef.current) return;

    // D3 force simulation setup
    const nodes = agents.map(a => ({ id: a.agentId, name: a.name, ...a }));
    const links = buildLinksFromInteractions(interactions);

    const simulation = d3.forceSimulation(nodes)
      .force('link', d3.forceLink(links).id(d => d.id).distance(100))
      .force('charge', d3.forceManyBody().strength(-300))
      .force('center', d3.forceCenter(width / 2, height / 2));

    // Render nodes and edges with D3
    // ... (full D3 implementation)

  }, [agents, interactions]);

  return <svg ref={svgRef} className="w-full h-full" />;
}
```

---

## Real-Time Data Flow

### Firebase Realtime Database Listeners

**Frontend subscribes to specific paths**:
```typescript
// Subscribe to simulation status
onValue(ref(db, `/simulations/${simulationId}`), (snapshot) => {
  updateSimulationStatus(snapshot.val());
});

// Subscribe to new interactions
onValue(ref(db, `/interactions/${simulationId}`), (snapshot) => {
  const interactions = snapshot.val();
  updateActivityFeed(Object.values(interactions));
});

// Subscribe to match results
onValue(ref(db, `/matchResults/${simulationId}/userMatches/${userId}`), (snapshot) => {
  showMatchResults(snapshot.val());
});
```

**Latency Optimization**:
- Use `.limitToLast(N)` to avoid loading entire interaction history
- Use indexes for efficient queries
- WebSocket connection maintained by Firebase SDK

**Example: Real-Time Activity Feed Update**:
```
Cloud Function writes interaction → Firebase Realtime DB
                                          ↓
                                    WebSocket push
                                          ↓
                                   Frontend listener
                                          ↓
                              React state update (setInteractions)
                                          ↓
                                  Component re-render
                                          ↓
                           New item appears in Activity Feed (<1s)
```

---

## Security & Privacy

### Authentication & Authorization

**User Authentication**:
- Firebase Auth with Google Sign-In provider
- ID tokens verified on cloud function calls
- Session cookies for SSR (optional)

**Role-Based Access Control (RBAC)**:
```typescript
// Admin check in cloud function
const isAdmin = (await admin.database().ref(`/users/${userId}/isAdmin`).once('value')).val();
if (!isAdmin) {
  throw new functions.https.HttpsError('permission-denied', 'Admin access required');
}
```

**Database Security Rules** (see Database Schema section)

### Data Privacy

**PII Minimization**:
- Collect only: email (from Google), display name, profile photo URL
- Agent profiles: bio and goals are user-controlled, no sensitive data required
- No phone numbers, addresses, or payment info

**User Consent**:
- Onboarding screen explains simulation participation and data usage
- Users can opt out of supper club without losing agent/simulation access

**Data Retention**:
- Agent profiles: Deleted 30 days post-event (configurable)
- Interaction logs: Archived for research (anonymized), deleted after 90 days
- Match results: Available for 30 days, then deleted

**GDPR Compliance (if applicable)**:
- Data export: Users can request JSON export of their data
- Data deletion: Users can request full account deletion
- Privacy policy: Link in footer explaining data usage

### Content Moderation

**Automated Moderation**:
- OpenAI Moderation API checks agent profiles for offensive content
- Flagged profiles marked in database, admin review required

**Manual Review**:
- Admin dashboard shows flagged agents
- Admin can approve, edit, or delete flagged content

**Rate Limiting**:
- Users limited to 1 agent per account
- Cloud functions rate-limited per user (Firebase built-in)

---

## Deployment Architecture

### Environments

| Environment | Purpose | Firebase Project | Vercel | Branch |
|-------------|---------|------------------|--------|--------|
| **Development** | Local dev | agentic-nyc-dev | N/A | feature/* |
| **Staging** | Testing, previews | agentic-nyc-staging | Preview deployments | develop |
| **Production** | Live event | agentic-nyc-prod | Production | main |

### CI/CD Pipeline (GitHub Actions)

**Workflow: Deploy Frontend**
```yaml
name: Deploy Frontend
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm install
      - run: npm run build
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

**Workflow: Deploy Cloud Functions**
```yaml
name: Deploy Cloud Functions
on:
  push:
    branches: [main, develop]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm install
      - run: npm run build:functions
      - name: Deploy to Firebase
        uses: w9jds/firebase-action@master
        with:
          args: deploy --only functions
        env:
          FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
          PROJECT_ID: ${{ secrets.FIREBASE_PROJECT_ID }}
```

### Rollback Strategy

**Frontend (Vercel)**:
- Vercel deployments are immutable
- Rollback via Vercel dashboard: Select previous deployment, promote to production

**Cloud Functions (Firebase)**:
- Firebase keeps previous versions
- Rollback: `firebase deploy --only functions --force` with previous source code

**Database Schema Changes**:
- Database changes are NOT easily reversible
- Use feature flags to disable new features without schema rollback
- Test schema migrations in staging first

---

## Scalability & Performance

### Performance Targets (from NFRs)

| Metric | Target | Strategy |
|--------|--------|----------|
| Concurrent users | 100+ | Firebase auto-scales, Vercel edge network |
| Agent creation time | <3s | Optimized database writes, async moderation |
| Simulation latency | <1s updates | Firebase Realtime DB WebSocket, efficient queries |
| Match generation | <5min for 100 agents | Parallel processing, optimized algorithm |
| Uptime | 99.5% during event | Firebase SLA 99.95%, Vercel 99.99% |

### Firebase Scalability

**Realtime Database Limits**:
- Connections: 100,000 simultaneous (free tier: 100)
- Storage: 10GB (free tier: 1GB)
- Bandwidth: 360GB/month download (free tier: 10GB)

**For 100 concurrent users**:
- Connections: ~100 (within free tier)
- Storage: ~1.2MB (well within limits)
- Bandwidth: Assume 10KB/user/update × 100 users × 10 rounds = ~10MB (within limits)

**Conclusion**: Free tier sufficient for MVP; upgrade to Blaze plan if scaling beyond 100 users

### Cloud Functions Scalability

**Concurrency**: 80 requests/instance (Cloud Functions v2)
**Instances**: Auto-scales up to 1,000 instances (configurable limit)

**For runSimulationRound** (100 agents):
- If processing 10 agents concurrently: 100 agents / 10 = 10 batches × 3s = 30s total
- Single function instance can handle this
- For larger events (500 agents): Auto-scales to multiple instances

### Frontend Performance

**Next.js Optimizations**:
- Server-side rendering for initial page load (faster FCP)
- Code splitting: Simulation page code not loaded until needed
- Image optimization: next/image with WebP
- Edge caching: Static assets cached at CDN edge

**React Performance**:
- React.memo for expensive components (NetworkGraph)
- useMemo/useCallback to prevent unnecessary re-renders
- Virtualized lists for long activity feeds (react-window)

### Database Query Optimization

**Indexes** (see Database Schema section):
- Index on `userId` for agent queries
- Index on `timestamp` for interaction queries
- Index on `round` for filtering interactions by round

**Query Limits**:
- Use `.limitToLast(N)` to avoid loading entire datasets
- Example: Activity feed only loads last 50 interactions, not all 1,200

---

## Monitoring & Observability

### Logging Strategy

**Structured Logging** (Cloud Functions):
```typescript
import { logger } from 'firebase-functions/v2';

logger.info('Agent created', {
  agentId,
  userId,
  timestamp: Date.now(),
  component: 'agent-creation'
});

logger.error('OpenAI API error', {
  error: error.message,
  agentId,
  round: currentRound,
  component: 'simulation'
});
```

**Log Aggregation**: Google Cloud Logging (built-in with Firebase)

### Error Tracking

**Tool**: Sentry (free tier: 5,000 events/month)

**Integration**:
```typescript
// Frontend
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1, // 10% of transactions
});

// Cloud Functions
import * as Sentry from '@sentry/node';

Sentry.init({ dsn: process.env.SENTRY_DSN });
```

**Error Context**:
- User ID, agent ID, simulation ID
- Browser/device info (frontend)
- Stack traces, breadcrumbs

### Cost Monitoring Dashboard (Admin UI)

**Real-Time Cost Display**:
```typescript
// /apps/web/app/admin/costs/page.tsx
export default function CostsPage() {
  const { costs } = useCosts(); // custom hook subscribing to /monitoring/costs

  return (
    <div>
      <Card>
        <h2>Budget Overview</h2>
        <Progress value={costs.spentToDate} max={costs.totalBudget} />
        <p>{costs.spentToDate} / {costs.totalBudget} USD</p>
      </Card>

      <Card>
        <h2>Cost Breakdown</h2>
        <Chart data={costs.costByRound} type="bar" />
      </Card>
    </div>
  );
}
```

**Alerts**:
- Firebase Cloud Messaging push notification to admin when 80% budget reached
- Email alert at 95% (using SendGrid or Firebase Extensions)

### Performance Monitoring

**Tool**: Firebase Performance Monitoring (free)

**Metrics**:
- Page load times (FCP, LCP, TTI)
- Network request latency
- Custom traces for critical operations (agent creation, simulation round)

**Custom Trace Example**:
```typescript
import { trace } from 'firebase/performance';

const t = trace(performance, 'agent-creation');
t.start();
await createAgentProfile(data);
t.stop();
```

---

## Development Workflow

### Local Development Setup

**Prerequisites**:
- Node.js 18+
- Firebase CLI (`npm install -g firebase-tools`)
- Git

**Steps**:
```bash
# 1. Clone repo
git clone https://github.com/your-org/agentic-nyc.git
cd agentic-nyc

# 2. Install dependencies
npm install

# 3. Firebase login
firebase login

# 4. Set Firebase project (dev environment)
firebase use agentic-nyc-dev

# 5. Start Firebase emulators (Realtime DB, Auth, Functions)
npm run firebase:emulators

# 6. Start Next.js dev server (separate terminal)
npm run dev

# 7. Open browser at http://localhost:3000
```

**Environment Variables**:
```bash
# /apps/web/.env.local
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_DATABASE_URL=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...

# /packages/functions/.env
OPENAI_API_KEY=sk-...
SENTRY_DSN=https://...
```

### Testing Strategy

**Unit Tests** (Jest):
- Backend: Test OpenAI prompt generation, compatibility scoring, group formation
- Frontend: Test component logic, custom hooks

**Integration Tests** (Firebase Emulator Suite):
- Test cloud functions with local database
- Verify security rules
- Example:
```typescript
import { initializeTestApp, clearFirestoreData } from '@firebase/rules-unit-testing';

test('createAgent function creates agent document', async () => {
  const testApp = initializeTestApp({ projectId: 'test', auth: { uid: 'user1' } });
  const functions = testApp.functions();

  const result = await functions.httpsCallable('createAgent')({ name: 'Test', bio: '...' });

  expect(result.data.success).toBe(true);
  // Verify agent exists in database
});
```

**E2E Tests** (Playwright):
- Test critical user flows in staging environment
- Example: Sign in → Create agent → View simulation → See match results

**Load Testing** (Artillery):
```yaml
# artillery-load-test.yml
config:
  target: https://agentic-nyc-staging.vercel.app
  phases:
    - duration: 60
      arrivalRate: 10 # 10 users/second
scenarios:
  - name: Create agent
    flow:
      - post:
          url: /api/create-agent
          json:
            name: "LoadTest"
            bio: "Test bio..."
```

Run: `artillery run artillery-load-test.yml`

### Code Quality Tools

**Linting**: ESLint with TypeScript plugin
**Formatting**: Prettier
**Type Checking**: TypeScript strict mode
**Pre-commit Hooks**: Husky + lint-staged

```json
// package.json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

---

## Deployment Checklist (Pre-Event)

**2 Weeks Before Event (Sept 24)**:
- [ ] Complete all Epic 1-4 stories
- [ ] Deploy to staging environment
- [ ] Run E2E tests on staging
- [ ] Conduct load testing (simulate 100 users)
- [ ] Review and approve all admin dashboard features

**1 Week Before Event (Oct 1)**:
- [ ] Deploy to production environment
- [ ] Verify Firebase security rules in production
- [ ] Test Google Sign-In in production
- [ ] Verify OpenAI API key and rate limits
- [ ] Set up cost monitoring alerts
- [ ] Train event organizers on admin dashboard

**3 Days Before Event (Oct 5)**:
- [ ] Final staging → production deployment
- [ ] Smoke test all critical user flows in production
- [ ] Verify Sentry error tracking is active
- [ ] Confirm Firebase uptime SLA
- [ ] Prepare incident response plan

**Day of Event (Oct 8)**:
- [ ] Monitor system health dashboard starting 5:00 PM
- [ ] Verify database connections and authentication
- [ ] Test admin controls (start simulation, generate matches)
- [ ] Have emergency rollback procedure documented
- [ ] On-call engineer available during event (6:00-9:00 PM)

---

**End of Technical Architecture Document**

*This document provides the complete technical blueprint for implementing the Agentic NYC: Build-Then-Dine platform. For user experience and visual design details, refer to the UX/UI Architecture Document.*
