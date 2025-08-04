# Project Overview

CWMS Data Authorization Project Overview

This page contains meeting notes and other documentation related to progress on a contract to improve data operations and security.
While the majority of data in the CWMS database is public by law, some data we store must be private, or at least have release delayed in time by various agreement with those entities that own that data, such as a privately owned dam upstream of a flood control project.

The information is being stored here given a need to have a record of it, and in the interest of transparency. We ask that anyone that isn't USACE staff that work on this project, or the vendor doing the work, refrain from editing this page. If there are points of concern you wish to address please open a discussion about it so it can be addressed.

***

# Key Links and Resources for project

Resource | Link
-- | --
Project Wiki Home Page (this page) | https://github.com/USACE/cwms-data-api/wiki/Data-Authorization%E2%80%90W912HQ25P0049
Kanban board | https://github.com/orgs/USACE/projects/49/views/1
CDA Wiki | https://github.com/USACE/cwms-data-api/wiki/Data-Authorization%E2%80%90W912HQ25P0049
Bitbucket Repo | https://bitbucket.hecdev.net/projects/CWMS/repos/cwms_database
Data API Repo | https://github.com/USACE/cwms-data-api/
CWMS Python Wrapper Repo | https://github.com/HydrologicEngineeringCenter/cwms-python
CWMS Database Repo | https://github.com/HydrologicEngineeringCenter/cwms-database
CWMS Data Repo | https://github.com/cwbi-dev-infrastructure/cwms-data
USACE Org Policy | https://github.com/USACE/policies?tab=readme-ov-file#user-profiles
Docker Compose for CDA getting started wiki page | https://github.com/USACE/cwms-data-api/wiki/How-to-use-Docker%E2%80%90compose-with-a-windows-Client

***

# Request for Comment (RFC) - CWMS Authorization Middleware Implementation

| Status         | Proposed |
|:-------------  |:----------------------------------------- |
| **RFC #**      | 001 |
| **Author(s)**  | Solid Logix Dev team: Jorge, Ryan, Vairav |
| **Sponsor**    | HEC/USACE |
| **Date**       | 7/6/2025 |
| **Supersedes** | Initial RFC draft |

## Objective

Implement a high-performance TypeScript-based authorization middleware service for the CWMS Data API that provides fine-grained, office-based access control to support HEC's transition from Oracle VPD to API-level authorization. The solution must support multiple user personas, maintain compatibility with existing authentication systems, and enable gradual migration from the current 32-database architecture to a single cloud-based system.

**Scope**: ~300+ API endpoints across 15+ functional categories including timeseries, locations, ratings, forecasts, water supply management, and administrative functions.

## Motivation

### Current Limitations
The existing Oracle VPD-based authorization system cannot support HEC's evolving requirements:
- Limited to two Q-38 roles (modifier and admin)
- Cannot enforce complex user personas (Dam Operators, Water Managers, Data Managers)
- No support for time-based embargo rules at API level
- Difficult to implement append-only or manual-data-only constraints
- No granular office-based permissions beyond basic filtering

### Business Drivers
- **Consolidation**: Moving from 32 independent databases to single cloud-based system
- **API-First**: Transition from direct database access to REST API only
- **Security**: Enhanced access control for critical water management infrastructure
- **Compliance**: NIST RMF and OWASP security requirements
- **Scalability**: Support for future growth and additional user types

## User Benefit

### Transparent to End Users
- No changes to existing API endpoints or client applications
- Same authentication flows (API keys, JWT tokens)
- Backward compatibility during migration period

### Enhanced for Administrators
- Web-based permission management interface
- Granular office-based access controls
- Real-time policy updates without code changes
- Comprehensive audit trails for compliance
- Time-based embargo rule configuration

### Operational Benefits
- Independent scaling of authorization service
- Faster policy changes without database modifications
- Better performance through intelligent caching
- Detailed authorization decision logging

## Design Proposal

### Architecture Overview

```mermaid
sequenceDiagram
    participant Client as Client Application
    participant AuthProxy as Authorization Service<br/>(Transparent Proxy)
    participant OPA as Policy Engine<br/>(OPA)
    participant Cache as Key-Value Cache
    participant DataAPI as CWMS Data API<br/>(Internal Only)
    participant DB as Oracle Database

    Client->>AuthProxy: GET /cwms-data/timeseries?office=SPK
    Note over Client,AuthProxy: Request hits Authorization Service<br/>FQDN, i.e. https://cwms-api.xxx.gov/

    AuthProxy->>AuthProxy: 1. Extract & Validate JWT
    AuthProxy->>Cache: Check Policy Cache

    alt Cache Miss
        AuthProxy->>OPA: Evaluate Authorization Policy
        Note over OPA: Input: {<br/>  user: {offices: ["SPK"], roles: ["water_manager"]},<br/>  resource: {type: "timeseries", office: "SPK"},<br/>  action: {operation: "read"}<br/>}
        OPA-->>AuthProxy: {allow: true, context: {...}}
        AuthProxy->>Cache: Store Decision (TTL: 5min)
    else Cache Hit
        Cache-->>AuthProxy: Cached Authorization Context
    end

    AuthProxy->>AuthProxy: 2. Build Authorization Context
    Note over AuthProxy: Single Header: x-cwms-auth-context<br/>{user: {...}, constraints: {...}, filters: {...}}

    AuthProxy->>DataAPI: Forward Request + Original JWT + Auth Context
    Note over AuthProxy,DataAPI: http://cwms-data-api:7000/cwms-data/timeseries<br/>Headers: x-cwms-auth-context (JSON)

    DataAPI->>DataAPI: 3. Apply Authorization Filters
    Note over DataAPI: Helper Library applies:<br/>- Office filtering<br/>- Basic embargo rules<br/>- Sensitivity levels

    DataAPI->>DB: Execute Filtered Query + VPD
    Note over DB: Combined filtering:<br/>VPD + Authorization constraints
    DB-->>DataAPI: Authorized Results Only

    DataAPI-->>AuthProxy: Response Data

    opt Complex Filtering Required
        AuthProxy->>AuthProxy: 4. Apply Additional Filters
        Note over AuthProxy: Complex embargo rules<br/>Cross-resource dependencies<br/>Persona constraints
    end

    AuthProxy-->>Client: Final Authorized Response
    Note over AuthProxy,Client: Transparent to client<br/>Same API, enhanced security
```

### Transparent Proxy Data Flow

