# SDET-GENIE: Complete Codebase Flow Analysis

## Overview
SDET-GENIE is an AI-powered QA automation framework that transforms user stories into executable test automation code through a 5-agent pipeline. This document provides a comprehensive analysis of the entire codebase flow, file interactions, and addresses the specific issue about "high level code" instructions not being preserved.

## Architecture Overview

### Core Components
1. **Main Application**: `app.py` - Streamlit web interface
2. **AI Agents**: `src/Agents/agents.py` - 5 specialized AI agents
3. **Prompt Functions**: `src/Prompts/agno_prompts.py` - Agent orchestration
4. **Browser Automation**: `src/Prompts/browser_prompts.py` - Browser task generation
5. **Utilities**: `src/Utilities/utils.py` - Helper functions and custom actions

### Dependencies
- **agno**: AI agent framework
- **browser-use**: Browser automation with AI
- **google-genai**: Google Gemini 2.0 Flash model
- **streamlit**: Web interface
- **python-dotenv**: Environment variables

## Complete Application Flow

### 1. Application Startup (`app.py`)

**Entry Point**: `streamlit run app.py`

**What Happens**:
- Loads environment variables from `.env` (Google API key)
- Sets up Windows asyncio policy for compatibility
- Initializes Streamlit UI with custom CSS styling
- Creates framework mapping dictionaries:
  - `FRAMEWORK_GENERATORS`: Maps framework names to generation functions
  - `FRAMEWORK_EXTENSIONS`: Maps frameworks to file extensions
- Displays the main interface with 6 action buttons

**Key UI Elements**:
- User story text area
- Framework selector (sidebar)
- 6 action buttons: Enhance, Generate Manual, Generate Gherkin, Execute, Generate Code, Self-Healing

### 2. Step 1: User Story Enhancement

**Trigger**: User clicks "✨ Enhance User Story" button

**Flow**:
```
app.py (enhance_story_btn) 
→ src/Prompts/agno_prompts.py::enhance_user_story()
→ src/Agents/agents.py::user_story_enhancement_agent.run()
→ Google Gemini 2.0 Flash API
→ Returns enhanced user story
→ Stored in st.session_state.enhanced_user_story
```

**Agent Details** (`user_story_enhancement_agent`):
- **Model**: Gemini 2.0 Flash
- **Purpose**: Transform rough user stories into detailed JIRA-style stories
- **Output**: Structured user story with WHO/WHAT/WHY, acceptance criteria, implementation notes
- **Key Instructions**: Focus on customer value, not technical tasks

### 3. Step 2: Manual Test Case Generation

**Trigger**: User clicks "📝 Generate Manual Test Cases" button

**Prerequisites**: Enhanced user story must exist

**Flow**:
```
app.py (generate_manual_btn)
→ src/Prompts/agno_prompts.py::generate_manual_test_cases()
→ src/Agents/agents.py::manual_test_case_agent.run()
→ Google Gemini 2.0 Flash API
→ Returns markdown table with test cases
→ Parsed into pandas DataFrame
→ Stored in st.session_state.manual_test_cases
```

**Agent Details** (`manual_test_case_agent`):
- **Input**: Enhanced user story
- **Output**: Markdown table with columns: Test Case ID, Title, Description, Preconditions, Test Steps, Expected Result, Test Data, Priority, Status, Postconditions
- **Coverage**: Positive, negative, edge, and boundary test scenarios

**Data Processing**:
- Parses markdown table into pandas DataFrame
- Stores both original and editable versions in session state
- Provides data editor for user modifications

### 4. Step 3: Gherkin Scenario Generation

**Trigger**: User clicks "🔄 Generate Gherkin" button

**Prerequisites**: Manual test cases must exist

**Flow**:
```
app.py (generate_gherkin_btn)
→ src/Prompts/agno_prompts.py::generate_gherkin_scenarios()
→ src/Agents/agents.py::gherkhin_agent.run()
→ Google Gemini 2.0 Flash API
→ Returns Gherkin feature file content
→ Stored in st.session_state.generated_steps and st.session_state.edited_steps
```

**Agent Details** (`gherkhin_agent`):
- **Input**: Manual test cases (as markdown table)
- **Output**: Gherkin feature file with scenarios and scenario outlines
- **Features**: Proper Given/When/Then structure, tags, background sections
- **Abstraction**: Focuses on WHAT not HOW (high-level behavior)

### 5. Step 4: Browser Execution

**Trigger**: User clicks "▶️ Execute Steps" button

**Prerequisites**: Gherkin scenarios must exist

