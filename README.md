# Generative AI Interactive Scenario Builder

### AI-Powered Dynamic Storytelling, Branching Decision Simulations & Interactive Experiences

<p align="center">

  **An intelligent scenario simulation platform powered by Google Gemini AI, FastAPI, React, and SQLite.**

  Transform simple ideas into interactive, decision-driven experiences where every choice shapes the story, influences future events, and determines the final outcome.

</p>

---

## Project Overview

The **Generative AI Interactive Scenario Builder** is an AI-powered web application that dynamically generates interactive scenarios and branching narratives based on user-defined topics, interests, and prompts.

Unlike traditional storytelling applications, where users follow a predefined sequence of events, this platform creates adaptive experiences in which every user decision influences what happens next.

Using Google's Gemini API, the application generates contextual scenes, meaningful decision options, dynamic consequences, and personalized endings.

Users can explore different paths, experiment with alternative decisions, evaluate their choices, and understand how their decisions influence the final outcome.

The platform combines Generative AI, interactive storytelling, decision simulation, persistent data storage, and real-time web experiences into one integrated application.

### Core Concept

1. A user creates a scenario by entering a topic or selecting a predefined template.
2. Gemini AI generates an initial scenario with a description, opening scene, and decision options.
3. The user selects one of the available choices.
4. The AI analyzes the selected decision, previous context, and accumulated score.
5. A new scene is generated dynamically based on the user's decision.
6. The process continues until the simulation reaches an ending.
7. The application generates a final outcome, score, and performance summary.
8. The complete decision history and branching path are saved in the database.

**The central idea is simple: Every decision matters, and every decision can create a different future.**

---

## Key Features

### 1. AI-Powered Scenario Generation

Generate unique scenarios using Google Gemini AI.

- Create scenarios using custom text prompts.
- Generate contextual story descriptions.
- Support multiple scenario categories.
- Generate opening scenes automatically.
- Create meaningful decision-making opportunities.
- Generate structured JSON responses.
- Adapt generated content to the selected scenario.

### 2. Interactive Decision Engine

Experience dynamic storytelling through user-controlled decisions.

- Display 2–3 decision options for each scene.
- Select choices to determine the next event.
- Generate consequences based on user decisions.
- Maintain previous decision context.
- Support multiple possible story paths.
- Provide an immersive interactive experience.

### 3. Dynamic Scenario Adaptation

The application adapts future scenes according to user behavior.

The adaptation engine considers:

- Previous scenes.
- Selected decisions.
- Decision consequences.
- Current simulation score.
- Scenario depth.
- Previous decision history.
- Remaining simulation progression.

This enables the AI to generate contextual experiences instead of repeating predefined story patterns.

### 4. Branching Decision Tree

Every scenario session maintains a branching decision structure.

Each generated node contains:

- Node ID.
- Parent node ID.
- Scene content.
- Available choices.
- Decision depth.
- Ending status.
- Creation timestamp.

The parent-child relationship between nodes makes it possible to reconstruct the user's complete decision path.

### 5. AI-Generated Outcomes

When a simulation reaches its conclusion, the platform generates a final outcome.

The outcome includes:

- Ending classification.
- Final simulation score.
- AI-generated summary.
- Decision performance analysis.
- Consequences of important decisions.
- Overall simulation result.

### 6. User Authentication

Secure user authentication using JWT.

- User registration.
- User login.
- Password hashing.
- JWT access tokens.
- Protected API endpoints.
- User-specific scenario management.
- Authenticated session history.

### 7. Interactive Dashboard

A centralized dashboard provides an overview of user activity.

Dashboard metrics include:

- Total scenarios created.
- Total simulation sessions.
- Completed sessions.
- Active sessions.
- Average simulation score.
- Best simulation score.
- Recent simulation activity.

### 8. Scenario History

Users can revisit their previous simulation sessions.

- View previous scenarios.
- Explore completed sessions.
- Review decision history.
- Check final outcomes.
- Resume supported active sessions.
- Analyze previous simulation performance.

### 9. Scenario Templates

The platform supports predefined scenario categories.

| Category | Description |
|---|---|
| Science Fiction | Explore futuristic worlds and advanced technologies. |
| Mystery | Solve complex mysteries and investigate hidden clues. |
| Business | Make strategic business and management decisions. |
| Adventure | Experience exploration and survival challenges. |
| Leadership | Navigate organizational and leadership situations. |
| Strategy | Solve problems involving planning and resource allocation. |

### 10. Export and Feedback

Additional capabilities can include:

- Export simulation sessions as JSON.
- Generate downloadable PDF reports.
- Rate completed simulations.
- Submit feedback about generated scenarios.

---

## Technology Stack