```mermaid
graph TB
    subgraph "External Layer"
        C1[Client Applications]
        C2[cwms-data-api-client]
    end

    subgraph "Authorization Layer"
        AP[Authorization Proxy Service]
        OPA[Policy Engine]
        Cache[Authorization Cache]
    end

    subgraph "Application Layer (Internal)"
        DA[CWMS Data API]
        Helper[Authorization Helper Library]
    end

    subgraph "Data Layer"
        DB[(Oracle Database<br/>with VPD)]
    end

    C1 --> AP
    C2 --> AP

    AP --> OPA
    AP --> Cache
    AP --> DA

    DA --> Helper
    Helper --> DB

    classDef external fill:#e3f2fd,stroke:#1976d2
    classDef auth fill:#fff3e0,stroke:#f57c00
    classDef internal fill:#f3e5f5,stroke:#7b1fa2
    classDef data fill:#e8f5e9,stroke:#388e3c

    class C1,C2,C3 external
    class AP,OPA,Cache auth
    class DA,Helper internal
    class DB data
```

### Core Components

#### 1. Authorization Middleware Service

**Technology Stack:**
- Node.js 22.x LTS runtime
- TypeScript 5.x for type safety
- Fastify framework for high-performance HTTP handling
- Prometheus metrics for monitoring
- Pino for high-performance structured logging

**Primary Modules:**
- **Transparent Proxy Handler**: Generic HTTP proxy for all ~300+ CWMS API endpoints
- **Policy Evaluator**: OPA integration for authorization decisions with intelligent caching
- **Authorization Context Builder**: Creates structured authorization context for Java API integration
- **Selective Response Filter**: Applies complex filtering only when required (embargo, cross-resource, persona constraints)
- **Audit Logger**: Complete authorization decision tracking with request correlation

#### 2. Policy Engine Integration (Open Policy Agent)

**Policy Structure:**
- Office-based access control (primary filtering mechanism)
- Role-based permissions for CRUD operations
- Time-based embargo rules with override capabilities
- Resource sensitivity filtering (public, internal, restricted, classified data)
- Persona-specific constraints (append-only, time restrictions, etc.)

**Policy Data Management:**
- Office configuration with embargo hours and regional groupings
- Permission matrices mapping roles to operations by resource type
- User persona definitions with specific constraints and capabilities
- Dynamic policy updates without code deployment

#### 3. Integration with Existing Systems

**CWMS Data API Integration:**
- **Industry Standard Pattern**: Original JWT preserved in Authorization header
- **Enhanced Context**: Policy decisions in separate `x-cwms-auth-context` header
- **Zero Breaking Changes**: Existing JWT validation code remains unchanged
- **Authorization Helper Library**: Seamless integration across ~300+ endpoints

**Authentication System Integration:**
- **JWT Pass-Through**: Original Keycloak JWT forwarded unchanged
- **Existing Validation**: Current JWT validation code continues working
- **Enhanced Authorization**: Policy decisions added via separate header
- **API Key Support**: Existing authentication methods preserved
- **OAuth2 Compatibility**: Standard header patterns for future migration

**Database Compatibility:**
- Oracle VPD session context integration
- PostgreSQL RLS preparation with same integration pattern
- Database-agnostic context management
- Smooth migration path between database systems

### Implementation Approach

#### Phase 1: Transparent Proxy Foundation
**Priority**: Universal authorization layer for all API endpoints
- Fastify transparent proxy infrastructure with Pino logging
- Generic proxy handler supporting all ~300+ CWMS API endpoints
- Keycloak and OPA integration with intelligent caching
- Authorization Helper Library for Java API integration
- Performance optimization targeting 10,000+ req/s throughput

#### Phase 2: Advanced Authorization Features
- Complex policy rules for specialized endpoints (ratings, forecasts, water supply)
- Cross-resource authorization dependencies
- Advanced persona constraints and time-based rules
- Performance optimization for high-volume data endpoints

#### Phase 3: Administration and Optimization
- React-based admin UI for policy management
- VPD migration validation tools
- Advanced monitoring and analytics
- Preparation for potential data-api rebuild integration


### Alternatives Considered

#### Option 1: Direct API Modification (PWS Original Approach)
- **Pros**: Single codebase, no additional service
- **Cons**: Tight coupling, difficult testing, Java-only solution
- **Rejected**: PWS emphasizes avoiding direct API modification

#### Option 2: Database-Level Enhancement (VPD Extension)
- **Pros**: Familiar Oracle patterns, minimal API changes
- **Cons**: Cannot support API-level policies, migration complexity
- **Rejected**: Doesn't address API-first architecture requirements

#### Option 3: API Gateway Plugins
- **Pros**: Vendor support, no custom development
- **Cons**: Limited policy expressiveness, vendor lock-in
- **Rejected**: Cannot handle complex office-based ABAC requirements

#### Option 4: Separate Authorization Service (Selected)
- **Pros**: Clean separation, technology flexibility, easier testing
- **Cons**: Additional service complexity
- **Selected**: Best alignment with PWS requirements and migration needs

### Performance Implications

**Performance Targets:**
- Authorization decision: <5ms (cached), <20ms (uncached)
- Response filtering: <10ms for complex rules
- Cache hit ratio: >95%
- Throughput: 15,000+ requests/second (Fastify capability: 48,000+ req/s)

**Optimization Strategy:**
- **Intelligent Caching**: Redis/ValKey for policy decisions, in-memory for static policies
- **Selective Filtering**: Apply response filtering only when required (strategy-based)
- **Connection Pooling**: HTTP/2 connection reuse to CWMS Data API
- **Streaming Responses**: For large datasets to minimize memory usage

**Monitoring & Alerting:**
- Real-time performance metrics
- Cache effectiveness monitoring
- Policy evaluation time tracking
- Error rate alerting

### Dependencies

**New Components:**
- Open Policy Agent (OPA) - Policy engine
- Key-Value Cache (Redis, ValKey, etc.) - Distributed caching
- Node.js 22.x LTS runtime environment

**Existing Integration:**
- Keycloak (Identity Provider) - No changes
- Traefik (API Gateway) - Configuration updates only
- Oracle Database - Parallel operation with VPD
- CWMS Data API - Minimal header-based integration

**Development Dependencies:**
- Jest for testing framework
- Supertest for API testing
- OPA Conftest for policy testing
- JMeter for load testing

### Engineering Impact

**Deployment:**
- Separate Docker container (~100MB)
- Kubernetes-ready deployment manifests
- Independent CI/CD pipeline
- Blue-green deployment capability

