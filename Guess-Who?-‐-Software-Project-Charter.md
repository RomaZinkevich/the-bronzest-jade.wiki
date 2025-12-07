<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guess Who? - Software Project Charter</h1>
<h2>1. Project Overview</h2>
<p><strong>Project Name:</strong> Guess Who? - Multiplayer Mobile Game</p>
<p><strong>Team Name:</strong> The Bronzest Jade</p>
<p><strong>Team Members &amp; Roles:</strong></p>
<ul>
<li><strong>Prabesh Sharma</strong> - Frontend Developer</li>
<li><strong>Nguyen Dang</strong> - Frontend Developer</li>
<li><strong>Roman Zinkevich</strong> - Backend Developer</li>
<li><strong>Vasu Bhatnagar</strong> - Backend Developer</li>
</ul>
<p><strong>Project Summary:</strong></p>
<p>We are developing a cross-platform multiplayer mobile game based on the classic board game "Guess Who?" The application leverages Flutter for frontend development and Java Spring Boot for backend services. The game supports both local (pass-and-play) and online multiplayer modes through WebSocket connections, featuring game room management, character selection, real-time turn-based gameplay, and comprehensive authentication.</p>
<hr>
<h2>2. Ways of Working</h2>
<p>Our team follows an agile methodology with the following practices:</p>
<ol>
<li><strong>Weekly in-person meetings</strong> with continuous communication through designated channels</li>
<li><strong>Democratic decision-making</strong> through team discussions and consensus</li>
<li><strong>Task assignment</strong> via GitHub Projects for transparency and tracking</li>
<li><strong>Direct feedback</strong> approach for continuous improvement</li>
<li><strong>Code reviews</strong> mandatory before merging to main branch</li>
</ol>
<p>For detailed workflow, see our <a href="https://docs.google.com/document/d/1x12S1vdSKcXpDooYyjxIcDVMpFpIhnlBz5lmQAS2698/edit?usp=sharing">Team Ways of Working</a> document.</p>
<hr>
<h2>3. Definition of Done</h2>
<p>A task is considered complete when ALL of the following criteria are met:</p>
<ul>
<li>Code has been peer-reviewed and approved</li>
<li>Feature is implemented according to specifications</li>
<li>Unit and integration tests are written and passing</li>
<li>Feature works correctly on both Android and iOS platforms</li>
<li>Documentation is updated (API docs, user guides, code comments)</li>
<li>No critical or high-priority bugs remain</li>
<li>Changes are merged to the main branch</li>
</ul>
<hr>
<h2>4. Goals &amp; Objectives</h2>
<h3>High-Level Goals</h3>
<ul>
<li><strong>Fully functional multiplayer experience</strong> with smooth gameplay</li>
<li><strong>Dual mode support</strong>: Local (offline) and Online multiplayer</li>
<li><strong>Robust backend architecture</strong> with RESTful API and WebSocket support</li>
<li><strong>User authentication system</strong> for profile management</li>
<li><strong>Real-time game synchronization</strong> between players</li>
<li><strong>Character set management</strong> with custom character creation</li>
</ul>
<h3>Success Criteria</h3>
<ul>
<li>Game installable and playable on Android and iOS devices</li>
<li>Multiplayer (local &amp; online) functions without connectivity issues</li>
<li>Game rooms can be created, browsed, and joined seamlessly</li>
<li>At least 10 successful complete game sessions without critical errors</li>
<li>Response time for game actions under 200ms</li>
<li>95% uptime for backend services during testing period</li>
</ul>
<hr>
<h2>5. Stakeholders</h2>
<h3>Primary Users</h3>
<ul>
<li>Mobile game players (casual gamers, ages 8+)</li>
<li>Friends and families looking for social gaming experiences</li>
</ul>
<h3>Secondary Stakeholders</h3>
<ul>
<li>Course Professor (academic evaluation)</li>
<li>Classmates (peer review and feedback)</li>
<li>Teaching Assistants (project guidance)</li>
</ul>
<hr>
<h2>6. Tools &amp; Technologies</h2>
<h3>Development Stack</h3>
<p><strong>Frontend:</strong></p>
<ul>
<li>Flutter (Dart) - Cross-platform mobile framework</li>
<li>Custom state management for game logic</li>
</ul>
<p><strong>Backend:</strong></p>
<ul>
<li>Spring Boot (Java) - REST API framework</li>
<li>WebSockets (STOMP) - Real-time communication</li>
<li>PostgreSQL - Relational database</li>
<li>JWT - Authentication tokens</li>
</ul>
<p><strong>Infrastructure:</strong></p>
<ul>
<li>Version Control: GitHub</li>
<li>Project Management: GitHub Projects</li>
<li>CI/CD: GitHub Actions</li>
<li>Communication: Discord, Telegram</li>
<li>Documentation: GitHub Wiki, Google Docs</li>
</ul>
<hr>
<h2>7. Architecture Overview</h2>
<h3>Frontend Architecture</h3>
<pre><code>Screens → Widgets → Services → Models → State Manager
</code></pre>
<p><strong>Key Components:</strong></p>
<ul>
<li>Screens: Menu, Local Game, Online Lobby, Online Game</li>
<li>Services: API Client, WebSocket Manager</li>
<li>State Manager: Game logic, turn flow, player management</li>
</ul>
<h3>Backend Architecture</h3>
<pre><code>Controller → Service → Repository → Database
</code></pre>
<p><strong>Key Endpoints:</strong></p>
<ul>
<li>REST API for room management, authentication, character sets</li>
<li>WebSocket for real-time game events</li>
</ul>
<p>For detailed API specifications, see <a href="https://docs.google.com/document/d/1sKfCzsLAemnucnT_jV1zxfrmV_oiDAaDyCToGPJufnQ/edit?usp=sharing">API Documentation</a>.</p>
<hr>
<h2>8. Documentation Plan</h2>
<h3>What Will Be Documented?</h3>
<ol>
<li>
<p><strong>Technical Documentation</strong></p>
<ul>
<li>System architecture diagrams</li>
<li>API specifications (REST &amp; WebSocket)</li>
<li>Database schema</li>
<li>Frontend state management flow</li>
</ul>
</li>
<li>
<p><strong>Process Documentation</strong></p>
<ul>
<li>Sprint retrospectives</li>
<li>Meeting minutes and decisions</li>
<li>Testing reports and bug logs</li>
</ul>
</li>
<li>
<p><strong>User Documentation</strong></p>
<ul>
<li>Game rules and how to play</li>
<li>Installation guide</li>
<li>Troubleshooting FAQ</li>
</ul>
</li>
</ol>
<h3>Storage Locations</h3>
<ul>
<li><strong>GitHub Wiki</strong>: All project documentation</li>
<li><strong>Google Docs</strong>: Meeting notes, collaborative planning</li>
<li><strong>Inline Code</strong>: Technical documentation in codebase</li>
<li><strong>README.md</strong>: Quick start and setup instructions</li>
</ul>
<hr>
<h2>9. Sprint Backlog &amp; User Stories</h2>
<h3>Current Sprint Status</h3>
<p>Based on Jira tracking data, our team has completed 49 tracked issues across multiple sprints.</p>
<h3>Priority User Stories</h3>
<p><strong>Epic 1: Core Gameplay</strong></p>
<ul>
<li>[DONE] As a player, I want to select a character from a character set so that others can guess who I am</li>
<li>[DONE] As a player, I want to ask yes/no questions to narrow down character possibilities</li>
<li>[DONE] As a player, I want to make a final guess to win the game</li>
</ul>
<p><strong>Epic 2: Room Management</strong></p>
<ul>
<li>[DONE] As a player, I want to create a game room with a unique code so friends can join</li>
<li>[DONE] As a player, I want to join an existing room using a room code</li>
<li>[DONE] As a host, I want to start the game when all players are ready</li>
</ul>
<p><strong>Epic 3: Local Multiplayer</strong></p>
<ul>
<li>[DONE] As a player, I want to play locally without internet by passing the device</li>
<li>[IN PROGRESS] As a player, I want clear turn indicators so I know when to pass the device</li>
</ul>
<p><strong>Epic 4: Online Multiplayer</strong></p>
<ul>
<li>[DONE] As a player, I want to play online with friends from anywhere</li>
<li>[DONE] As a player, I want real-time updates when my opponent asks questions or makes guesses</li>
<li>[IN PROGRESS] As a player, I want to see connection status to know if I'm still connected</li>
</ul>
<p><strong>Epic 5: Authentication &amp; Profiles</strong></p>
<ul>
<li>[DONE] As a user, I want to register an account with username/email/password</li>
<li>[DONE] As a user, I want to log in to access my profile</li>
<li>[DONE] As a guest, I want to play without creating an account</li>
</ul>
<p><strong>Epic 6: Character Sets (Optional)</strong></p>
<ul>
<li>[DONE] As a user, I want to browse available character sets</li>
<li>[DONE] As a user, I want to create custom character sets with my own images</li>
<li>[IN PROGRESS] As a user, I want to share my character sets with friends</li>
</ul>
<h3>Backlog Items</h3>
<p>For the complete backlog, see <a href="https://id.atlassian.com/invite/p/jira-software?id=_z3N2uJfQjmVa_xaLobJKA">Jira Project Board</a>.</p>
<hr>
<h2>10. Timeline &amp; Milestones</h2>
<h3>Sprint Schedule</h3>
<ul>
<li><strong>Sprint Duration:</strong> 1 week</li>
<li><strong>Sprint Planning:</strong> Monday</li>
<li><strong>Sprint Review:</strong> Friday</li>
<li><strong>Retrospective:</strong> Friday (after review)</li>
</ul>
<h3>Major Milestones</h3>

