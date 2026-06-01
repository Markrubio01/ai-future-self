# Requirements Document

## Introduction

Future Self AI is an AI-powered personal growth platform built inside the existing Next.js application at `future-self-ai/`. The product helps users bridge the gap between their current actions and their future goals through AI coaching, structured reflection, habit tracking, and data visualization. The core differentiator is the "Future Self": a Gemini-powered conversational agent that speaks to the user as a warm, emotionally aware version of their future self (or a Best Friend, Older Brother, Older Sister, Mentor, or Coach, depending on onboarding preferences).

The platform is composed of an authenticated single-page-style application shell (persistent side navigation on desktop, bottom navigation on mobile) wrapping feature areas: Dashboard, Chat, Goals, Routines, Journal, Progress, Insights, Notifications, Future Self Profile, and Settings. New users pass through a behavioral, scenario-based onboarding wizard that infers personality traits without asking direct personality-label questions, then synthesizes a personalized Future Self persona, suggested goals, and proposed routines.

The visual design, layout, components, typography, spacing, navigation, states, interactions, and responsive behavior are defined by the design source in `stitch_future_self_vision/` (DESIGN.md plus per-screen `code.html` and `screen.png` files). Those files are the source of truth for the user interface. This document specifies the functional and non-functional behavior required to build the entire application from the specification.

The technology context (for awareness; requirements remain implementation-agnostic where possible) is: Next.js App Router, React, TypeScript, Tailwind CSS, Shadcn UI, Lucide React, Framer Motion, React Hook Form, Zod, TanStack Query, Next.js Route Handlers and Server Actions, and Supabase as the data and API platform. Supabase provides the application's PostgreSQL database (with Row Level Security), Supabase Auth for authentication, and Supabase Storage for files such as profile photos. Server-side data access happens through the Supabase client and server SDKs invoked from Next.js Route Handlers and Server Actions; if an object-relational mapper is used, it connects to Supabase's PostgreSQL database. AI generation uses Google Gemini. The runtime target is local development and local hosting: the application runs on the developer's local machine and is not deployed to AWS or other cloud hosting. Secrets and keys (the Supabase project URL and keys, the Google Gemini API key, and the Google OAuth credentials) are provided through local environment configuration.

## Glossary

- **System**: The complete Future Self AI web application, including its frontend, backend route handlers, server actions, and persistence layers.
- **User**: An authenticated person using the platform to pursue personal growth.
- **Visitor**: An unauthenticated person who has not signed in or has no active session.
- **Future_Self**: The AI persona that communicates with the User in the first person as a version of the User's future self or a chosen relationship archetype.
- **Authentication_Service**: The subsystem responsible for registration, login, session management, OAuth, and password recovery, backed by Supabase Auth.
- **Supabase_Platform**: The backend data and API platform that provides the application's PostgreSQL database, authentication, and file storage. It comprises the Supabase_Database, Authentication_Service (Supabase Auth), and Supabase_Storage.
- **Supabase_Database**: The Supabase-hosted PostgreSQL database that persists all User data, with Row Level Security enforcing per-User data scoping.
- **Row_Level_Security**: The PostgreSQL Row Level Security policies in the Supabase_Database that restrict each database row to the User that owns it.
- **Supabase_Storage**: The Supabase object storage subsystem used to store User files such as profile photos.
- **Local_Environment**: The developer's local machine on which the System runs, including local environment configuration that supplies secrets and keys.
- **Onboarding_Wizard**: The multi-step setup flow at `/setup` that collects behavioral and scenario-based input and produces a personality profile and a generated Future Self.
- **Personality_Engine**: The subsystem that derives personality traits from Onboarding_Wizard responses and ongoing User behavior.
- **Memory_System**: The subsystem that stores, categorizes, and retrieves the Future_Self's memories across defined memory types.
- **Memory_Type**: A category of stored memory. Defined types are: Long-Term, Short-Term, Conversation, Goal, Routine, Journal, Mood, Motivation, Comfort, Relationship, Progress, and Insight.
- **Future_Self_Engine**: The Gemini-powered subsystem that assembles context, constructs prompts, generates Future_Self responses, and applies response rules.
- **Persona_Engine**: The subsystem that defines and applies the Future_Self's relationship archetype, communication style, and tone weights.
- **Recommendation_Engine**: The subsystem that produces suggested goals, routines, and optimizations from User data.
- **Reflection_Engine**: The subsystem that produces periodic summaries, weekly and monthly reviews, and behavioral insights from User data.
- **Notification_Engine**: The subsystem that generates, schedules, and delivers notifications and reminders.
- **Chat_Interface**: The conversational UI at `/chat` for real-time interaction with the Future_Self.
- **Goal_Tracker**: The subsystem and UI at `/goals` and `/goals/[id]` for creating and managing Goals and Milestones.
- **Goal**: A long-term objective with a title, description, category, priority, deadline, progress, status, and Milestones.
- **Milestone**: A discrete, checkable sub-objective belonging to a Goal.
- **Routine_Tracker**: The subsystem and UI at `/routines` for creating and managing Routines.
- **Routine**: A recurring habit with a title, description, frequency, reminder time, status, and completion history.
- **Journal**: The subsystem and UI at `/journal` for daily reflection entries and mood logging.
- **Journal_Entry**: A dated reflection record containing a mood selection and reflection-prompt responses.
- **Mood**: A User-selected emotional state recorded as part of a Journal_Entry or dashboard check-in.
- **Progress_Analytics**: The subsystem and UI at `/progress` that visualizes quantitative growth metrics.
- **KPI**: A key performance indicator displayed on Progress_Analytics, such as Consistency Score, Completion Rate, Goals Achieved, or Current Streak.
- **Insights_Engine**: The subsystem and UI at `/insights` that presents AI-driven behavioral synthesis, predictive growth, and behavior discovery.
- **Dashboard**: The subsystem and UI at `/dashboard` providing a daily overview of activity and progress.
- **Settings_Manager**: The subsystem and UI at `/settings` with Profile, Appearance, Privacy, and AI Personality sections.
- **Navigation_Shell**: The shared layout providing desktop side navigation, mobile bottom navigation, top app bar, and a floating chat action button.
- **Streak**: The count of consecutive days on which a User completed at least the minimum required tracked activity.
- **Tone_Weight**: A numeric value (1 to 100) representing the User's preference along a communication spectrum (for example, Supportive to Tough).
- **Design_Source**: The files in `stitch_future_self_vision/`, treated as the authoritative specification of UI layout, components, and behavior.