**Maintenance:**
- SolidLogix team ownership
- Dedicated GitHub repository
- Semantic versioning
- API documentation with OpenAPI 3.0

**Testing Strategy:**
- Unit tests: Policy logic validation
- Integration tests: End-to-end authorization flows
- Performance tests: Load and stress testing
- Security tests: OWASP compliance validation

### Platforms and Environments

**Production Environment:**
- Linux containers on Kubernetes
- ARM64/AMD64 multi-architecture support
- Resource requirements: 1-2 CPU cores, 1-2GB RAM
- Horizontal scaling capability

**Development Environment:**
- macOS/Linux development support
- Docker Compose for local development
- Hot-reloading for rapid iteration

### Best Practices

**Security Best Practices:**
- Default deny authorization stance
- Principle of least privilege
- Complete audit trail (immutable logs)
- Regular policy audits and reviews
- NIST RMF compliance

**Operational Best Practices:**
- Policy-as-code in Git repositories
- Automated policy testing in CI/CD
- Feature flag controlled rollouts
- Comprehensive monitoring and alerting

### Compatibility

**Backward Compatibility:**
- No changes to existing API contracts
- All current authentication methods preserved
- VPD remains active during migration
- Gradual feature rollout with rollback capability

**Forward Compatibility:**
- PostgreSQL migration ready
- Cloud-native architecture
- Standard protocols (OAuth2, OIDC, REST)
- Extensible policy framework

**Migration Compatibility:**
- Parallel operation with existing VPD
- Office-by-office migration capability
- Emergency fallback to VPD-only mode
- Data consistency validation tools

### User Impact

**End Users (Zero Impact):**
- Same API endpoints and authentication
- No client application changes required
- Transparent authorization enhancement

**Data Administrators:**
- New web-based access management UI
- Enhanced granular access controls
- Real-time policy updates
- Improved audit and reporting capabilities

**Operations Team:**
- New service to monitor and maintain
- Enhanced security posture
- Better troubleshooting capabilities
- Standardized policy management

### Rollout Plan

1. **Development & Testing**
   - Deploy transparent proxy in development environment
   - Implement Authorization Helper Library for Java integration
   - End-to-end testing with representative API endpoints
   - Performance benchmarking and optimization

2. **Staging Validation**
   - Deploy complete authorization layer in staging
   - Test all ~300+ API endpoints for compatibility
   - Validate authorization decisions across user personas
   - Load testing with realistic data volumes

3. **Production Pilot**
   - Deploy in shadow mode (logging only, no enforcement)
   - Monitor authorization decisions for accuracy
   - Performance validation under production load
   - Policy tuning based on real usage patterns

4. **Gradual Enforcement**
   - Enable enforcement for read operations first
   - Monitor performance and authorization accuracy
   - Gradually enable for write operations
   - Full enforcement across all API categories

## Detailed Design

### Implementation Strategy

**Transparent Proxy Pattern:**
- Generic authorization layer for all `/cwms-data/*` endpoints
- Policy-based access control with intelligent caching
- Single structured header for authorization context
- Selective response filtering for complex business rules

**Java API Integration:**
- Authorization Helper Library provided to CWMS team
- Minimal changes to existing controllers (2-3 lines each)
- Structured authorization context via single HTTP header
- Seamless integration with existing JWT authentication

### Java API Integration Approach

**Authorization Helper Library Pattern:**
```java
@RestController
public class TimeSeriesController {
    @Autowired
    private CwmsAuthorizationHelper authHelper;

    @GetMapping("/timeseries")
    public ResponseEntity<List<TimeSeries>> getTimeSeries(
            String office, Context ctx) {

        QueryBuilder query = QueryBuilder.create().table("cwms_ts_data");
        query = authHelper.applyAuthorization(query, ctx);  // Authorization applied

        List<TimeSeries> results = timeSeriesDao.execute(query);
        results = authHelper.applyResponseFiltering(results, ctx);  // Response filtering applied

        return ResponseEntity.ok(results);
    }
}
```

**Integration Options:**
1. **Dependency Injection**: `@Autowired` helper in controllers
2. **Annotation-Based**: `@CwmsAuthorized` with AOP interceptors
3. **Filter-Based**: Servlet filter for automatic processing

*Detailed implementation patterns documented in separate design document.*

### Future Architecture Considerations

**Current Implementation**: Transparent proxy approach minimizing changes to existing Java API

**Strategic Benefits**:
- Compatible authorization patterns for future migration
- Policy consistency across implementations
- Team expertise development in modern authorization patterns

## Implementation Scope

### **Coverage**
- **API Endpoints**: ~300+ REST endpoints across 15+ functional categories
- **Integration**: 80+ Java controller classes with minimal changes
- **Client Compatibility**: Zero impact on existing cwms-data-api-client library

### **Deployment Strategy**
- **Helper Library**: Maven artifact for CWMS team integration
- **Gradual Rollout**: Category-by-category deployment
- **Validation**: Comprehensive testing across all user personas

*Detailed implementation timelines and integration patterns in separate design documents.*

## Success Criteria

### **Functional Requirements**
- Support all 7 user personas defined in PWS Exhibit 3
- Cover all ~300+ API endpoints with consistent authorization
- Zero impact on existing cwms-data-api-client consumers
- Seamless integration with existing 80+ Java controller classes

### **Performance Requirements**
- Authorization decision: <5ms (cached), <20ms (uncached)
- API response time: <50ms total (95th percentile)
- Throughput: 15,000+ requests/second
- Cache hit ratio: >95%
- 99.9% availability during business hours

### **Security Requirements**
- Zero unauthorized access incidents
- Complete NIST RMF compliance
- Comprehensive audit trail for all authorization decisions
- Policy-driven access control with real-time updates

### **Integration Requirements**
- Transparent operation for all API consumers
- Minimal changes to existing Java codebase (<10 lines per controller)
- Backward compatibility with existing authentication systems
- Preparation for future data-api rebuild integration

## Conclusion

This RFC addresses HEC's need for enterprise-scale authorization across ~300+ CWMS API endpoints. The transparent proxy approach with Authorization Helper Library provides:

### **Immediate Benefits**
- **Zero Consumer Impact**: Existing cwms-data-api-client continues working unchanged
- **Minimal Development Effort**: Single-line integration for 80+ Java controllers
- **High Performance**: 48,000+ req/s capability with sub-20ms authorization decisions
- **Comprehensive Security**: Policy-driven access control across all API endpoints