The application uses a lightweight, modular architecture designed to run on standard CPU-based systems.

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface |
| Vite | Frontend development and build tooling |
| Tailwind CSS | Responsive styling |
| React Router DOM | Client-side navigation |
| Axios | HTTP communication |
| Context API | Global authentication and application state |
| Recharts | Dashboard data visualization |

### Backend

| Technology | Purpose |
|---|---|
| Python | Core backend programming language |
| FastAPI | REST API framework |
| SQLAlchemy | Database ORM |
| Pydantic | Data validation and serialization |
| Python-JOSE | JWT authentication |
| Passlib | Password hashing |
| Uvicorn | ASGI application server |

### Artificial Intelligence

| Technology | Purpose |
|---|---|
| Google Gemini API | AI-powered scenario generation |
| Prompt Engineering | Contextual scenario generation |
| Structured JSON Output | Consistent AI response formatting |
| Context Management | Maintaining decision history |
| Adaptation Engine | Dynamic scenario progression |

### Database

| Technology | Purpose |
|---|---|
| SQLite | Persistent relational database |
| SQLAlchemy ORM | Database interaction |
| Relational Modeling | Managing scenarios, sessions, nodes, and choices |

---

## System Architecture

The platform follows a modular, layered architecture.

```text
                    USER
                     |
                     v
             REACT FRONTEND
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Pages      Context     Components
          |          |          |
          +----------+----------+
                     |
                     v
               AXIOS CLIENT
                     |
                     v
                FASTAPI
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Routers    Services    Security
          |          |          |
          |     +----+-----+    |
          |     |          |    |
          |     v          v    |
          |  Gemini    Adaptation|
          |  Service    Engine  |
          |     |          |    |
          +-----+----------+----+
                     |
                     v
                SQLALCHEMY
                     |
                     v
                  SQLITE
```

### Architectural Layers

**Frontend Layer**

Responsible for user interaction, authentication, scenario creation, decision selection, and dashboard visualization.

**API Layer**

FastAPI routers handle incoming HTTP requests, authentication dependencies, request validation, and response serialization.

**Service Layer**

Contains business logic for scenario generation, session management, AI communication, and dynamic adaptation.

**AI Integration Layer**

Communicates with Google Gemini and processes structured AI-generated responses.

**Persistence Layer**

SQLAlchemy models and SQLite provide persistent storage for users, scenarios, sessions, decision nodes, choices, and outcomes.

---

## Database Design

The application uses SQLite for lightweight and persistent data storage.

### Database Tables

#### 1. Users

Stores registered user information.

| Column | Description |
|---|---|
| id | Primary key |
| name | User name |
| email | Unique email address |
| hashed_password | Securely hashed password |
| created_at | Registration timestamp |

#### 2. Scenarios

Stores user-created AI scenarios.

| Column | Description |
|---|---|
| id | Primary key |
| user_id | Scenario owner |
| title | Scenario title |
| category | Scenario category |
| description | Scenario description |
| prompt | Original user prompt |
| status | Scenario status |
| created_at | Creation timestamp |

#### 3. Sessions

Stores individual simulation sessions.

| Column | Description |
|---|---|
| id | Primary key |
| scenario_id | Associated scenario |
| user_id | Session owner |
| current_node_id | Current decision node |
| score | Current simulation score |
| status | Active or completed |
| started_at | Session start time |
| ended_at | Session completion time |

#### 4. Nodes

Stores individual scenes in the branching decision tree.

| Column | Description |
|---|---|
| id | Primary key |
| session_id | Associated session |
| parent_node_id | Previous node |
| content | Generated scene |
| is_ending | Whether the node is terminal |
| depth | Current decision depth |
| created_at | Node creation timestamp |

#### 5. Choices

Stores available decisions and their consequences.

| Column | Description |
|---|---|
| id | Primary key |
| node_id | Associated scene |
| label | Decision text |
| consequence | Decision consequence |
| next_node_id | Resulting next node |
| selected | Selection status |
| created_at | Creation timestamp |

#### 6. Outcomes

Stores completed simulation results.

| Column | Description |
|---|---|
| id | Primary key |
| session_id | Associated session |
| ending_type | Ending classification |
| summary | AI-generated final summary |
| final_score | Final simulation score |
| created_at | Completion timestamp |

### Entity Relationships

```text
USER
 |
 +------ SCENARIOS
            |
            +------ SESSIONS
                       |
                       +------ NODES
                       |        |
                       |        +------ CHOICES
                       |
                       +------ OUTCOMES
```

The Nodes table uses a self-referencing parent_node_id to represent the branching structure.

---

## AI Workflow

The application uses Google Gemini API to generate and adapt interactive scenarios.

### Stage 1: Initial Scenario Generation

The user provides a topic or prompt.

Example:

"Create a futuristic scenario where I am responsible for saving a space station after a critical system failure."

Gemini generates:

