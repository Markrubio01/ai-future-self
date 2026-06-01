# Future Self AI - Technical Documentation

## Project Overview
**Future Self AI** is a high-fidelity, AI-driven growth and productivity platform designed to help users bridge the gap between their current actions and their future goals through guided coaching, reflection, and data visualization.

---

## Technical Stack
- **Frontend Framework**: Next.js (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS (Utility-first styling, Glassmorphism effects)
- **Icons**: Google Material Symbols (Rounded)
- **Typography**: Geist (Sans-serif)
- **State Management**: React Hooks (useState, useEffect, useMemo)
- **Animations**: CSS Transitions, Transforms, and Tailwind Animation Utilities
- **Theme**: Light Mode (Primary: #6366f1 Indigo)

---

## Page Documentation

### 1. Dashboard (`{{DATA:SCREEN:SCREEN_21}}`)
The central hub for daily activity and progress overview.
- **Functionality**: Summarizes active goals, today's routines, and recent insights.
- **Key Fields**:
    - `Morning Message`: An AI-generated motivational quote from "Future Alex".
    - `Completion Ring`: Visual representation of today's total task completion (75%).
    - `Active Goals`: List showing progress bars for specific objectives (e.g., Master AI Engineering).
    - `Today's Routines`: Checklist for daily habits (Meditation, Deep Work, etc.).
- **Interactions**:
    - `Start Morning Routine`: Initiates the guided habit flow.
    - `Daily Intention`: Opens a modal to set the day's focus.
    - `Edit Routines`: Navigates to the Routines management page.
    - `Read full entry`: Navigates to the specific Journal entry details.

### 2. Future Self Chat (`{{DATA:SCREEN:SCREEN_10}}`)
Interactive AI coaching interface with "Elara".
- **Functionality**: Real-time conversation with a digital mentor for guidance and mental resets.
- **Key Fields**:
    - `Chat Window`: Scrollable history of messages with distinct user (Blue) and AI (Pink) bubbles.
    - `Message Input`: Text field for manual user input.
    - `Quick Replies`: Buttons for common intents like "Review my progress" or "Motivate me".
- **Interactions**:
    - `Microphone Icon`: Voice-to-text input.
    - `Send Button`: Submits the current message.
    - `Quick Reply Buttons`: Automatically sends a pre-defined prompt to Elara.

### 3. Mission Board / Goals (`{{DATA:SCREEN:SCREEN_17}}`)
High-level strategic planning and objective tracking.
- **Functionality**: Categorizes and monitors long-term milestones.
- **Key Fields**:
    - `Goal Cards`: Displaying priority (High/Med/Low), category (Learning, Finance, Health), and progress percentage.
    - `Search Bar`: Filter goals by name or category.
- **Interactions**:
    - `Create Goal`: Opens the goal creation wizard.
    - `Three-dot menu`: Options to Edit, Archive, or Delete a goal.
    - `Card Click`: Navigates to `Goal Details`.

### 4. Routines (`{{DATA:SCREEN:SCREEN_22}}`)
Daily habit management and optimization.
- **Functionality**: Tracks consistency and provides AI insights on habit performance.
- **Key Fields**:
    - `Routine Cards`: Detail frequency, reminder time, and current status (Active/Paused).
    - `AI Visionary Insight`: A data-driven tip on how to improve routine success (e.g., shifting "Deep Work" to later).
- **Interactions**:
    - `Optimize Routine`: Applies AI-suggested timing adjustments.
    - `List/Calendar Toggle`: Switches the view mode for routine planning.
    - `Create Routine`: Opens the habit builder.

### 5. Journal (`{{DATA:SCREEN:SCREEN_13}}`)
Daily reflection and mindfulness logging.
- **Functionality**: Captures qualitative data on mood and daily performance.
- **Key Fields**:
    - `Mood Selector`: Emoji-based rating system for the current state.
    - `Reflection Prompts`: Text areas for "What went well?", "What was difficult?", and "What will you improve?".
    - `Recent Entries`: Sidebar list of previous logs with date/time.
- **Interactions**:
    - `Save Draft`: Persists progress without final submission.
    - `Submit Reflection`: Finalizes the entry and triggers AI analysis.

### 6. Progress Analytics (`{{DATA:SCREEN:SCREEN_6}}`)
Quantitative data visualization of user growth.
- **Functionality**: Breaks down consistency, completion rates, and mood correlations.
- **Key Fields**:
    - `KPI Cards`: Consistency Score (94.2), Completion Rate (88%), etc.
    - `Consistency Heatmap`: 90-day activity grid.
    - `Mood Correlation`: Pie chart showing energy levels vs. goal focus.
- **Interactions**:
    - `View Full Analysis`: Generates a deeper PDF or detailed report.
    - `Chart Filters`: Adjust timeframes (Last 6 Months, etc.).

### 7. Insights & Analysis (`{{DATA:SCREEN:SCREEN_9}}`)
AI-driven behavioral synthesis.
- **Functionality**: Translates raw data into actionable psychological insights.
- **Key Fields**:
    - `Reflection Header`: Summary of cognitive shifts (e.g., Execution to Strategy).
    - `Predictive Growth Curve`: Chart comparing "Actual" vs "Projected" progress.
    - `Behavior Discovery`: Identifies "Morning Prime" and "Evening Drag" windows.
- **Interactions**:
    - `Download Report`: Exports behavioral data.
    - `View Details`: Expands a specific insight card.

### 8. Settings Suite (`{{DATA:SCREEN:SCREEN_20}}, {{DATA:SCREEN:SCREEN_24}}, {{DATA:SCREEN:SCREEN_15}}, {{DATA:SCREEN:SCREEN_7}}`)
User preference and system configuration.
- **General Sidebar**: Profile, Appearance, Privacy, AI Personality.

#### Settings > AI Personality
- **Functionality**: Fine-tunes the AI's "Digital Mentor" tone.
- **Fields**: Sliders for Supportive vs. Tough, Funny vs. Serious, Short vs. Detailed, Relaxed vs. Disciplined.
- **Interactions**: `Apply Evolution` saves the new personality weights.

#### Settings > Profile
- **Functionality**: Manages identity and localization.
- **Fields**: Full Name, Email, Bio, Timezone, Language.
- **Interactions**: `Update Photo` (triggers file picker), `Save Changes`.

#### Settings > Appearance
- **Functionality**: Visual customization.
- **Fields**: Theme selection (Light/Dark/System), Accent Color (Indigo/Rose/Teal/Slate), Text Scaling, Motion toggle.
- **Interactions**: `Try Beta` for Atmospheric Mode.

#### Settings > Privacy
- **Functionality**: Data governance.
- **Fields**: Data sharing toggles, Visibility settings (Private/AI Only/Friends), Account Security (2FA).
- **Interactions**: `Download .JSON` for data portability, `Delete Account` (Critical action).

---

## Shared Components
- **Sidebar Navigation**: Persistent left-hand menu for main app routing.
- **Top App Bar**: Contains breadcrumbs, search, and global notification/account triggers.
- **Bottom Navigation**: Mobile-specific tab bar for core features (Home, Chat, Goals, Journal, Insights).