### **Strategic Advantages**
- **Future-Ready**: Architecture compatible with potential data-api rebuild
- **Scalable**: Linear performance scaling with intelligent caching
- **Maintainable**: Centralized authorization logic with distributed enforcement
- **Compliant**: NIST RMF and OWASP security requirements satisfaction

### **Technical Excellence**
- **Modern Stack**: Node.js 22.x LTS, Fastify, Pino for optimal performance
- **Industry Patterns**: Transparent proxy pattern used by Netflix, Amazon, Google
- **Clean Integration**: Single structured header with helper library abstraction
- **Intelligent Filtering**: Strategy-based response filtering minimizes overhead

This solution provides the optimal balance of immediate implementation feasibility and long-term architectural excellence for HEC's transition to API-level authorization.





***

# Meeting Minutes

***

## Project Kickoff 5/19/25
Core Meeting Metadata

topic | detail
-- | --
Meeting Title | W912HQ25P0049 CWMS Database Authorization Updates Kickoff
Date/Time | 5/19/25, 2pm EST
Meeting Location | Virtual (MS Teams)
Meeting Remote Link information | See meeting Invite
Meeting Purpose | Kickoff meeting for CWMS Authorization Improvements contract

Meeting Agenda
1. Introductions
  2. Verify current source code locations methods of contribution
  3. Scheduling the regularly occurring meetings
  4. General questions

Meeting Invitees and Attendees
Invitee | Present? | Org
-- | -- | --
Michael Neilson (host) | Y | USACE - HEC
Charles Graham| Y | USACE - HEC
Eric Novotny| Y | USACE - HEC
Fauwaz Hanbali| Y | USACE - HEC
Jorge Hassan | Y | SolidLogix
Milver Valenzuela | Y | SolidLogix
Todd Boss| Y | SolidLogix
Ryan Cunningham| Y | SolidLogix
Christina Whitehead| Y | SolidLogix
Vairav Laxman| Y | SolidLogix

Meeting Detailed notes