Milestone | Target Date | Status | Description
-- | -- | -- | --
MVP Core Gameplay | Week 4 | Complete | Basic local game playable
Authentication System | Week 6 | Complete | User registration and login
Online Multiplayer | Week 8 | Complete | WebSocket integration
Character Set Management | Week 10 | Complete | Custom character creation
Beta Testing | Week 12 | In Progress | User testing and bug fixes
Final Release | Week 14 | Planned | Production-ready build


<h3>Action Items</h3>
<ul>
<li>Weekly risk assessment during sprint planning</li>
<li>Maintain risk log in GitHub Issues</li>
<li>Escalate blockers immediately to team</li>
</ul>
<hr>
<h2>12. Testing Strategy</h2>
<h3>Testing Levels</h3>
<p><strong>Unit Testing</strong></p>
<ul>
<li>Frontend: Flutter widget tests</li>
<li>Backend: JUnit tests for services and repositories</li>
</ul>
<p><strong>Integration Testing</strong></p>
<ul>
<li>API endpoint testing with Postman/REST Assured</li>
<li>WebSocket connection testing</li>
</ul>
<p><strong>End-to-End Testing</strong></p>
<ul>
<li>Complete game flow on both platforms</li>
<li>Multi-device testing for online multiplayer</li>
</ul>
<p><strong>User Acceptance Testing</strong></p>
<ul>
<li>Beta testing with external users</li>
<li>Feedback collection and iteration</li>
</ul>
<hr>
<h2>13. Related Documentation</h2>
<ul>
<li><a href="https://docs.google.com/document/d/1sKfCzsLAemnucnT_jV1zxfrmV_oiDAaDyCToGPJufnQ/edit?usp=sharing">API Documentation</a> - REST and WebSocket specifications</li>
<li><a href="https://github.com/RomaZinkevich/the-bronzest-jade/blob/main/README.md">Setup Guide</a> - Development environment setup</li>
<li><a href="https://github.com/RomaZinkevich/the-bronzest-jade/issues">Bug Reports</a> - Known issues and fixes</li>
</ul>
<hr>
<h2>14. Contact &amp; Support</h2>
<p>For questions, issues, or contributions:</p>
<ul>
<li><strong>Team Communication</strong>: Discord/Telegram channels</li>
</ul>
<hr>
<p><strong>Last Updated:</strong> December 07, 2025
<strong>Project Status:</strong> Active Development
<strong>Current Sprint:</strong> Sprint [X]</p></body></html><!--EndFragment-->
</body>
</html># Guess Who? - Software Project Charter