**Flow**:
```
app.py (execute_btn)
→ app.py::execute_test() async function
→ Creates Browser instance
→ Parses Gherkin scenarios
→ For each scenario:
  → src/Prompts/browser_prompts.py::generate_browser_task()
  → Creates BrowserAgent with task
  → browser_agent.run() executes scenario
  → Captures history data
→ Aggregates all results
→ Stores in st.session_state.history
```

**Browser Agent Details**:
- **Model**: Gemini 2.0 Flash with vision
- **Controller**: Custom actions from `src/Utilities/utils.py`
- **Custom Actions**:
  - `get_xpath_of_element`: Gets XPath by element index
  - `get_element_property`: Retrieves element properties
  - `perform_element_action`: Clicks, fills, hovers on elements
  - `get_element_details`: Captures comprehensive element information

**Data Captured**:
- URLs visited
- Action names and detailed actions
- Element XPaths and selectors
- Extracted content
- Element properties and attributes
- Execution errors

### 6. Step 5: Code Generation

**Trigger**: User clicks "💻 Generate Code" button

**Prerequisites**: Browser execution history must exist

**Flow**:
```
app.py (generate_code_btn)
→ Gets selected framework from FRAMEWORK_GENERATORS
→ Calls corresponding function in src/Prompts/agno_prompts.py
→ Framework-specific function (e.g., generate_selenium_pytest_bdd)
→ src/Agents/agents.py::code_gen_agent.run()
→ Google Gemini 2.0 Flash API
→ Returns executable test code
→ Displayed with download option
```

**Code Generation Process**:
1. **Data Preparation**:
   - Extracts feature name from Gherkin
   - Calls `extract_selectors_from_history()` to get element selectors
   - Calls `analyze_actions()` to understand performed actions
   - Gets base URL from execution history

2. **Prompt Construction**:
   - Combines Gherkin scenarios
   - Includes agent execution details (URLs, selectors, actions, content)
   - Formats as structured prompt for code generation agent

3. **Code Generation Agent** (`code_gen_agent`):
   - **Input**: Gherkin + browser interaction data
   - **Output**: Framework-specific executable code
   - **Supports**: Selenium PyTest BDD, Playwright, Cypress, Robot Framework, Java Selenium Cucumber

## Critical Issue Analysis: "High Level Code" Instructions

### The Problem
You mentioned giving instructions like "generate high level code" but receiving low-level code instead. Here's why this happens:

### Root Cause Analysis

**1. Instruction Loss in Pipeline**:
Your "high level code" instruction is likely provided in the initial user story, but gets processed through multiple transformation layers:

```
User Story (with "high level" instruction)
↓ (Agent 1: Enhancement)
Enhanced User Story (may lose specific code instruction)
↓ (Agent 2: Manual Test Cases)  
Manual Test Cases (focuses on test scenarios, not code style)
↓ (Agent 3: Gherkin)
Gherkin Scenarios (behavior-focused, not implementation-focused)
↓ (Agent 4: Browser Execution)
Browser Actions (concrete UI interactions)
↓ (Agent 5: Code Generation)
Final Code (based on concrete actions, not original instruction)
```

**2. Code Generation Agent Instructions**:
Looking at `src/Agents/agents.py`, the `code_gen_agent` has these instructions:

```python
instructions=dedent("""
Based on the provided Gherkin steps and browser interaction details (selectors, actions, URLs),
generate a single, self-contained test automation file in the requested format.
Include all necessary imports, dependencies, and helper functions.
Follow best practices for the specified language/framework (e.g., Page Object Model for Java, describe/it for Cypress).
Add clear comments and documentation where necessary.
Ensure the generated code is ready to be executed.
""")
```

**Key Issues**:
- No mechanism to preserve original user preferences about code abstraction level
- Focuses on "ready to be executed" which tends toward concrete, low-level code
- No instruction about code abstraction preferences

**3. Browser Execution Data Influence**:
The code generation heavily relies on browser execution data which contains:
- Specific XPaths
- Exact element selectors  
- Concrete UI actions
- Detailed element properties

This concrete data naturally leads to low-level, specific code generation.

### Solutions to Fix the "High Level Code" Issue

#### Option 1: Preserve User Preferences Through Pipeline

**Modify the flow to carry user preferences**:

1. **Capture Code Preferences Early**:
```python
# In app.py, add code preference inputs
code_abstraction_level = st.selectbox(
    "Code Abstraction Level:",
    ["High Level (Page Objects, Reusable Methods)", 
     "Medium Level (Some Abstraction)", 
     "Low Level (Direct Selectors)"]
)
code_style_preferences = st.text_area(
    "Additional Code Generation Instructions:",
    placeholder="e.g., Use Page Object Model, Create reusable methods, Focus on maintainability"
)
```