Note: a Powerpoint deck was used to drive the meeting: see here: 
[USACE CWMS Kickoff Meeting Presentation 2025.05.19.pdf](https://github.com/user-attachments/files/20521035/USACE.CWMS.Kickoff.Meeting.Presentation.2025.05.19.pdf)


Agenda Item #1: Introduction of the teams

All team members from both sides were introduced, with tiles and job roles described.  The project team for both the Government and the Contractor are as follows: 

From SolidLogix: 
*	Jorge Hassan - SolidLogix CEO, Executive Sponsor & Solutions Architect.
*	Milver Valenzuela - SolidLogix COO, Project Director.
*	Todd Boss - Project and Data Manager.
*	Ryan Cunningham - Senior Software Engineer.
*	Christina Whitehead - Business Analyst.
*	Vairav Laxman - Software Engineer.

From USACE HEC:
*	Michael Neilson - main technical POC, COR
*	Charles Graham - district staff member for ACE, community outreach/front-end
*	Eric Novotny - data team lead for water management section, database development
*	Fauwaz Hanbali - senior hydraulic engineer
During the team introductions, the HEC team described the technical scope: CWMS Data API, time series authorization, cloud migration context, and stakeholder access goals.

Agenda Item #2: Verify current source code locations methods of contribution

The team discussed the current technical makeup of the project, discussed communication, tooling, and other development topics.  

*	CWMS API is hosted publicly on GitHub – Solid Logix will fork it for contribution.
*	Docker Compose setup with local Oracle database image is available for local dev/testing.
*	HEC will share a ready database image, schema repo, and setup guides.
*	HEC to grant GitHub repo access and create DevNet SSO/rocket.chat accounts for Solid Logix team.
*	Fork-first development model will be followed; internal contributions may be considered later.
*	Rocket.Chat + Discourse to be used for real-time communication and stakeholder engagement.

*	Focus is on time series authorization and integration into the existing CWMS Data API.
*	Local schema includes metadata but not time series data – HEC can provide loading tools.
*	No CAC required now – if needed later, they'll work to expedite it.
*	Target architecture is cloud-first; PostgreSQL is preferred long term, but Oracle is current baseline.
*	Unit/integration tests will be run through GitHub Actions.
*	HEC is open to sharing real use cases, success criteria, and sample data once accounts are in place.
*	Mike to provide list of stakeholders for interviews.
*	HEC emphasized “open, opinionated, and collaborative” community culture.

Agenda Item #3. Scheduling the regularly occurring meetings
The team discussed meeting cadence, plus discussed documentation initiatives and talked about other Project Management issues.
*	Bi-weekly meetings to be scheduled starting Monday, 5/27 @ 11AM EST / 8AM PST
*	Next Monday is a Federal  Holiday: we’ll do a one-off Tuesday 5/28 meeting, then return to every other Monday cadence.
*	Todd will manage the cadence, project board (GitHub Projects), and wiki structure.
*	We will use GitHub Projects to do Task tracking
*	We will use GitHub Wiki for online documentation.
*	GitHub wiki and Issues will serve as the single source of truth for docs, MFRs, and meeting notes.
*	Formal MFRs (Memos for Record) will be used when decisions are finalized.
*	Both sides are on the same page w/r/t transparency and documentation, and we’ll do our best to use the tools and to document as much as possible.

Agenda Item #4:   General questions and Next Steps.
General Questions as documented in the Kickoff deck; the five major subject areas to cover were:
1.	Source code & Collaboration
2.	Environment & Infrastructure
3.	Authorization Design Input
4.	Stakeholders & Meetings
5.	Additional Considerations.

Questions or blockers? Reach out via email or rocket.chat once available.  The USACE team endeavors to be as responsive as possible, given their role as government employees.

All Next Steps are captured as Action Items with assignees.

Action Items

Action   item | Assignee
-- | --
HEC will   share a ready database image, schema repo, and setup guides | HEC Team
HEC to grant   GitHub repo access | HEC Team
Create DevNet   SSO/rocket.chat accounts and Discourse action | HEC Team
Solid Logix to send GitHub usernames and team email list to HEC | Todd Boss
Schedule recurring Monday every two week meetings | Todd Boss
Mike to provide list of stakeholders for interviews. | Mike Neilsen
Solid Logix to try Docker Compose setup and report issues | SolidLogix Dev Team
Define repo structure (sub-project vs separate repo) by end of week | Team


***


## Bi-Weekly Status Meeting 5/27/25

CWMS Database Authorization Bi-Weekly Status Meeting 5/27/25

Core Meeting Metadata

topic | detail
-- | --
Meeting Title | CWMS Database Authorization Bi-Weekly Status Meeting 5/27/25
Date/Time | 5/27/25 11am EST/8am PST (note; this is off one day from normal cadence due to Federal Holiday on 5/26/25) 
Meeting Location | Virtual (Google Meet)
Meeting Remote Link information | See meeting Invite
Meeting Purpose | Bi-Weekly Status Meeting for CWMS Database Authorization Project

Meeting Agenda
1.	Review Open Action Items for Status and Completion
2.	Review Kanban Board Structure
3.	Discuss Overall plan of attack for Project
4.	Discuss Status of current Deliverables being worked
5.	General Discussion, Questions 

Meeting Invitees and Attendees
Invitee | Present? | Org
-- | -- | --
Michael Neilson | Y | USACE - HEC
Charles Graham| Y | USACE - HEC
Eric Novotny| Y | USACE - HEC
Fauwaz Hanbali| Y | USACE - HEC
Dave Kaplan | N | USACE - HEC
Matthew Fleming | N | USACE - HEC
Jorge Hassan | Y | SolidLogix
Milver Valenzuela | Y | SolidLogix
Todd Boss (host) | Y | SolidLogix
Ryan Cunningham| Y | SolidLogix
Christina Whitehead| Y | SolidLogix
Vairav Laxman| Y | SolidLogix
Raul Proenza| N | SolidLogix

Open Action Item discussion

Action Item | Assignee | Status | Completion Date
-- | -- | -- | --
HEC will share a ready database image, schema repo, and setup guides | HEC Team | Docker image provided in kickoff, complete | Done with 5/19/25 kickoff.  
HEC to grant GitHub repo access | HEC Team/Mike | We can clone repo, fork USACE repo.  One was private, now granted access to Ryan. Jorge and Vairav still need access. Mike sent emails to get things set up.  Anyone should be able to edit wiki on the CDA project. Todd specifically invited by Mike to  edit during Meeting; done | Done during 5/27/25 Meeting
Create DevNet SSO/rocket.chat accounts and Discourse action | HEC Team/Mike | Mike has informed internal Admin, not yet done.  When done, we’ll get emails to indicate as such. | <pending>
Solid Logix to send GitHub usernames and team email list to HEC | Todd Boss | Done, sent list of git usernames and emails to USACE team.  Jorge to re-send today to add one more developer during meeting | 5/20/25, 5/27/25 follow up done.
Schedule recurring Monday every two week meetings | Todd Boss | Done; scheduled one-off 5/27 meeting then every two-weeks cycle | 5/20/25
Mike to provide list of stakeholders for interviews. | Mike Neilsen | Mike sending email imminently during meeting | Sent 5/27/25.
Solid Logix to try Docker Compose setup and report issues | Solid Logix team | Ryan: done.  We have Docker compose done, now testing | 5/23/25
Define repo structure (sub-project vs separate repo) by end of week | Team | Mike suggests starting as a subproject of the data api.  Add it as a new directory in the existing repo.   | Decision made 5/27/25








Meeting Detailed notes


Highlights:

* The meeting centered on establishing the technical environment, onboarding procedures, and outlining collaboration methods.
* The technical team confirmed the successful setup of initial development tools, including a containerized local environment and access to foundational schema resources.
* Repositories and documentation relevant to the data API project were reviewed.
* A Kanban-based tracking model will be used for task management and milestone tracking.
* Early priorities include familiarization with the data API and associated UI planning.
* Billing practices were aligned to tracked deliverables and development progress.

Key Technical Notes:
* The system under development is a data-centric API supporting time series management and related operations.
* A pre-configured container image was made publicly available for bootstrapping local development.
* Development contributions will be managed within a shared repository, using GitHub Projects for coordination.
* A Swagger-based interface is available for exploring API functionality.
* Role-based access control (RBAC) and identity features are in progress but not mandatory for initial development.
* Versioning is managed at the data layer; endpoint URLs do not include version tokens.
* Time series endpoints are the first area of focus, followed by UI mockups aligned with planned access controls.

Action Items Discussion and Disposition
* Local environment and schema access confirmed by both teams.
* GitHub access permissions under review and being updated.
* Access to internal collaboration tools (e.g., chat, wiki) is being provisioned.
* Discussion underway on whether additional access to private repositories is needed.
* A shared Kanban board is being built to reflect active and upcoming tasks.
* A stakeholder list has been distributed via secure channel.
* Initial invoice to be drafted based on progress indicators tied to Kanban status.
* Project tooling permissions and access to be validated by developers.
* Local development is preferred for now; potential cloud environment needs will be reassessed.
* Contributors are encouraged to review shared documentation and example notebooks.


Action Items: New from this meeting

Action   item | Assignee
-- | --
Get Kanban fully populated with PWS tasks and subtasks | Todd Boss
Get billing process defined and ready to go | Milver, Todd
Confirm wiki/project edit capabilities just provided | Todd, Milver
Begin setting up Stakeholder interviews | Todd, Christina

***

## Bi-Weekly Status Meeting 6/9/25

CWMS Database Authorization Bi-Weekly Status Meeting 6/9/25

Core Meeting Metadata

topic | detail
-- | --
Meeting Title | CWMS Database Authorization Bi-Weekly Status Meeting 6/9/25
Date/Time | 6/9/25 11am EST/8am PST 
Meeting Location | Virtual (Google Meet)
Meeting Remote Link information | See meeting Invite
Meeting Purpose | Bi-Weekly Status Meeting for CWMS Database Authorization Project

Meeting Agenda
1.	Review Open Action Items for Status and Completion
2.	Review Kanban Board And Provide Updates on Epics and Tasks
3.	General Discussion, Questions 

Discussion to include:
- Local setup of API and DB working
- We are using Docker to run things locally
- We see the skeletal tables in the CWMS schemas
- We begun analysis of the API code base and are exploring solutions
- Current plan is to focus on RBAC + ABAC approach options; in a spike we need more down time to do research

Meeting Invitees and Attendees
Invitee | Present? | Org
-- | -- | --
Michael Neilson | Y | USACE - HEC
Charles Graham| Y | USACE - HEC
Eric Novotny| Y | USACE - HEC
Fauwaz Hanbali| N | USACE - HEC
Dave Kaplan | N | USACE - HEC
Matthew Fleming | N | USACE - HEC
Jorge Hassan | Y | SolidLogix
Milver Valenzuela | Y | SolidLogix
Todd Boss (host) | Y | SolidLogix
Ryan Cunningham| Y | SolidLogix
Christina Whitehead| Y | SolidLogix
Vairav Laxman| Y | SolidLogix
Raul Proenza| N | SolidLogix

Open Action Item discussion

Action Item | Assignee | Status | Completion Date
-- | -- | -- | --
Create DevNet SSO/rocket.chat accounts and Discourse action | HEC Team/Mike | Mike has informed internal Admin, not yet done.  When done, we’ll get emails to indicate as such.  6/9: Mike Escalating | Open
Confirm wiki edit capabilities  | Todd, Milver | Confirmed wiki editing going forward | Closed 5/28/25
Confirm project edit capabilities  | Todd, Milver |  Project config issues remain, resulting in use of outside Project for now.  Mike found issue, functionality restored, closing | Resolved 6/9/25
Get Kanban fully populated with PWS tasks and subtasks | Todd Boss | Kanban setup in SL project, moving forward | Done 6/4/25
Get billing process defined and ready to go | Milver, Todd | Done, first invoice generated | done 6/1/25
Begin setting up Stakeholder interviews | Todd, Christina | Christina created pre-survey and Skeleton, ready to schedule | Open



Meeting Detailed notes

Meeting Summary: Project Stakeholder Sync
Participants: USACE Representatives and Solid Logix Team

Highlights
Interview Preparation: 
- Solid Logix team developed a pre-interview survey and a structured interview guide to support upcoming stakeholder engagements. Approval from the agency is pending before scheduling begins.

Stakeholder Engagement Strategy:
- One-on-one interviews are preferred to maximize feedback.
- USACE will notify internal stakeholders; Solid Logix team will coordinate logistics and scheduling.
- An additional stakeholder was identified for inclusion.

Local Development Environment:
- Solid Logix team completed local environment setup using containerized deployment.
- A key gap identified: lack of seeded data for validating access control configurations.
- USACE agreed to provide example data in standard formats to support testing.

Technical Updates:
- Recent changes improved how access control is managed in the codebase.
- Test data injection via configuration files was recommended for local testing.
- Current logging mechanisms do not expose all session context details; enhancements are planned.
- Existing role enforcement is simplified, based on office-level permissions.

Security Model Planning:
- The team plans to use data from interviews and system analysis to inform design of candidate access models.
- Future tasks will include analyzing permissions and building hybrid RBAC/ABAC models.

Project and Repository Coordination:
- Issues related to project board alignment and permissions on the version control platform were resolved.
- Solid Logix team now has full access to submit and track issues.

Communication Logistics:
- Some email delivery issues were reported between the two organizations, potentially due to attachments or server configurations.
- Multiple recipients will now be CC’d to ensure communications are received.

Action Items

1. Resolve Communication Issues:
- Solid Logix team to resend key emails and include additional recipients.
- USACE team to investigate possible mail server filtering or quarantining.
- See open action item for Rocket accounts escalation

2. Initiate Stakeholder Interviews:
- Solid Logix team to send interview requests and begin scheduling.
- Survey form will be updated to capture respondent identity for correlation.
- Each interview will be scheduled as a one-on-one session (approx. 1 hour).

3. Seed Test Data:
- USACE to prepare and share a limited dataset for local testing of security and access control logic.
- Possible use of container-based utilities to automate loading of test data.

4. Repository and Task Tracking:
- Project issues and Kanban tasks will now be tracked under the correct repository.
- Access rights have been updated to allow task ownership and triage.

5. Next Phase Planning:
- Solid Logix team to begin dependency and use-case gathering immediately after interviews.
- Permission analysis and model design will follow based on insights gathered.


Action Items: New from this meeting

Action   item | Assignee
-- | --
USACE Seed Test Data | USACE Staff/Eric








***

## Bi-Weekly Status Meeting 6/23/25

CWMS Database Authorization Bi-Weekly Status Meeting 6/23/25

Core Meeting Metadata

topic | detail
-- | --
Meeting Title | CWMS Database Authorization Bi-Weekly Status Meeting 6/23/25
Date/Time | 6/23/25 11am EST/8am PST 
Meeting Location | Virtual (Google Meet)
Meeting Remote Link information | See meeting Invite
Meeting Purpose | Bi-Weekly Status Meeting for CWMS Database Authorization Project

Meeting Agenda
1.	Review Open Action Items for Status and Completion
2.	Review Kanban Board And Provide Updates on Epics and Tasks
3.	General Discussion, Questions 

Meeting Invitees and Attendees
Invitee | Present? | Org
-- | -- | --
Michael Neilson | Y | USACE - HEC
Charles Graham| Y | USACE - HEC
Eric Novotny| N-OOO | USACE - HEC
Fauwaz Hanbali| N | USACE - HEC
Dave Kaplan | N | USACE - HEC
Matthew Fleming | N | USACE - HEC
Jorge Hassan | N-conflict | SolidLogix
Milver Valenzuela | Y | SolidLogix
Todd Boss (host) | Y | SolidLogix
Ryan Cunningham | Y | SolidLogix
Christina Whitehead| Y | SolidLogix
Vairav Laxman| Y | SolidLogix
Raul Proenza| N | SolidLogix

Open Action Item discussion

Action Item | Assignee | Status | Completion Date
-- | -- | -- | --
Create DevNet SSO/rocket.chat accounts and Discourse action | HEC Team/Mike | Mike has informed internal Admin, not yet done.  When done, we’ll get emails to indicate as such.  6/9: Mike Escalating.  done 6/11, team confirming. | Done 6/11/25
Begin setting up Stakeholder interviews | Todd, Christina | Christina created pre-survey and Skeleton, ready to schedule, email config issue blocker resolved 6/11/25, emails sent and scheduling started | In progress 6/11/25; 1 done, 2 scheduled as of 6/23/25
USACE Seed Test Data | USACE Staff/Eric | Discussed 6/10/25, USACE actively working.  goal is something by 6/13/25 | Eric delivered 6/17
Resolve Email connectivity issues | Team | Emails not going through, SL diagnosed with USACE IT, discovered email MX/SPF record issue | resolved 6/11/25



Meeting Detailed notes

Summary

The team reviewed progress on test data implementation, stakeholder interviews, logging infrastructure, and auditing controls. Solid Logix provided updates on data loading and container compatibility. USACE participants discussed database auditing design choices, API access limitations, and evolving stakeholder interview strategies. Logging framework gaps and the need for structured telemetry were acknowledged. Invoicing processes were clarified. The meeting was collaborative and forward-looking, with early technical validation supporting downstream access control analysis.

Technical Insights
- Test Data Branch & Execution (Solid Logix):
- Seed data is being loaded from the feature/data-initialization branch, which builds on develop.
- Jupyter Notebooks are present in the branch but have not yet been reviewed.
- Execution is being validated through docker compose up against a clean environment.

Docker/Podman Compatibility (Solid Logix):
- Docker Compose files are confirmed to run equivalently in Podman Compose.
- This ensures interoperability across environments used by different developers (e.g., Docker vs. Podman).

Stack Initialization Quirk (Solid Logix):
- The data-api occasionally starts too early in the stack, requiring a manual restart.
- While not currently observed in Vairavan's setup, additional testing (e.g., hot reload scenarios) is underway.

DB Schema and VPD Integration (Solid Logix + USACE):
- Seed data integration is essential to support upcoming VPD policy testing.
- Visibility of role-based restrictions and schema alignment depend on successful test data deployment.

Logging Infrastructure (USACE):
- Google Flogger and Tomcat backend are used but do not support structured logging effectively.
- A future upgrade to a more robust logging system is under consideration but currently low priority.
- Access Control & Embargo Considerations

API Usage Observability (USACE):
- Access logs often lack originating IP addresses due to multiple proxy layers.
- Some API usage occurs in district-local instances outside central observability.
- Prometheus logging is being piloted in dev environments, with plans to capture office-level data context.

Oracle Auditing Policy (USACE):
- SELECT auditing is disabled to prevent performance degradation.
- Destructive operations (INSERT/UPDATE/DELETE) are typically logged.
- Some districts may not have full audit enablement despite policy assumptions.

Data Embargo Enforcement (USACE):
- A 10-day embargo is in place for certain operational data (e.g., power plant flows).
- Embargoes are policy-driven and enforced through memorandums of understanding, not technical restrictions.
- Some district-specific datasets may be withheld for commercial purposes.

Stakeholder Interviews Current Status (Solid Logix):
- One interview completed. Two more scheduled.
- Survey resends are planned to boost participation.
- Persona Mapping & Permission Gap Analysis (Solid Logix):
- Interview insights will inform future persona documentation and permission role design.

Participant Suggestions (USACE):
- Emphasis placed on including non-technical and power users to balance perspectives.
- External heavy API users such as NOAA were recommended for interview outreach.
- GitHub commit metadata (e.g., TVA contributors) may help identify further stakeholders.


Action Items: New from this meeting

Action   item | Assignee
-- | --
Mike Would like to see RFC progress | Jorge/SL dev team
Invoicing process changed | Mike & Milver


***

## Bi-Weekly Status Meeting 7/7/25

CWMS Database Authorization Bi-Weekly Status Meeting 7/7/25

Core Meeting Metadata

topic | detail
-- | --
Meeting Title | CWMS Database Authorization Bi-Weekly Status Meeting 7/7/25
Date/Time | 7/7/25 11am EST/8am PST 
Meeting Location | Virtual (Google Meet)
Meeting Remote Link information | See meeting Invite
Meeting Purpose | Bi-Weekly Status Meeting for CWMS Database Authorization Project

Meeting Agenda
1.	Review Open Action Items for Status and Completion
2.	Review Kanban Board And Provide Updates on Epics and Tasks
3.	General Discussion, Questions 

Meeting Invitees and Attendees
Invitee | Present? | Org
-- | -- | --
Michael Neilson | Y | USACE - HEC
Charles Graham| Y | USACE - HEC
Eric Novotny| Y | USACE - HEC
Fauwaz Hanbali| N | USACE - HEC
Dave Kaplan | N | USACE - HEC
Matthew Fleming | N | USACE - HEC
Jorge Hassan | Y | SolidLogix
Milver Valenzuela | Y | SolidLogix
Todd Boss (host) | Y | SolidLogix
Ryan Cunningham | Y | SolidLogix
Christina Whitehead| Y | SolidLogix
Vairav Laxman| Y | SolidLogix
Raul Proenza| N | SolidLogix

Open Action Item discussion

Action Item | Assignee | Status | Completion Date
-- | -- | -- | --
Mike Would like to see RFC progress | Jorge/SL dev team | Reviewed during 7/7 status meeting | 7/7/25
Invoicing process changed | Mike & Milver | Resolved with invoice pmt success | 7/1/25


Meeting Detailed notes

Administrative Updates/Action Item resolution:
- Invoicing issues have been resolved successfully; the first payment was confirmed received.
- Discussed potential updates to the Request for Comment (RFC) process.

Technical Progress:
- The database and schema analysis, including Virtual Private Database (VPD), is progressing well with successful installation and initial data analysis.
- The team requested clarification on VPD behavior and received guidance regarding office-based data segregation.

Stakeholder Interviews:
- Completed five stakeholder interviews covering technical and end-user perspectives, gaining substantial insights.
- Plans to follow up with additional stakeholders and begin detailed persona development based on insights gathered.
- Highlighted important user workflow differences between GUI-driven users and more technical, database-oriented users.

Proposed Architectural Changes (RFC Discussion):
- Proposal to introduce a middleware (authorization service layer) ahead of the existing API to handle authorization and caching, minimizing changes to the current API implementation.
- Discussed adopting an in-memory policy engine (Open Policy Agent - OPA) and a transparent proxy pattern.
- Emphasized performance considerations, caching mechanisms, and minimal API code modification to facilitate future migrations.
- General positive reception by all stakeholders regarding the architectural proposal.

Next Steps:
- Prepare and submit the RFC document formally to stakeholders for review and feedback.
- Schedule a dedicated technical discussion meeting, tentatively planned for the week of the 21st.
- Begin consolidating insights from stakeholder interviews and technical analyses into structured documentation to inform solution designs.

Action Items:

Administrative:
- Confirm ongoing success of invoicing processes.

Technical:
- Provide guidance on specific users and API behaviors related to VPD for clearer analysis and testing.
- Finalize and submit the RFC document outlining the proposed middleware and authorization changes.

Stakeholder Interviews:
- Continue scheduling and conducting remaining stakeholder interviews.
- Follow up with stakeholders who have not yet responded.

Documentation and Analysis:
- Schedule internal sessions to integrate interview insights and technical analyses into formal documentation.
- Prepare structured persona definitions and use-case scenarios based on interviews.

Future Technical Discussions:
- Arrange detailed RFC and architecture discussion meeting post-RFC submission for stakeholder validation and approval.



Action Items: New from this meeting

Action   item | Assignee
-- | --
Iterate internally on RFC | SolidLogix Team
Set up 1st Dev Meeting to review RFC | Todd Boss
Create ADR from RFC content and discussions| Vaira
Setup internal meeting to combine role findings from interviews and analysis| Todd Boss



***


## Bi-Weekly Status Meeting 7/21/25

CWMS Database Authorization Bi-Weekly Status Meeting 7/21/25

Core Meeting Metadata

topic | detail
-- | --
Meeting Title | CWMS Database Authorization Bi-Weekly Status Meeting 7/21/25
Date/Time | 7/21/25 11am EST/8am PST 
Meeting Location | Virtual (Google Meet)
Meeting Remote Link information | See meeting Invite
Meeting Purpose | Bi-Weekly Status Meeting for CWMS Database Authorization Project

Meeting Agenda
1.	Review Open Action Items for Status and Completion
2.	Review Kanban Board And Provide Updates on Epics and Tasks
3.	General Discussion, Questions 

Meeting Invitees and Attendees
Invitee | Present? | Org
-- | -- | --
Michael Neilson | Y | USACE - HEC
Charles Graham| Y | USACE - HEC
Eric Novotny| Y | USACE - HEC
Fauwaz Hanbali| N | USACE - HEC
Dave Kaplan | N | USACE - HEC
Matthew Fleming | N | USACE - HEC
Jorge Hassan | Y | SolidLogix
Milver Valenzuela | Y | SolidLogix
Todd Boss (host) | Y | SolidLogix
Ryan Cunningham | Y | SolidLogix
Christina Whitehead| Y | SolidLogix
Vairav Laxman| Y | SolidLogix
Raul Proenza| N | SolidLogix

Open Action Item discussion

Action Item | Assignee | Status | Completion Date
-- | -- | -- | --
Set up 1st Dev Meeting to review RFC | Todd Boss & Team | Open; waiting for SolidLogix internal discussions | --



Meeting Detailed notes

Agenda & Status Updates
- Quickly reviewed outstanding action items and current Kanban board progress.
- Confirmed that most Phase 1 tasks (interviews, database analysis, code inventory) are on track.

RFC (Authorization Middleware)
- The draft RFC has been posted to the project wiki for government review.
- Discussion of where the proxy/OPA code should live (separate TypeScript repo vs. existing CDA repo).
- Plan to capture deeper design decisions in standalone ADRs once RFC feedback is received.
- Government team to review and comment on the high-level architecture and technology choices.

Tech Stack Rationale
- Reaffirmed choice of TypeScript + Fastify proxy over Go/Rust based on team expertise, hot-reload velocity, and acceptable performance.
- Acknowledged potential for future Rust/Go modules if ultra-low-latency demands arise.

Interview Progress
- Completed 8–9 stakeholder interviews spanning Army Corps, NOAA, and cloud-migration teams.
- Gathering final “dam operator” persona remains; once secured, interview phase will close.
- Consolidation of all findings into a unified use-case and gap-analysis document is underway.

Next Steps & Roadmap
- Government to provide RFC comments via wiki PR.
- Move RFC content to a dedicated wiki page for easier line-by-line review.
- Schedule and conduct the final dam-operator interview.
- Finalize interview summary and gap analysis document.
- Draft ADRs for proxy pattern, caching strategy, and policy management.
- Align on Phase 1 deliverables scope and funding before entering detailed design.

Action Items

Government Team
- Review the RFC in the wiki and submit feedback.
- Suggest names for the final dam-operator interview.

Contractor Team
- Relocate RFC to its own wiki page and open a PR for comments.
- Coordinate and conduct the remaining persona interview.
- Compile all interview insights into a consolidated summary.
- Prepare ADRs covering each core design component.
- Confirm Phase 1 scope and update the Kanban board accordingly.




***

## Bi-Weekly Status Meeting 8/4/25

CWMS Database Authorization Bi-Weekly Status Meeting 8/4/25

Core Meeting Metadata

topic | detail
-- | --
Meeting Title | CWMS Database Authorization Bi-Weekly Status Meeting 8/4/25
Date/Time | 8/4/25 11am EST/8am PST 
Meeting Location | Virtual (Google Meet)
Meeting Remote Link information | See meeting Invite
Meeting Purpose | Bi-Weekly Status Meeting for CWMS Database Authorization Project

Meeting Agenda
1.	Review Open Action Items for Status and Completion
2.	Review Kanban Board And Provide Updates on Epics and Tasks
3.	General Discussion, Questions 

Meeting Invitees and Attendees
Invitee | Present? | Org
-- | -- | --
Michael Neilson | Y | USACE - HEC
Charles Graham| Y | USACE - HEC
Eric Novotny| -- | USACE - HEC
Fauwaz Hanbali| -- | USACE - HEC
Dave Kaplan | N | USACE - HEC
Matthew Fleming | N | USACE - HEC
Jorge Hassan | Y | SolidLogix
Milver Valenzuela | Y | SolidLogix
Todd Boss (host) | Y | SolidLogix
Ryan Cunningham | Y | SolidLogix
Christina Whitehead| Y | SolidLogix
Vairav Laxman| Y | SolidLogix
Raul Proenza| N | SolidLogix

Open Action Item discussion

Action Item | Assignee | Status | Completion Date
-- | -- | -- | --
Set up 1st Dev Meeting to review RFC | Todd Boss & Team | Open; waiting for USACE signoff on RFC mods. | --
Relocate RFC to its own wiki page and open a PR for comments. | Todd Boss & Vaira | tbd | tbd
Review the RFC in the wiki and submit feedback. | Mike and team | tbd | tbd
Suggest names for the final dam-operator interview. | Charles | Done, and interview task done. | 7/22/25
Compile all interview insights into a consolidated summary. | SLX team | Interview artifacts collected on internal SLX site as we went, findings documented in Use case task to be included in Task 2 deliverable. | 7/28/25
Prepare ADRs covering each core design component. | SLX team | On hold until Task 3 commences. | tbd


Meeting Detailed notes
- tbd
- tbd


Action Items: New from this meeting

Action   item | Assignee
-- | --



***