## 1. Project Overview

**Project Name:** Guess Who? - Multiplayer Mobile Game

**Team Name:** The Bronzest Jade

**Team Members & Roles:**
- **Prabesh Sharma** - Frontend Developer
- **Nguyen Dang** - Frontend Developer
- **Roman Zinkevich** - Backend Developer
- **Vasu Bhatnagar** - Backend Developer

**Project Summary:**

We are developing a cross-platform multiplayer mobile game based on the classic board game "Guess Who?" The application leverages Flutter for frontend development and Java Spring Boot for backend services. The game supports both local (pass-and-play) and online multiplayer modes through WebSocket connections, featuring game room management, character selection, real-time turn-based gameplay, and comprehensive authentication.

---

## 2. Ways of Working

Our team follows an agile methodology with the following practices:

1. **Weekly in-person meetings** with continuous communication through designated channels
2. **Democratic decision-making** through team discussions and consensus
3. **Task assignment** via GitHub Projects for transparency and tracking
4. **Direct feedback** approach for continuous improvement
5. **Code reviews** mandatory before merging to main branch

For detailed workflow, see our [[Team Ways of Working](https://docs.google.com/document/d/1yRk6b2vOt7XqmPnD7KnjVQ4-V1dRqaLT1w-7y66uU_4/edit?usp=sharing)](link-to-wow-doc) document.

---

## 3. Definition of Done

A task is considered complete when ALL of the following criteria are met:

- Code has been peer-reviewed and approved
- Feature is implemented according to specifications
- Unit and integration tests are written and passing
- Feature works correctly on both Android and iOS platforms
- Documentation is updated (API docs, user guides, code comments)
- No critical or high-priority bugs remain
- Changes are merged to the main branch

---

## 4. Goals & Objectives

### High-Level Goals

- **Fully functional multiplayer experience** with smooth gameplay
- **Dual mode support**: Local (offline) and Online multiplayer
- **Robust backend architecture** with RESTful API and WebSocket support
- **User authentication system** for profile management
- **Real-time game synchronization** between players
- **Character set management** with custom character creation

### Success Criteria

- Game installable and playable on Android and iOS devices
- Multiplayer (local & online) functions without connectivity issues
- Game rooms can be created, browsed, and joined seamlessly
- At least 10 successful complete game sessions without critical errors
- Response time for game actions under 200ms
- 95% uptime for backend services during testing period

---

## 5. Stakeholders

### Primary Users
- Mobile game players (casual gamers, ages 8+)
- Friends and families looking for social gaming experiences

### Secondary Stakeholders
- Course Professor (academic evaluation)
- Classmates (peer review and feedback)
- Teaching Assistants (project guidance)

---

## 6. Tools & Technologies

### Development Stack

**Frontend:**
- Flutter (Dart) - Cross-platform mobile framework
- Custom state management for game logic

**Backend:**
- Spring Boot (Java) - REST API framework
- WebSockets (STOMP) - Real-time communication
- PostgreSQL - Relational database
- JWT - Authentication tokens

**Infrastructure:**
- Version Control: GitHub
- Project Management: GitHub Projects
- CI/CD: GitHub Actions
- Communication: Discord, Telegram
- Documentation: GitHub Wiki, Google Docs

---

## 7. Architecture Overview

### Frontend Architecture
```
Screens → Widgets → Services → Models → State Manager
```

**Key Components:**
- Screens: Menu, Local Game, Online Lobby, Online Game
- Services: API Client, WebSocket Manager
- State Manager: Game logic, turn flow, player management

### Backend Architecture
```
Controller → Service → Repository → Database
```

**Key Endpoints:**
- REST API for room management, authentication, character sets
- WebSocket for real-time game events

For detailed API specifications, see [[API Documentation](https://docs.google.com/document/d/1sKfCzsLAemnucnT_jV1zxfrmV_oiDAaDyCToGPJufnQ/edit?usp=sharing)](./API-Documentation).

---

## 8. Documentation Plan

### What Will Be Documented?

1. **Technical Documentation**
   - System architecture diagrams
   - API specifications (REST & WebSocket)
   - Database schema
   - Frontend state management flow

2. **Process Documentation**
   - Sprint retrospectives
   - Meeting minutes and decisions
   - Testing reports and bug logs

3. **User Documentation**
   - Game rules and how to play
   - Installation guide
   - Troubleshooting FAQ

### Storage Locations

- **GitHub Wiki**: All project documentation
- **Google Docs**: Meeting notes, collaborative planning
- **Inline Code**: Technical documentation in codebase
- **README.md**: Quick start and setup instructions

---

## 9. Sprint Backlog & User Stories

### Current Sprint Status
Based on Jira tracking data, our team has completed 49 tracked issues across multiple sprints.

### Priority User Stories

**Epic 1: Core Gameplay**
- [DONE] As a player, I want to select a character from a character set so that others can guess who I am
- [DONE] As a player, I want to ask yes/no questions to narrow down character possibilities
- [DONE] As a player, I want to make a final guess to win the game

**Epic 2: Room Management**
- [DONE] As a player, I want to create a game room with a unique code so friends can join
- [DONE] As a player, I want to join an existing room using a room code
- [DONE] As a host, I want to start the game when all players are ready

**Epic 3: Local Multiplayer**
- [DONE] As a player, I want to play locally without internet by passing the device
- [IN PROGRESS] As a player, I want clear turn indicators so I know when to pass the device

**Epic 4: Online Multiplayer**
- [DONE] As a player, I want to play online with friends from anywhere
- [DONE] As a player, I want real-time updates when my opponent asks questions or makes guesses
- [IN PROGRESS] As a player, I want to see connection status to know if I'm still connected

**Epic 5: Authentication & Profiles**
- [DONE] As a user, I want to register an account with username/email/password
- [DONE] As a user, I want to log in to access my profile
- [DONE] As a guest, I want to play without creating an account

**Epic 6: Character Sets (Optional)**
- [DONE] As a user, I want to browse available character sets
- [DONE] As a user, I want to create custom character sets with my own images
- [IN PROGRESS] As a user, I want to share my character sets with friends

### Backlog Items
For the complete backlog, see [[Jira Project Board](https://id.atlassian.com/login?continue=https%3A%2F%2Fid.atlassian.com%2Finvite%2Fp%2Fjira-software%3Fid%3D_z3N2uJfQjmVa_xaLobJKA)](link-to-github-projects).

---

## 10. Timeline & Milestones

### Sprint Schedule
- **Sprint Duration:** 1 week
- **Sprint Planning:** Monday
- **Sprint Review:** Friday
- **Retrospective:** Friday (after review)

### Major Milestones

| Milestone | Target Date | Status | Description |
|-----------|-------------|--------|-------------|
| MVP Core Gameplay | Week 4 | Complete | Basic local game playable |
| Authentication System | Week 6 | Complete | User registration and login |
| Online Multiplayer | Week 8 | Complete | WebSocket integration |
| Character Set Management | Week 10 | Complete | Custom character creation |
| Beta Testing | Week 12 | In Progress | User testing and bug fixes |
| Final Release | Week 14 | Planned | Production-ready build |

---

## 11. Risks & Mitigation

### Technical Risks

| Risk | Probability | Impact | Mitigation Strategy |
|------|-------------|--------|---------------------|
| **Unfamiliarity with Flutter** | Medium | High | Allocate time for tutorials, build prototypes, pair programming |
| **Cross-platform compatibility issues** | Medium | Medium | Test continuously on both platforms, use Flutter's platform-agnostic widgets |
| **WebSocket connection stability** | High | High | Implement reconnection logic, heartbeat mechanism, graceful degradation |
| **Real-time synchronization bugs** | Medium | High | Extensive testing, implement conflict resolution, state validation |
| **Database performance** | Low | Medium | Index optimization, connection pooling, caching strategy |

### Organizational Risks

| Risk | Probability | Impact | Mitigation Strategy |
|------|-------------|--------|---------------------|
| **Scheduling conflicts** | Medium | Medium | Flexible meeting times, asynchronous communication, clear task ownership |
| **Scope creep** | Medium | High | Prioritize MVP features, park nice-to-have features for post-launch |
| **Team member availability** | Low | High | Cross-train team members, maintain documentation, use feature branches |
| **Integration challenges** | Medium | Medium | Early and frequent integration, clear API contracts, automated testing |

### Action Items
- Weekly risk assessment during sprint planning
- Maintain risk log in GitHub Issues
- Escalate blockers immediately to team

---

## 12. Testing Strategy

### Testing Levels

**Unit Testing**
- Frontend: Flutter widget tests
- Backend: JUnit tests for services and repositories

**Integration Testing**
- API endpoint testing with Postman/REST Assured
- WebSocket connection testing

**End-to-End Testing**
- Complete game flow on both platforms
- Multi-device testing for online multiplayer

**User Acceptance Testing**
- Beta testing with external users
- Feedback collection and iteration

---

## 13. Related Documentation

- [[API Documentation](https://docs.google.com/document/d/1sKfCzsLAemnucnT_jV1zxfrmV_oiDAaDyCToGPJufnQ/edit?usp=sharing)](./API-Documentation) - REST and WebSocket specifications
- [[Setup Guide](https://github.com/RomaZinkevich/the-bronzest-jade/blob/main/README.md)](./Setup-Guide) - Development environment setup
- [[Bug Reports](https://github.com/RomaZinkevich/the-bronzest-jade/issues)](./Bug-Reports) - Known issues and fixes

---

## 14. Contact & Support

For questions, issues, or contributions:


- **Team Communication**: Discord/Telegram channels

---

**Last Updated:** December 07, 2025
<br />
![5886546287887322160](https://github.com/user-attachments/assets/977d1506-a2f8-4710-9810-2d222c720e41)
![5886546287887322161](https://github.com/user-attachments/assets/3d8551ad-03c2-4a39-994b-9055c51e39d0)