- Scenario title.
- Scenario description.
- Opening scene.
- Available decisions.
- Initial simulation context.

### Stage 2: Decision Processing

The user selects a decision.

Example:

"Redirect emergency power to the navigation system."

The backend sends the following information to the AI:

- Previous scene.
- Selected decision.
- Decision consequence.
- Previous decision history.
- Current score.
- Current simulation depth.

### Stage 3: Dynamic Scene Generation

Gemini generates a new scene based on the complete simulation context.

The next scene may introduce:

- New challenges.
- Unexpected events.
- Different consequences.
- Additional decisions.
- New opportunities.
- Terminal endings.

### Stage 4: Outcome Generation

When the simulation reaches an ending, Gemini generates a final summary and ending classification.

The application stores the result and makes it available through the session history.

### AI Response Structure

Example initial scenario response:

```json
{
  "title": "The Last Signal",
  "description": "A space station is experiencing a critical failure.",
  "opening_scene": "Emergency alarms activate throughout the station.",
  "choices": [
    {
      "label": "Restore the navigation system",
      "consequence": "The station may regain directional control."
    },
    {
      "label": "Protect the life support system",
      "consequence": "The crew receives additional survival time."
    },
    {
      "label": "Investigate the central reactor",
      "consequence": "The original source of the failure may be discovered."
    }
  ]
}
```

*The response above is an illustrative example of the expected data format.*

---

## Project Folder Structure

```text
generative-ai-scenario-builder/
│
├── README.md
├── .gitignore
├── .env.example
│
├── backend/
│   ├── requirements.txt
│   ├── run.py
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── scenario.py
│   │   │   ├── session.py
│   │   │   ├── node.py
│   │   │   ├── choice.py
│   │   │   └── outcome.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── user_schema.py
│   │   │   ├── scenario_schema.py
│   │   │   ├── session_schema.py
│   │   │   ├── choice_schema.py
│   │   │   └── outcome_schema.py
│   │   │
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── auth_router.py
│   │   │   ├── scenario_router.py
│   │   │   ├── session_router.py
│   │   │   ├── play_router.py
│   │   │   └── dashboard_router.py
│   │   │
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── gemini_service.py
│   │   │   ├── prompt_templates.py
│   │   │   ├── scenario_service.py
│   │   │   ├── session_service.py
│   │   │   └── adaptation_service.py
│   │   │
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── security.py
│   │   │   ├── dependencies.py
│   │   │   └── exceptions.py
│   │   │
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── json_parser.py
│   │       └── logger.py
│   │
│   └── data/
│       └── scenario_builder.db
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       ├── context/
│       ├── hooks/
│       ├── routes/
│       ├── pages/
│       ├── components/
│       ├── utils/
│       └── assets/
│
└── database/
    ├── schema.sql
    ├── seed.sql
    └── er_diagram.md
```

---

## Installation and Setup

### Prerequisites

Install the following tools before starting:

- Python 3.10 or higher.
- Node.js 18 or higher.
- npm.
- Git.
- Google Gemini API key.
- Visual Studio Code (recommended).

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/generative-ai-scenario-builder.git

cd generative-ai-scenario-builder
```

### Step 2: Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key

SECRET_KEY=your_secure_random_secret_key

ALGORITHM=HS256

ACCESS_TOKEN_EXPIRE_MINUTES=60

DATABASE_URL=sqlite:///./data/scenario_builder.db
```

Never commit actual API keys, passwords, or secret keys to GitHub.

### Step 4: Start the Backend

```bash
python run.py
```

Alternatively:

```bash
uvicorn app.main:app --reload
```

Backend URL:

http://127.0.0.1:8000

FastAPI Swagger documentation:

http://127.0.0.1:8000/docs

### Step 5: Frontend Setup

Open a new terminal:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

Create a frontend `.env` file:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

http://localhost:5173

---

## Environment Configuration

The application uses environment variables to manage configuration and sensitive information.

| Variable | Description |
|---|---|
| GEMINI_API_KEY | Google Gemini API key |
| SECRET_KEY | JWT signing secret |
| ALGORITHM | JWT signing algorithm |
| ACCESS_TOKEN_EXPIRE_MINUTES | Token expiration |
| DATABASE_URL | SQLite database connection |
| VITE_API_BASE_URL | Backend API base URL |

Use `.env.example` as a reference when configuring the project.

---

## API Documentation

FastAPI automatically generates interactive API documentation.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Register a new user |
| POST | /api/auth/login | Authenticate a user |
| GET | /api/auth/me | Retrieve authenticated user |

### Scenario APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/scenarios/ | Generate a new scenario |
| GET | /api/scenarios/ | Retrieve user scenarios |
| GET | /api/scenarios/{id} | Retrieve scenario details |
| DELETE | /api/scenarios/{id} | Delete a scenario |