2. **Pass Preferences Through Session State**:
```python
st.session_state.code_preferences = {
    "abstraction_level": code_abstraction_level,
    "additional_instructions": code_style_preferences
}
```

3. **Modify Code Generation Functions**:
```python
def generate_selenium_pytest_bdd(gherkin_steps: str, history_data: Dict[str, Any]) -> str:
    # Get user preferences
    preferences = st.session_state.get('code_preferences', {})
    
    code_file_prompt = f"""
    Generate Selenium PyTest BDD code based on the following:
    
    USER CODE PREFERENCES:
    - Abstraction Level: {preferences.get('abstraction_level', 'Medium Level')}
    - Additional Instructions: {preferences.get('additional_instructions', '')}
    
    Gherkin Steps:
    ```gherkin
    {gherkin_steps}
    ```
    
    Agent Execution Details:
    - Base URL: {base_url}
    - Element Selectors: {json.dumps(selectors, indent=2)}
    - Actions Performed: {json.dumps(actions, indent=2)}
    """
```

#### Option 2: Enhance Code Generation Agent

**Modify `src/Agents/agents.py`**:

```python
code_gen_agent = Agent(
    model=Gemini(id="gemini-2.0-flash", api_key=os.environ.get("GOOGLE_API_KEY")),
    markdown=True,
    description=dedent("""
    You are an expert test automation engineer capable of generating clean,
    functional, and well-structured automation code at various abstraction levels.
    You can create high-level, maintainable code using design patterns like Page Object Model,
    or low-level direct implementation based on user preferences.
    """),
    instructions=dedent("""
    Generate test automation code based on the provided Gherkin steps and browser interaction data.
    
    ABSTRACTION LEVEL GUIDELINES:
    - HIGH LEVEL: Use Page Object Model, create reusable methods, abstract selectors into page classes
    - MEDIUM LEVEL: Some helper methods, organized structure, but direct selector usage
    - LOW LEVEL: Direct selector usage, minimal abstraction, inline actions
    
    ALWAYS check for user preferences in the prompt regarding:
    - Code abstraction level
    - Design patterns to use
    - Code organization preferences
    - Maintainability requirements
    
    If user specifies "high level code", prioritize:
    - Page Object Model pattern
    - Reusable methods and utilities
    - Configuration-driven selectors
    - Clean separation of concerns
    - Maintainable and scalable structure
    """),
)
```

#### Option 3: Add Code Style Analysis Step

**Create a new intermediate step**:

1. **Add Code Style Analyzer**:
```python
# In src/Agents/agents.py
code_style_analyzer = Agent(
    model=Gemini(id="gemini-2.0-flash", api_key=os.environ.get("GOOGLE_API_KEY")),
    description="Analyzes user requirements and determines appropriate code generation strategy",
    instructions="""
    Analyze the user story and any code-related instructions to determine:
    1. Desired abstraction level (high/medium/low)
    2. Preferred design patterns
    3. Code organization requirements
    4. Maintainability preferences
    
    Output a structured recommendation for the code generation agent.
    """
)
```

2. **Use in Pipeline**:
```python
# Before code generation
code_style_requirements = code_style_analyzer.run(
    f"User Story: {original_user_story}\nGherkin: {gherkin_scenarios}"
)
```

### Recommended Implementation

I recommend **Option 1** as it's the most straightforward and preserves user intent throughout the pipeline. Here's how to implement it:

## Implementation Steps

### 1. Modify app.py UI
Add code preference controls in the sidebar:

```python
# In the sidebar section
st.markdown('<div class="sidebar-heading">Code Generation Preferences</div>', unsafe_allow_html=True)

abstraction_level = st.selectbox(
    "Abstraction Level:",
    ["High Level (Page Objects, Reusable Methods)", 
     "Medium Level (Some Abstraction)", 
     "Low Level (Direct Selectors)"],
    index=0
)

code_instructions = st.text_area(
    "Additional Instructions:",
    placeholder="e.g., Use Page Object Model, Create utility methods, Focus on maintainability",
    height=100
)

# Store in session state
if abstraction_level or code_instructions:
    st.session_state.code_preferences = {
        "abstraction_level": abstraction_level,
        "additional_instructions": code_instructions
    }
```

### 2. Modify Code Generation Functions
Update all framework generation functions in `src/Prompts/agno_prompts.py`:

```python
def generate_selenium_pytest_bdd(gherkin_steps: str, history_data: Dict[str, Any]) -> str:
    # Get user preferences
    preferences = st.session_state.get('code_preferences', {})
    abstraction_level = preferences.get('abstraction_level', 'Medium Level')
    additional_instructions = preferences.get('additional_instructions', '')
    
    # Enhanced prompt with preferences
    code_file_prompt = f"""
    Generate Selenium PyTest BDD code with the following requirements:
    
    CODE GENERATION PREFERENCES:
    - Abstraction Level: {abstraction_level}
    - Additional Instructions: {additional_instructions}
    
    ABSTRACTION LEVEL GUIDELINES:
    - HIGH LEVEL: Use Page Object Model, create page classes, reusable methods, configuration-driven selectors
    - MEDIUM LEVEL: Some helper methods and organized structure, but allow direct selector usage
    - LOW LEVEL: Direct selector usage, minimal abstraction, inline actions
    
    Gherkin Steps:
    ```gherkin
    {gherkin_steps}
    ```
    
    Browser Execution Data:
    - Base URL: {base_url}
    - Element Selectors: {json.dumps(selectors, indent=2)}
    - Actions Performed: {json.dumps(actions, indent=2)}
    - Extracted Content: {json.dumps(history_data.get('extracted_content', []), indent=2)}
    
    Generate code that matches the specified abstraction level and follows the additional instructions.
    """
```

### 3. Update Code Generation Agent
Enhance the agent's instructions in `src/Agents/agents.py`:

```python
code_gen_agent = Agent(
    model=Gemini(id="gemini-2.0-flash", api_key=os.environ.get("GOOGLE_API_KEY")),
    markdown=True,
    description=dedent("""
    You are an expert test automation engineer capable of generating code at various abstraction levels.
    You understand design patterns like Page Object Model and can create maintainable, scalable test code
    or direct, low-level implementations based on user requirements.
    """),
    instructions=dedent("""
    Generate test automation code based on Gherkin steps, browser interaction data, and user preferences.
    
    CRITICAL: Always check the prompt for CODE GENERATION PREFERENCES and follow them strictly.
    
    ABSTRACTION LEVELS:
    
    HIGH LEVEL:
    - Use Page Object Model pattern
    - Create separate page classes for each page
    - Abstract selectors into page class properties
    - Create reusable methods for common actions
    - Use configuration files or constants for selectors
    - Focus on maintainability and scalability
    - Example structure:
      * pages/login_page.py (page objects)
      * tests/test_login.py (test methods)
      * conftest.py (fixtures and setup)
    
    MEDIUM LEVEL:
    - Some helper methods and utilities
    - Organized test structure
    - Direct selector usage is acceptable
    - Basic abstraction for repeated actions
    
    LOW LEVEL:
    - Direct selector usage throughout
    - Minimal abstraction
    - Inline actions and assertions
    - Simple, straightforward implementation
    
    Always include:
    - Proper imports and dependencies
    - Clear comments explaining the code
    - Error handling where appropriate
    - Framework-specific best practices
    
    The generated code must be executable and follow the specified abstraction level.
    """),
)
```

## File Interaction Summary

### Data Flow Through Files:

1. **app.py** → **agno_prompts.py** → **agents.py** → **Google API** → **agents.py** → **agno_prompts.py** → **app.py**

2. **Browser Execution**: **app.py** → **browser_prompts.py** → **utils.py** (custom actions) → **browser-use library** → **app.py**

3. **Code Generation**: **app.py** → **agno_prompts.py** → **utils.py** (data extraction) → **agents.py** → **Google API** → **app.py**

### Session State Management:
- `enhanced_user_story`: Enhanced user story text
- `manual_test_cases`: Original manual test cases
- `edited_manual_test_cases`: User-modified test cases
- `generated_steps`: Original Gherkin scenarios
- `edited_steps`: User-modified Gherkin scenarios
- `history`: Browser execution data
- `code_preferences`: User code generation preferences (proposed)

### Key Configuration Files:
- `.env`: Google API key
- `requirements.txt`: Python dependencies
- `agent_history.json`: Browser execution history (auto-generated)

## Conclusion

The "high level code" instruction issue occurs because user preferences about code abstraction are not preserved through the multi-agent pipeline. The browser execution data (concrete selectors and actions) dominates the code generation process, leading to low-level implementations.

The recommended solution is to:
1. Capture code preferences early in the UI
2. Pass them through session state
3. Include them in code generation prompts
4. Enhance the code generation agent to understand and implement different abstraction levels

This will ensure that your "generate high level code" instructions are preserved and implemented in the final output.