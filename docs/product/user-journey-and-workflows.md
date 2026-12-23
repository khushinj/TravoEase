
# TravoEase: MVP User Journey and Core Workflows

## 1. Objective

Define the primary user journey and core workflows of TravoEase to establish how users interact with the MVP and how the system processes their requests.

The document describes the interaction between the user interface, Front Agent, specialised agents and supporting application services.

## 2. Primary User Scenario

A traveller wants to plan a five-day trip to Goa with a budget of ₹25,000.

The traveller wants:
- A practical day-wise itinerary.
- Estimated trip expenses.
- Relevant local recommendations.
- Weather and safety information.
- A way to save and manage the trip.

TravoEase should coordinate the relevant agents and present the results in one connected workspace.

## 3. Primary User Journey

### Step 1: Open TravoEase

The user opens the TravoEase application and accesses the trip-planning interface.

### Step 2: Enter Trip Details

The user provides:
- Destination.
- Travel start and end dates.
- Total budget.
- Number of travellers, if required.
- Travel interests and preferences.

### Step 3: Submit Planning Request

The user submits the trip details.

The Front Agent receives the request and identifies the tasks required to prepare the trip plan.

### Step 4: Agent Coordination

The Front Agent delegates tasks to specialised agents.

| Agent | Responsibility |
|---|---|
| Front Agent | Coordinates the request and combines results. |
| Trip Planner Agent | Generates itinerary suggestions. |
| Budget Agent | Estimates expected trip expenses. |
| Local Discovery Agent | Retrieves relevant local recommendations. |
| Safety Agent | Retrieves relevant weather and safety information where available. |

### Step 5: Retrieve and Process Information

Specialised agents retrieve available information and prepare their respective results.

The system should retain relevant source information and timestamps where available.

### Step 6: Present Trip Plan

The Front Agent combines the results and presents a connected trip workspace containing:

- Suggested itinerary.
- Estimated budget breakdown.
- Local recommendations.
- Relevant weather and safety information.
- Available source and verification details.

### Step 7: User Review and Approval

The user reviews the generated suggestions.

The user can decide which recommendations to accept and whether to make changes.

Important external actions must require the appropriate user approval.

### Step 8: Save Trip

The user saves the trip.

Essential trip information is stored so it can be accessed later.

### Step 9: Manage Expenses

The user records actual expenses.

The application calculates:
- Total expenses.
- Remaining budget.
- Spending against the estimated budget.

AI-generated estimates remain separate from actual recorded expenses.

### Step 10: Access Saved Information Offline

The user can access essential saved trip information without continuous internet connectivity.

Information that has not been saved or synchronised may not be available offline.

## 4. Core System Workflows

### 4.1 Trip Creation Workflow

1. User enters trip details.
2. Frontend validates required inputs.
3. Trip details are submitted to the backend.
4. Backend processes and stores the trip information.
5. The user receives confirmation that the trip has been created.

### 4.2 AI Itinerary Generation Workflow

1. User submits a trip-planning request.
2. Front Agent receives the request.
3. Front Agent delegates itinerary generation to the Trip Planner Agent.
4. Trip Planner Agent retrieves or uses available travel information.
5. Agent generates itinerary suggestions.
6. Results are returned to the Front Agent.
7. Front Agent presents the suggestions to the user.

### 4.3 Budget Estimation Workflow

1. Front Agent sends relevant trip details to the Budget Agent.
2. Budget Agent estimates expected expenses using available information.
3. Estimated costs are returned with relevant assumptions and sources where available.
4. Front Agent presents the estimated budget.
5. User reviews the estimate.

Actual expense totals and remaining budget are calculated by application logic rather than relying on LLM arithmetic.

### 4.4 Local Discovery Workflow

1. Front Agent sends destination and user preferences to the Local Discovery Agent.
2. Agent retrieves relevant places and experiences.
3. Available source information is retained.
4. Recommendations are returned to the Front Agent.
5. User reviews the recommendations.

### 4.5 Weather and Safety Information Workflow

1. Front Agent requests relevant information from the Safety Agent.
2. Safety Agent retrieves available weather and safety information.
3. Sources and last-checked timestamps are retained where available.
4. Information is presented with appropriate limitations.
5. User evaluates the information before making travel decisions.

### 4.6 Expense Tracking Workflow

1. User records an expense.
2. Application validates the expense details.
3. Expense is associated with the relevant trip.
4. Application updates total spending.
5. Application calculates the remaining budget.
6. Updated expense information is displayed.

### 4.7 Offline Access Workflow

1. User saves a trip.
2. Essential trip information is stored locally.
3. User can reopen saved information without an active internet connection.
4. Features requiring external information retrieval remain unavailable until connectivity returns.

## 5. User Interface Requirements

The MVP should provide the following main screens or interface sections:

| Screen / Section | Purpose |
|---|---|
| Home / Landing | Introduce TravoEase and provide access to trip planning. |
| Trip Creation | Collect destination, dates, budget and preferences. |
| Trip Workspace | Display itinerary, budget and recommendations. |
| Expense Tracker | Record and review actual trip expenses. |
| Information Details | Display available sources, timestamps and verification status. |

The interface should remain simple and make important trip information easy to access.

## 6. Error and Exception Handling

The system should handle common failures without presenting incomplete results as reliable information.

| Scenario | Expected Behaviour |
|---|---|
| Missing trip details | Ask the user to provide required information. |
| Agent unavailable | Inform the user that the requested information could not be retrieved. |
| External service failure | Display an appropriate error and allow retry where possible. |
| Incomplete information | Clearly identify missing information. |
| Outdated information | Display available last-checked details. |
| Internet unavailable | Provide access to saved offline information. |
| Budget estimate unavailable | Inform the user instead of inventing an estimate. |

## 7. User Control and Information Transparency

- Users should be able to review AI-generated recommendations.
- Important external actions should require appropriate approval.
- AI-generated suggestions should be distinguishable from retrieved information.
- Available sources and timestamps should be displayed.
- Estimated expenses should be distinguishable from actual recorded expenses.
- The system should not guarantee the accuracy of external travel information.

## 8. MVP Workflow Boundaries

The initial MVP focuses on:

- Creating a trip.
- Generating itinerary suggestions.
- Coordinating specialised agents.
- Estimating trip expenses.
- Discovering local recommendations.
- Retrieving relevant weather and safety information.
- Recording actual expenses.
- Saving essential trip information for offline access.

Complete booking, payment processing and real-time collaborative planning are outside the initial MVP scope.

## 9. Acceptance Criteria

The user journey and core workflows are considered defined when:

- The primary user scenario is documented.
- The complete user journey is described.
- Each specialised agent's responsibility is defined.
- Core system workflows are documented.
- Main interface requirements are identified.
- Common error scenarios are covered.
- User approval and information transparency requirements are documented.
- Workflow boundaries match the approved MVP scope.

## 10. Dependencies and References

- `docs/product/user-personas.md`
- `docs/product/product-vision.md`
- `docs/product/differentiation.md`
- `docs/product/mvp-scope.md`
- `docs/research/research-findings.md`
- Official Open Agentic Web repository: https://github.com/cognizant-ai-labs/agentic-web

## 11. Conclusion

The TravoEase user journey connects trip creation, AI-powered planning, specialised agent coordination, budget management and local discovery into one experience.

These workflows establish the expected interaction between users and the system and provide a foundation for subsequent architecture, UI/UX design and implementation.