## Requirements

### Requirement 1: Marketing Landing Page

**User Story:** As a Visitor, I want a landing page that explains Future Self AI and lets me start, so that I can decide to create an account or sign in.

#### Acceptance Criteria

1. WHEN a Visitor navigates to the route `/`, THE System SHALL display the landing page rendering the brand identity, value proposition, and primary calls to action defined in the Design_Source.
2. THE Landing_Page SHALL provide a control that navigates the Visitor to the route `/register`.
3. THE Landing_Page SHALL provide a control that navigates the Visitor to the route `/login`.
4. WHEN an authenticated User navigates to the route `/`, THE System SHALL redirect the User to the route `/dashboard`.
5. THE Landing_Page SHALL render the visual styling, typography, spacing, and responsive behavior specified in the Design_Source.

### Requirement 2: User Registration

**User Story:** As a Visitor, I want to create an account, so that I can begin using the platform with my own private data.

#### Acceptance Criteria

1. WHEN a Visitor navigates to the route `/register`, THE System SHALL display the registration form with fields for Full Name, Email Address, Password, and Confirm Password, matching the Design_Source.
2. WHILE a Visitor types a password in the registration form, THE Authentication_Service SHALL display a password-strength indicator that updates to reflect the password length and character composition.
3. WHEN a Visitor submits the registration form with a valid name, a syntactically valid email, a password of at least 8 characters, and a matching confirmation, THE Authentication_Service SHALL create a new User account with a securely hashed password.
4. IF a Visitor submits the registration form with an email that is already registered, THEN THE Authentication_Service SHALL reject the submission and display a message indicating the email is already in use.
5. IF a Visitor submits the registration form with a password shorter than 8 characters, THEN THE Authentication_Service SHALL reject the submission and display a validation message identifying the password field.
6. IF a Visitor submits the registration form with a confirmation value that does not match the password, THEN THE Authentication_Service SHALL reject the submission and display a validation message identifying the confirmation field.
7. WHERE the registration form requires acceptance of the Terms of Service and Privacy Policy, THE Authentication_Service SHALL reject submission until the Visitor accepts those terms.
8. WHEN a Visitor selects the "Continue with Google" control, THE Authentication_Service SHALL initiate Google OAuth authentication.
9. WHEN registration completes successfully for a User who has not completed onboarding, THE System SHALL redirect the User to the route `/setup`.
10. THE registration page SHALL provide a control that navigates the Visitor to the route `/login`.

