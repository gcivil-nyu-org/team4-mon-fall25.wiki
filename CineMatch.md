**# CineMatch Project Wiki**
This wiki contains all the project documentation for CineMatch, from high-level planning to local environment setup.

**## Content**

1. [High Level Analysis](https://www.google.com/search?q=%23high-level-analysis)
2. [High Level Design](https://www.google.com/search?q=%23high-level-design)
3. [GitHub Bootstrap](https://www.google.com/search?q=%23github-bootstrap)

**## GitHub Bootstrap**
* How to set up a local environment
* How to maintain repo branches
* How to make a pull request

**## High Level Analysis**
This section outlines the strategic foundation of the project, including the users we are targeting, the problems we are solving, and the major features we will build.

**## High-Level Context Diagram**
The following diagram provides a visual overview of the CineMatch system, its boundaries, and the primary interactions between users (actors) and the main features (use cases).

<img width="896" height="1152" alt="image" src="https://github.com/user-attachments/assets/d4d54028-7048-427a-882c-fe0dc1f348c1" />

**## User Personas**
**### Standard User**
* Alex, the Social Planner (Group Watcher): Primary user of the group matching features.
* Ben, the Evening Relaxer (Casual Streamer): Primary user of the solo discovery and community features.

**### Administrator**
Manages the platform, users, and content.

**## Epics**
These are the major features of the CineMatch application, categorized by the persona who will primarily interact with them.

**### Standard User**
* User Authentication & Onboarding: Covers user registration, login, and the initial taste-profiling setup.
* Group Movie Matching: The core feature for creating/joining groups to collaboratively find a movie match.
* Solo Movie Discovery & Community Engagement: The feature set for individual movie discovery and participation in genre-based community chats.
* Personalized Dashboard & Profile Management: Pertains to the user's home screen, personalized recommendations, and account settings.

### **Administrator**
* User Management: Includes viewing user data, and disabling or deleting accounts.
* Content Moderation: Pertains to monitoring and managing content within the public community chat rooms.
* System Analytics & Reporting: Covers the dashboard for viewing platform usage statistics.

## High Level Design
* User Authentication Flow
* Group Session Architecture
* Recommendation Engine v1
* Database Schema