### Session APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/sessions/ | Start a simulation |
| GET | /api/sessions/ | Retrieve session history |
| GET | /api/sessions/{id} | Retrieve session details |
| POST | /api/sessions/{id}/choice | Submit a decision |
| POST | /api/sessions/{id}/resume | Resume an active session |

### Play APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/play/{session_id}/current | Retrieve current scene |
| POST | /api/play/{session_id}/choose | Process user decision |
| GET | /api/play/{session_id}/path | Retrieve decision path |
| POST | /api/play/{session_id}/finish | Complete simulation |

### Dashboard APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/dashboard/stats | Retrieve user statistics |
| GET | /api/dashboard/recent | Retrieve recent sessions |

*The endpoint names above describe the intended API design. Actual routes should match the implemented backend.*

---

## User Interface Design

The application uses a modern dark interface with a focus on readability, interaction, and immersive storytelling.

### Design Principles

- Dark mode interface.
- Purple and indigo gradient accents.
- Cyan highlights.
- Glassmorphism-inspired cards.
- Responsive layouts.
- Smooth transitions.
- Interactive decision cards.
- Clear progress indicators.
- Consistent typography.

### Color Palette

| Element | Color |
|---|---|
| Background | #0A0A1A |
| Secondary Background | #1A1A2E |
| Primary | #7C3AED |
| Accent | #06B6D4 |
| Main Text | #F1F5F9 |

### Typography

- Inter for body content.
- Space Grotesk for headings.

### Main Application Pages

1. Landing Page
2. Login Page
3. Registration Page
4. Dashboard
5. Create Scenario
6. Interactive Scenario Player
7. Scenario History
8. Session Details
9. Not Found Page

---

## Error Handling and Reliability

The backend should implement appropriate error handling for:

- Invalid user input.
- Authentication failures.
- Expired JWT tokens.
- Gemini API errors.
- API rate limits.
- Invalid AI-generated JSON.
- Database transaction failures.
- Missing scenarios or sessions.
- Unauthorized session access.

The AI response-processing layer should validate generated JSON using Pydantic schemas before storing or returning the response.

For unreliable or malformed AI output, implement controlled retries and meaningful error messages rather than silently accepting invalid data.

---

## Security Considerations

The application follows essential security practices:

- Password hashing instead of plaintext password storage.
- JWT-based authentication.
- Protected user-specific endpoints.
- Environment-based secret management.
- Request validation using Pydantic.
- Ownership checks for scenarios and sessions.
- Restricted CORS configuration.
- No exposure of API credentials in frontend code.
- Input validation and safe database operations.

---

## CPU-Friendly Architecture

The application is designed to work without a dedicated GPU.

All AI generation is performed through Google's cloud-based Gemini API.

Local hardware is responsible for:

- Running the FastAPI server.
- Serving the React application.
- Managing SQLite database operations.
- Processing API requests.
- Handling JSON responses.

No local LLM inference or GPU-based model execution is required.

This makes the project suitable for standard laptops and development environments.

---

## Future Enhancements

Potential improvements include:

- Visual branching tree explorer.
- Multi-agent scenario generation.
- Difficulty adaptation based on user performance.
- Scenario sharing between users.
- Collaborative multiplayer simulations.
- Advanced scoring and evaluation algorithms.
- Custom scenario generation templates.
- Scenario versioning.
- PDF report generation.
- AI-generated scenario illustrations.
- Analytics for decision-making patterns.
- PostgreSQL support for production deployments.
- Real-time collaborative sessions.

---

## Learning Outcomes

This project demonstrates practical implementation of:

- Generative AI application development.
- Google Gemini API integration.
- Prompt engineering.
- Structured AI output generation.
- Context-aware AI systems.
- Dynamic content generation.
- Branching decision-tree modeling.
- REST API development.
- Authentication and authorization.
- Relational database design.
- React application architecture.
- Full-stack application integration.
- Error handling and API validation.

---

## Project Information

| Attribute | Details |
|---|---|
| Project Name | Generative AI Interactive Scenario Builder |
| Project Type | Full-Stack Generative AI Application |
| AI Provider | Google Gemini |
| Frontend | React.js + Vite |
| Backend | Python + FastAPI |
| Database | SQLite |
| Authentication | JWT |
| Architecture | Modular Layered Architecture |
| Execution | CPU-Friendly |
| License | MIT |

---

## Author

**Vishakha Katmore**

AI/ML Engineer | Generative AI | LLM | RAG | Agentic AI | Full-Stack Development

GitHub: https://github.com/vishakha2121

---

## License

This project is distributed under the MIT License.

See the LICENSE file for more information.

---

<p align="center">

**Generative AI Interactive Scenario Builder**

*Create scenarios. Make decisions. Shape your own outcomes.*

</p>