### Requirement 3: User Login

**User Story:** As a User, I want to sign in, so that I can access my private growth data and Future Self.

#### Acceptance Criteria

1. WHEN a Visitor navigates to the route `/login`, THE System SHALL display the login form with fields for Email Address and Password and a "Remember Me" option, matching the Design_Source.
2. WHEN a Visitor submits the login form with credentials matching an existing User account, THE Authentication_Service SHALL establish an authenticated session for that User.
3. IF a Visitor submits the login form with credentials that do not match any User account, THEN THE Authentication_Service SHALL reject the attempt and display a message indicating the email or password is incorrect.
4. WHERE the "Remember Me" option is selected, THE Authentication_Service SHALL extend the session lifetime beyond the default browser-session duration.
5. WHEN a Visitor selects the "Continue with Google" control on the login page, THE Authentication_Service SHALL initiate Google OAuth authentication.
6. WHEN a Visitor selects the "Forgot Password?" control, THE Authentication_Service SHALL begin the password-recovery flow.
7. WHEN login completes successfully for a User who has completed onboarding, THE System SHALL redirect the User to the route `/dashboard`.
8. WHEN login completes successfully for a User who has not completed onboarding, THE System SHALL redirect the User to the route `/setup`.
9. THE login page SHALL provide a control that navigates the Visitor to the route `/register`.

### Requirement 4: Session Management and Route Protection

**User Story:** As a User, I want my session and private routes protected, so that only I can access my data.

#### Acceptance Criteria

1. IF a Visitor requests any route other than `/`, `/login`, or `/register`, THEN THE Authentication_Service SHALL redirect the Visitor to the route `/login`.
2. WHILE a User has an active authenticated session, THE Authentication_Service SHALL associate every data request with that User's identity.
3. WHEN a User signs out, THE Authentication_Service SHALL terminate the session and redirect the User to the route `/login`.
4. THE Authentication_Service SHALL scope every Goal, Routine, Journal_Entry, Mood, memory, and setting to the owning User.
5. THE Supabase_Database SHALL enforce per-User data scoping through Row_Level_Security policies so that each database row is accessible only to the User that owns it.
6. IF an authenticated User requests a resource owned by a different User, THEN THE System SHALL deny the request and return an authorization error.
7. WHEN an authenticated User who has not completed onboarding requests any authenticated feature route other than `/setup`, THE System SHALL redirect the User to the route `/setup`.

### Requirement 5: Onboarding Wizard Flow and Navigation

**User Story:** As a new User, I want a guided multi-step setup, so that the Future Self can learn who I am before coaching me.

#### Acceptance Criteria

1. WHEN a User navigates to the route `/setup`, THE Onboarding_Wizard SHALL present a sequence of steps covering identity and self-perception, life-handling patterns, motivation and drive, care and understanding, personal story, and future vision, matching the Design_Source.
2. THE Onboarding_Wizard SHALL display a step progress indicator showing the current step number and total number of steps.
3. WHEN a User advances from a step, THE Onboarding_Wizard SHALL persist that step's responses to the User's profile before presenting the next step.
4. WHEN a User selects the previous-step control, THE Onboarding_Wizard SHALL return to the prior step with the User's previously entered responses preserved.
5. WHEN a User selects the save-draft control, THE Onboarding_Wizard SHALL persist all responses entered so far and allow the User to resume onboarding later from the saved state.
6. WHILE the Onboarding_Wizard is active, THE Navigation_Shell SHALL suppress the side navigation and bottom navigation so the User remains focused on the setup flow.
7. WHEN a User completes the final onboarding step, THE Onboarding_Wizard SHALL submit all collected responses to the Personality_Engine and Future_Self_Engine for generation.
8. THE Onboarding_Wizard SHALL render the layouts, controls, selection states, and responsive behavior of each setup step as specified in the Design_Source.

### Requirement 6: Onboarding Identity and Self-Perception Step

**User Story:** As a new User, I want to share who I am and how I show up, so that the Future Self understands my personality without being asked direct personality labels.

#### Acceptance Criteria

