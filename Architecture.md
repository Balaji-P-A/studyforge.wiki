🔙 [[Home]]

---

# Architecture

## High-Level Design

User → Frontend → Backend → Worker → AI → Database → UI

## Flow

1. Upload file
2. Store file
3. Extract text
4. Send to AI
5. Save results
6. Display results

## Components

- API server
- Worker queue
- AI services
- Storage system