1. THE Onboarding_Wizard SHALL collect the User's legal name and preferred name on the identity step.
2. THE Onboarding_Wizard SHALL present scenario-based single-select questions (for example, how the User enters a room and how the User spends a free Saturday) using selectable cards as specified in the Design_Source.
3. THE Onboarding_Wizard SHALL present open-text reflection prompts about how the User is misunderstood and what makes the User feel most like themselves.
4. THE Onboarding_Wizard SHALL present a multi-select set of interest topics rendered as selectable chips.
5. WHEN a User selects a single-select scenario card, THE Onboarding_Wizard SHALL mark only that card as selected within its question group.
6. WHEN a User toggles an interest chip, THE Onboarding_Wizard SHALL toggle that chip's selected state independently of other chips.

### Requirement 7: Onboarding Life-Handling Step

**User Story:** As a new User, I want to describe how I react to life situations, so that the Future Self can tailor its guidance to my cognitive and emotional patterns.

#### Acceptance Criteria

1. THE Onboarding_Wizard SHALL present scenario-based single-select reaction questions covering social response, response to criticism, and self-talk after a mistake, as specified in the Design_Source.
2. THE Onboarding_Wizard SHALL present multi-select questions for how the User behaves when overwhelmed and what causes the User's worst days.
3. THE Onboarding_Wizard SHALL present a single-select question identifying which part of the growth journey the User finds hardest, with options for starting, staying consistent, finishing, and believing it is possible.
4. WHEN a User makes a single-select choice within a question group, THE Onboarding_Wizard SHALL retain only the most recent choice for that group.

### Requirement 8: Onboarding Motivation Step

**User Story:** As a new User, I want to express what drives me and what stops me, so that the Future Self can motivate me in a way that resonates.

#### Acceptance Criteria

1. THE Onboarding_Wizard SHALL present single-select questions on what initiates action for a difficult task and what feels best after an achievement.
2. THE Onboarding_Wizard SHALL present a multi-select question for friction points that usually stop the User, including options for overthinking, fear, distractions, burnout, procrastination, and lack of clarity.
3. THE Onboarding_Wizard SHALL present a single-select question on what helps when the User loses motivation.
4. THE Onboarding_Wizard SHALL present a single-select motivation-message preference with example phrasings (for example, compassionate versus stoic) as specified in the Design_Source.

### Requirement 9: Onboarding Care and Understanding Step

**User Story:** As a new User, I want to explain how to comfort and support me, so that the Future Self speaks to me in my emotional language.

#### Acceptance Criteria

1. THE Onboarding_Wizard SHALL present a multi-select question for what helps the User recover from a very bad day.
2. THE Onboarding_Wizard SHALL present a single-select question for what the User needs when overwhelmed, with options for actionable solutions, pure validation, perspective shift, and gentle silence.
3. THE Onboarding_Wizard SHALL collect open-text responses for words that make the User feel understood and words that never help.
4. THE Onboarding_Wizard SHALL present a single-select question for what the Future_Self should do when it detects that the User is emotionally exhausted.

### Requirement 10: Onboarding Story Step

**User Story:** As a new User, I want to tell my personal story privately, so that the Future Self understands the landscape of my heart.

#### Acceptance Criteria

1. THE Onboarding_Wizard SHALL present open-text prompts for the current challenge the User is fighting, something difficult the User has overcome, what the User is proud of, what the User wishes people understood, and what the User fears might happen if nothing changes.
2. THE Onboarding_Wizard SHALL indicate that the story step is a private reflection space, as specified in the Design_Source.
3. THE Onboarding_Wizard SHALL accept empty optional story responses and allow the User to proceed to the next step.

### Requirement 11: Onboarding Future Vision and Persona Selection Step

**User Story:** As a new User, I want to describe my future vision and choose how my Future Self relates to me, so that the generated persona matches my needs.

#### Acceptance Criteria

1. THE Onboarding_Wizard SHALL present open-text vision prompts for one year ahead, five years ahead, future habits, problems solved, future weekends, and future stress handling.
2. THE Onboarding_Wizard SHALL collect an open-text message that the Future_Self should never forget about the User.
3. THE Onboarding_Wizard SHALL present a relationship-type selection allowing the User to choose how the Future_Self relates to them, including Future You, Best Friend, Older Brother, Older Sister, Mentor, and Coach.
4. THE Onboarding_Wizard SHALL present a communication-style selection (for example, Gentle and Supportive, Direct and Challenging, Tough Love).
5. WHEN a User selects a relationship type, THE Onboarding_Wizard SHALL mark only that relationship type as selected.
6. WHEN a User submits the final vision step, THE Onboarding_Wizard SHALL transition to the Future Self generation state.

### Requirement 12: Future Self Generation

**User Story:** As a new User, I want my Future Self synthesized from my answers, so that I can meet and accept the persona that will guide me.

#### Acceptance Criteria

1. WHEN onboarding responses are submitted for generation, THE Future_Self_Engine SHALL display a generation progress state with animated status messages, as specified in the Design_Source.
2. WHEN generation completes, THE Future_Self_Engine SHALL present the synthesized Future_Self including an archetype name, relationship type, communication style, motivation style, comfort style, and a core persona insight.
3. WHEN generation completes, THE Recommendation_Engine SHALL present a set of suggested Goals and proposed Routines derived from the User's onboarding responses.
4. WHEN a User selects "Accept Future Self", THE System SHALL persist the generated persona, mark onboarding as complete, and redirect the User to the route `/dashboard`.
5. WHEN a User selects "Regenerate", THE Future_Self_Engine SHALL produce a new synthesized Future_Self from the same onboarding responses.
6. WHEN a User selects "Edit Answers", THE Onboarding_Wizard SHALL return the User to the onboarding steps with previously entered responses preserved.
7. IF the Future_Self_Engine fails to generate a persona, THEN THE System SHALL display an error state and allow the User to retry generation.

### Requirement 13: Personality Trait Derivation

**User Story:** As a User, I want my traits inferred from my behavior rather than direct labels, so that the Future Self reflects my real patterns.

#### Acceptance Criteria

1. WHEN the Onboarding_Wizard submits responses, THE Personality_Engine SHALL derive values for Social Energy, Confidence, Emotional Sensitivity, Stress Response, Motivation Style, Comfort Style, Discipline Level, Consistency Level, Communication Preference, Relationship Preference, Reward Preference, Burnout Indicators, and Recovery Methods.
2. THE Personality_Engine SHALL derive each trait from the scenario-based and behavioral responses without presenting direct personality-label questions to the User.
3. THE Personality_Engine SHALL persist the derived trait profile as part of the User's persona data.
4. WHEN new User behavior data accumulates over time, THE Personality_Engine SHALL update the derived trait profile to reflect the additional data.
5. THE Personality_Engine SHALL make the derived trait profile available to the Future_Self_Engine, Persona_Engine, Recommendation_Engine, and Reflection_Engine.

### Requirement 14: Supabase Data and API Platform

**User Story:** As a User, I want my data and account managed through a unified backend platform, so that my information is stored securely and remains private to me.

#### Acceptance Criteria

1. THE System SHALL use the Supabase_Platform as the data and API platform for persistence, authentication, and file storage.
2. THE System SHALL persist all User data, including Goals, Routines, Journal_Entries, Moods, memories, persona data, and settings, in the Supabase_Database.
3. WHEN the System reads or writes User data on the server, THE System SHALL access the Supabase_Database through the Supabase client or server SDK invoked from Next.js Route Handlers or Server Actions.
4. WHEN a User uploads a profile photo that is in a supported image format (PNG, JPEG, or WebP) and no larger than 5 MB, THE System SHALL store the uploaded file in Supabase_Storage and associate it with the uploading User's profile.
5. WHEN the System generates a Future_Self response, THE Future_Self_Engine SHALL use Google Gemini for generation.
6. IF a User attempts to upload a profile photo that exceeds 5 MB or is not in a supported image format (PNG, JPEG, or WebP), THEN THE System SHALL reject the upload, retain the User's existing profile photo, and display an error message identifying the file constraint that was violated.
7. THE System SHALL restrict access to each User's files stored in Supabase_Storage to the owning User, consistent with the Row_Level_Security scoping applied to the Supabase_Database.
8. IF the Future_Self_Engine fails to generate a Future_Self response using Google Gemini, THEN THE System SHALL display an error indication and allow the User to retry the request.

### Requirement 15: Local Runtime and Environment Configuration

**User Story:** As a developer, I want the application to run locally with secrets supplied by environment configuration, so that I can develop and operate it on my own machine without cloud deployment.

#### Acceptance Criteria

1. THE System SHALL run as a locally hosted process served over a local network interface, and SHALL NOT require AWS or other cloud hosting to operate.
2. WHEN the System starts, THE System SHALL read the Supabase project URL, the Supabase keys, the Google Gemini API key, and the Google OAuth credentials from the local environment configuration of the Local_Environment.
3. IF a required environment configuration value is absent or empty at startup, THEN THE System SHALL halt startup without serving requests and report a configuration error naming each absent or empty value.
4. WHEN all required environment configuration values are present and non-empty at startup, THE System SHALL complete startup and begin serving requests in the Local_Environment.
