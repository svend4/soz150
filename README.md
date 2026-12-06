# Writing OS — AI-Powered Legal Documentation System

**An intelligent, integrated sandbox for German social law (SGB IX/XII) and administrative procedure law (SGG) document generation and analysis.**

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Core Architecture](#core-architecture)
- [Features](#features)
- [Usage Guide](#usage-guide)
- [Skills System](#skills-system)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Development](#development)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**Writing OS** is a comprehensive AI-powered platform designed specifically for German legal professionals, social workers, and administrative staff who need to generate, analyze, and manage complex legal documents within German social welfare law and administrative procedure law frameworks.

### Key Capabilities

- **Semantic Routing**: Intelligent task analysis that selects appropriate legal skills and contexts
- **Legal Document Generation**: Auto-generate complex SGB IX/XII documents with proper legal formatting
- **Code Execution Sandbox**: Run Python and JavaScript code directly in the browser with legal assertions
- **Skill Composition**: Create custom skills for specific legal scenarios and workflows
- **Session Persistence**: Maintain state across multiple document generation tasks
- **Real-time Collaboration**: Stream-based document generation with live validation
- **Legal Assertion Checking**: Automatic validation of generated documents against legal requirements

### Primary Use Cases

- **SGB II/III/VIII/IX/XII Document Generation**: Create standardized social welfare benefit documents
- **Appeal & Objection Letters**: Generate legally sound appeals (Widerspruch) and administrative complaints
- **Court Filings**: Prepare documents for social courts (Sozialgericht) with proper formatting
- **Case Analysis**: Analyze complex welfare cases and determine applicable legal provisions
- **Budget Planning**: Calculate personal budgets (Persönliches Budget) with legal constraints
- **Deadline Management**: Track and manage administrative deadlines across cases
- **Template Generation**: Create reusable templates for common legal scenarios

---

## Quick Start

### Online Access

The easiest way to get started is using the React-based interface at claude.ai:

1. Navigate to claude.ai
2. Load the `WritingOS.jsx` artifact
3. Enter your legal task in natural language
4. Select applicable skills (or let the semantic router choose)
5. Review the generated document
6. Export as PDF, DOCX, or JSON

### Local Development Setup

```bash
# Clone the repository
git clone https://github.com/svend4/soz150.git
cd soz150

# Navigate to the Writing OS directory
cd wos-v14

# Install dependencies
npm install

# Start development server
npm run dev

# Access at http://localhost:5173
```

### First Document Generation

```
1. Open the Writing OS interface
2. Enter your task: "Generate an appeal for a denied Bürgergeld application"
3. The system will:
   - Analyze your request via semantic router
   - Select 2-3 relevant skills (Legal Research, Template Generator, Document Writer)
   - Inject appropriate legal context
   - Generate Python code to execute
   - Validate against legal requirements
4. Download and edit the result
```

---

## Installation

### Requirements

- **Node.js** 16+ (for local development)
- **npm** or **yarn**
- **Python 3.8+** (for Pyodide execution)
- **Modern browser** with WebAssembly support

### Installation Steps

```bash
# Clone repository
git clone https://github.com/svend4/soz150.git
cd soz150

# Install npm dependencies
npm install

# Optional: Install development dependencies
npm install --save-dev

# Build for production
npm run build

# Start local dev server
npm run dev
```

### Browser Compatibility

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 15+
- ✅ Opera 76+
- ❌ Internet Explorer (not supported)

### Environment Variables

```bash
# .env.local
VITE_ANTHROPIC_API_KEY=your-api-key-here
VITE_LEGAL_DATABASE_URL=https://your-legal-db.com
VITE_MODE=development  # or production
```

---

## Core Architecture

### CAGE Pattern: Context-Augmented Generative Execution

Writing OS implements the CAGE pipeline for intelligent document generation:

```
User Input (Natural Language)
    ↓
[1] SEMANTIC ROUTER
    - LLM analyzes user task (~800ms)
    - Selects 1-3 most relevant skills
    - Determines required legal context
    ↓
[2] CONTEXT INJECTION (buildSysPrompt)
    - Injects skill contexts into system prompt
    - Loads relevant law sections
    - Provides case examples
    ↓
[3] MAIN LLM CALL (Claude via API)
    - Streams response token-by-token (SSE)
    - Generates executable Python/JS code
    - Formats legal document structure
    ↓
[4] CODE EXECUTION (Pyodide/JS Runtime)
    - Executes generated code in browser sandbox
    - Maintains session state
    - Captures output and variables
    ↓
[5] AUTO-RETRY LOOP (max 2 attempts)
    - If execution fails, refines code
    - Provides error feedback to Claude
    - Retries with corrected code
    ↓
[6] LEGAL ASSERTION CHECK
    - L1 Stream: Real-time validation
    - L2 Stream: Final compliance check
    - Flags potential legal issues
    ↓
OUTPUT
    - Generated document (DOCX/PDF/JSON)
    - Legal assertions report
    - Execution logs and metadata
```

### Component Hierarchy

```
WritingOS (Main App)
├── SkillComposer
│   ├── SkillDialog
│   └── SkillValidator
├── DocumentGenerator
│   ├── SemanticRouter
│   ├── ContextBuilder
│   └── CodeExecutor
├── SessionManager
│   ├── StateStorage
│   └── HistoryTracker
├── AssertionChecker
│   ├── L1StreamValidator
│   └── L2ComplianceChecker
└── ExportManager
    ├── PDFExporter
    ├── DocxExporter
    └── JSONExporter
```

### Key Functions

| Function | Purpose | Execution Time |
|----------|---------|-----------------|
| `routeTask(task, allSkills)` | Semantic task routing via LLM | ~800ms |
| `buildSysPrompt(lang, vars, routeResult)` | Inject skill context into prompt | <10ms |
| `send()` | Main generation pipeline | 2-5s |
| `executeWithRetry(code, lang, sys, hist)` | Execute generated code with retry logic | 500-2000ms |
| `runPY(code)` | Execute Python via Pyodide | 100-1000ms |
| `runJS(code)` | Execute JavaScript | <100ms |
| `validateSkill(skill)` | Verify skill structure | <10ms |

---

## Features

### 1. Document Generation Skills

**Built-in Skills (10 core skills):**

- **Deadline Calculator**: Track administrative deadlines (Fristen) across cases
- **Court Analyzer**: Analyze court decisions and extract precedent patterns
- **Template Generator**: Create reusable document templates for common scenarios
- **Personal Budget (Persönliches Budget)**: Calculate legally compliant personal budgets
- **SGB XII Specialist**: Generate SGB XII (social assistance) documents
- **Emergency Application**: Prepare emergency applications (Eilantrag)
- **Code Sandbox**: Custom Python/JavaScript execution for data analysis
- **Data Analysis**: Analyze client data and generate statistical reports
- **Legal Research**: Search and cite legal provisions with references
- **Document Writer**: Generate formatted legal documents with proper structure

### 2. Semantic Routing

Automatically selects the best skills for your task:

```
Task: "Appeal a denied housing benefit (Wohngeld)"

Semantic Router Analysis:
- Detects: Wohngeld, appeal, administrative procedure
- Selects skills: [Legal Research (95%), Template Generator (87%), Document Writer (92%)]
- Injects: SGB II §16 context, appeal procedure rules, Wohngeld requirements
- Routes to: Python code generator with these contexts
```

### 3. Code Execution Sandbox

Safe, isolated code execution directly in the browser:

```python
# Example: Calculate Bürgergeld benefit with housing costs
income = 2500  # Monthly income
standard_rate = 563  # €
housing_costs = 950  # €
heating_costs = 120  # €

# Calculate benefit
benefit = max(0, (standard_rate + housing_costs + heating_costs) - income)
print(f"Bürgergeld benefit: €{benefit:.2f}")
```

### 4. Session Management

Persistent state across document generation tasks:

```python
# Session variables are preserved
previous_case_number = "Az. 123 S 456/26"
client_name = "Max Mustermann"
hearing_date = "2026-03-15"

# Available for all subsequent code executions
# Can be exported/imported as .wos files
```

### 5. Custom Skill Creation

Compose your own skills using natural language:

```
Create a skill: "Calculate child support obligations (Kindesunterhalt) 
based on income and number of children, using the Düsseldorf table"

System will:
1. Dialogue with Claude to refine requirements
2. Generate skill JSON with:
   - Triggers: ["Kindesunterhalt", "Unterhalt", "Düsseldorf"]
   - Context: Legal references to child support law
   - Execution: Python functions to calculate support
3. Save to localStorage for future use
```

### 6. Real-time Validation

Automatic legal assertion checking as documents are generated:

- **L1 Stream**: Real-time keyword validation
  - Detects missing required elements
  - Flags potentially invalid claims
  - Suggests corrections in real-time

- **L2 Compliance**: Final comprehensive check
  - Verifies all legal citations are correct
  - Ensures document structure matches requirements
  - Flags any legal inconsistencies

### 7. Export Formats

Export generated documents in multiple formats:

- **PDF**: Print-ready legal documents
- **DOCX**: Microsoft Word format for editing
- **JSON**: Structured data for integration
- **TXT**: Plain text with legal citations
- **WOS**: Native Writing OS format with full session data

---

## Usage Guide

### Basic Document Generation

```javascript
// Step 1: User enters task
const userTask = "Generate an objection to a Bürgergeld rejection";

// Step 2: Semantic router analyzes
const route = await routeTask(userTask, allSkills);
// Returns: {skills: [{id: 'legal_research', score: 0.95}, ...]}

// Step 3: Build system prompt with injected context
const sysPrompt = buildSysPrompt('de', sessionVars, route);

// Step 4: Stream generation
await send(userTask, sysPrompt);
// Streams: "Generating Python code...", code execution, assertion checks

// Step 5: Export result
await downloadJSON(documentData, 'widerspruch.wos');
```

### Advanced: Custom Code Execution

```python
# Generate case analysis with custom Python
import json

# Session variables are pre-loaded
# previous_decisions = [...], client_data = {...}

analysis = {
    "case_number": previous_case_number,
    "legal_issues": ["Anspruchsvoraussetzungen erfüllt?", "Fristwahrung?"],
    "applicable_law": ["§11 SGB II", "§5 SGB X"],
    "recommendation": "Widerspruch within 1 month is advisable"
}

# Output captures result
print(json.dumps(analysis, ensure_ascii=False, indent=2))
```

### Workflow: Complete Appeal Generation

```
1. PREPARATION
   - Load client case data
   - Set session variables: client_name, case_number, rejection_date
   
2. ANALYSIS
   - Input: "Analyze why Bürgergeld was rejected and prepare appeal"
   - Router selects: Legal Research + Template Generator + Document Writer
   - System searches: relevant court decisions, legal provisions
   
3. GENERATION
   - Code generates: appeal structure, legal arguments, citations
   - Execution validates: all claims with case law references
   - Assertions check: completeness, formatting, deadline compliance
   
4. REVIEW & EXPORT
   - User reviews document in browser
   - Makes edits if needed
   - Exports to Word or PDF for printing/filing
   
5. ARCHIVAL
   - Save .wos file with all session data
   - Reload in future sessions for similar cases
```

---

## Skills System

### Skills Structure

Each skill is a JSON object with:

```json
{
  "id": "deadline_calculator",
  "name": "Deadline Calculator",
  "category": "Administrative Law",
  "description": "Calculate administrative deadlines (Fristen) for social welfare appeals",
  "triggers": ["Frist", "Deadline", "Wiederspruchsfrist", "appeal deadline"],
  "context": {
    "law_sections": ["§70 SGB X", "§69 SGB X"],
    "examples": ["Widerspruch within 1 month of decision"],
    "rules": ["Exception: Good cause after deadline"]
  },
  "execute": "python_code_string_here",
  "version": "1.0.0"
}
```

### Built-in Skills Reference

#### 1. Deadline Calculator
- **Triggers**: Frist, Deadline, Wiederspruchsfrist
- **Calculates**: Administrative deadlines with holidays
- **Outputs**: Deadline date, warning 2 weeks before

#### 2. Court Analyzer
- **Triggers**: Urteil, BVerfG, BGH, Sozialgericht
- **Analyzes**: Court decisions and precedent patterns
- **Outputs**: Key holdings, precedent strength

#### 3. Template Generator
- **Triggers**: Vorlage, Template, Muster
- **Generates**: Reusable document templates
- **Outputs**: DOCX/PDF templates with placeholders

#### 4. Personal Budget Calculator
- **Triggers**: Persönliches Budget, PB, Assistenzbudget
- **Calculates**: SGB IX compliant budgets
- **Outputs**: Budget plan with line items

#### 5. SGB XII Specialist
- **Triggers**: SGB XII, Sozialhilfe, Grundsicherung
- **Provides**: SGB XII law and practice
- **Outputs**: Eligibility analysis and benefit calculations

#### 6. Emergency Application
- **Triggers**: Eilantrag, Einstweilige Anordnung, urgent
- **Generates**: Emergency application documents
- **Outputs**: Properly formatted Eilantrag with legal justification

#### 7. Code Sandbox
- **Triggers**: Python, JavaScript, Code, calculate
- **Executes**: Custom Python/JS code
- **Outputs**: Execution results with logging

#### 8. Data Analysis
- **Triggers**: Statistik, Analyse, Chart, Graph
- **Analyzes**: Client data and case statistics
- **Outputs**: Statistical reports and visualizations

#### 9. Legal Research
- **Triggers**: Recherche, Research, Fundstelle, citation
- **Searches**: Legal database and provisions
- **Outputs**: Citations, full text, case law

#### 10. Document Writer
- **Triggers**: Schreiben, Antrag, Beschwerde, Brief
- **Generates**: Complete legal documents
- **Outputs**: Formatted documents with proper structure

### Creating Custom Skills

```javascript
// Open Skill Composer in the UI
// Click: "Create Custom Skill" → Dialog opens

// Example dialogue:
// Q: "What is your skill's name?"
// A: "Kindergeld Eligibility Calculator"
// 
// Q: "What legal area? (choose 1-3)"
// A: "Child benefits, SGB VIII"
// 
// Q: "What triggers activate this skill?"
// A: "Kindergeld, child benefit, Kinder"
// 
// Q: "Provide the skill context (law + examples)"
// A: "[Skill context JSON...]"
// 
// System parses, validates, saves to localStorage
// Now available in semantic router for future tasks
```

---

## API Reference

### Core Functions

#### `routeTask(task: string, allSkills: Skill[]): Promise<RouteResult>`

Semantic routing via Claude to select best skills.

```javascript
const route = await routeTask(
  "Generate Bürgergeld appeal",
  SKILLS
);

// Returns:
// {
//   skills: [
//     {id: 'legal_research', score: 0.95, reasoning: "..."},
//     {id: 'template_generator', score: 0.87, reasoning: "..."}
//   ]
// }
```

#### `buildSysPrompt(lang: string, vars: object, route: RouteResult): string`

Injects skill context into system prompt.

```javascript
const sysPrompt = buildSysPrompt(
  'de',
  {client_name: 'Max', case: 'Az. 123/26'},
  route
);
// Returns: Complete system prompt with injected skill contexts
```

#### `executeWithRetry(code: string, lang: 'python'|'js', sys: string, hist: array): Promise<ExecutionResult>`

Execute code with automatic retry on failure (max 2 attempts).

```javascript
const result = await executeWithRetry(
  pythonCode,
  'python',
  systemPrompt,
  executionHistory
);

// Returns:
// {
//   success: true,
//   output: "Generated text...",
//   stderr: "",
//   variables: {var1: value1, ...}
// }
```

#### `send(userInput: string, sysPrompt: string): Promise<void>`

Main generation pipeline - routes, injects, streams, executes, validates.

```javascript
await send(
  "Generate an appeal for denied housing benefit",
  systemPromptWithContext
);
// Streams to UI in real-time
// Handles routing → code generation → execution → validation
```

#### `runPY(code: string): {stdout: string, stderr: string, globals: object}`

Execute Python code via Pyodide.

```javascript
const result = runPY(`
  benefit = 563  # Bürgergeld standard rate 2026
  print(f"Standard rate: €{benefit}")
`);
// Returns: {stdout: "Standard rate: €563", stderr: "", globals: {...}}
```

#### `runJS(code: string): any`

Execute JavaScript code.

```javascript
const result = runJS(`
  const months = ['Jan', 'Feb', 'Mar'];
  return months.map((m, i) => ({month: m, num: i+1}));
`);
// Returns: [{month: 'Jan', num: 1}, ...]
```

### Session Management

#### `getSessionVars(): object`

Retrieve current session variables from Python globals.

```javascript
const vars = getSessionVars();
// {
//   client_name: {type: 'str', repr: 'Max Mustermann'},
//   case_number: {type: 'str', repr: 'Az. 123/26'},
//   decisions: {type: 'list', repr: '[...]'}
// }
```

#### `downloadJSON(data: object, filename: string): void`

Download data as .wos file (native Writing OS format).

```javascript
downloadJSON({
  skill_id: 'deadline_calculator',
  output: "Appeal deadline: 2026-04-15",
  session: sessionVars
}, 'appeal-case.wos');
```

#### `uploadJSON(callback: Function): void`

Upload .wos file and restore session.

```javascript
uploadJSON((data) => {
  console.log("Loaded case:", data.metadata);
  // Session variables restored automatically
});
```

### Skill Management

#### `validateSkill(skill: object): {valid: boolean, errors: string[]}`

Validate skill structure.

```javascript
const validation = validateSkill({
  id: 'my_skill',
  name: 'My Skill',
  category: 'Legal Analysis',
  triggers: ['trigger1', 'trigger2'],
  context: {law_sections: ['§11 SGB II']},
  execute: 'python_code_here'
});

// Returns: {valid: true, errors: []}
```

#### `persistCustomSkills(skills: Skill[]): void`

Save custom skills to localStorage.

```javascript
persistCustomSkills([...SKILLS, ...customSkills]);
// Stored as: localStorage['wos_custom_skills_v1']
```

#### `loadCustomSkills(): Skill[]`

Load custom skills from localStorage.

```javascript
const customSkills = loadCustomSkills();
const allSkills = [...SKILLS, ...customSkills];
```

---

## Configuration

### Environment Configuration

```bash
# .env.local
VITE_ANTHROPIC_API_KEY=sk-ant-...
VITE_API_TIMEOUT=30000  # milliseconds
VITE_MAX_RETRIES=2
VITE_LOG_LEVEL=info  # debug, info, warn, error
VITE_LEGAL_DATABASE_URL=https://legal-db.example.com
```

### Application Settings

```javascript
// config.js
export const CONFIG = {
  model: 'claude-3-5-sonnet-20241022',
  temperature: 0.7,
  maxTokens: 4096,
  
  skills: {
    maxRetries: 2,
    timeout: 5000,
    cacheSize: 50
  },
  
  execution: {
    pythonTimeout: 10000,
    maxOutputSize: 1000000,  // 1MB
    allowFileIO: false,
    allowNetworkIO: false
  },
  
  assertions: {
    l1Enabled: true,
    l2Enabled: true,
    strictMode: true
  },
  
  export: {
    formats: ['pdf', 'docx', 'json', 'txt', 'wos'],
    defaultFormat: 'docx'
  }
};
```

### Skills Configuration

```javascript
// skills.config.js
export const SKILL_CONFIG = {
  customSkillsKey: 'wos_custom_skills_v1',
  maxCustomSkills: 50,
  defaultCategory: 'General',
  
  builtInSkills: {
    deadline_calculator: {enabled: true, priority: 1},
    court_analyzer: {enabled: true, priority: 2},
    template_generator: {enabled: true, priority: 3},
    // ...
  }
};
```

---

## Development

### Project Structure

```
soz150/
├── WritingOS.jsx                 # Main app (~2043 lines)
├── wos-v14/                     # React version
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── SkillComposer/
│   │   │   ├── DocumentGenerator/
│   │   │   ├── SessionManager/
│   │   │   └── AssertionChecker/
│   │   ├── panels/
│   │   │   ├── StatistikProPanel.jsx
│   │   │   ├── BriefGeneratorPanel.jsx
│   │   │   └── GutachtenPanel.jsx
│   │   ├── utils/
│   │   │   ├── router.js
│   │   │   ├── executor.js
│   │   │   └── assertions.js
│   │   └── styles/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── WRITING_OS_HANDOFF.md         # Architecture documentation
├── README.md
└── LICENSE
```

### Development Setup

```bash
# Install dependencies
cd wos-v14
npm install

# Start dev server with hot reload
npm run dev

# Build for production
npm run build

# Run linting
npm run lint

# Run tests
npm run test
```

### Adding New Skills

```javascript
// 1. Create skill definition in skills/my-skill.js
export const MY_SKILL = {
  id: 'my_skill',
  name: 'My Legal Skill',
  category: 'Social Law',
  triggers: ['trigger1', 'trigger2'],
  context: {
    law_sections: ['§11 SGB II', '§10 SGB X'],
    examples: ['Example 1', 'Example 2'],
    rules: ['Rule 1', 'Rule 2']
  },
  execute: `
    # Python code for skill execution
    result = process_input(input_data)
    return result
  `
};

// 2. Register in SKILLS array
import { SKILLS } from './skills/index.js';
SKILLS.push(MY_SKILL);

// 3. Test skill composition
// - Use Skill Composer UI to test
// - Or test via API: validateSkill(MY_SKILL)
```

---

## FAQ

**Q: Can I use this offline?**
A: The browser UI works offline. Code execution (Python via Pyodide) works offline. Claude API calls require internet connection.

**Q: How secure is the code execution?**
A: Code runs in browser sandboxes (Pyodide for Python, Function scope for JS). No access to filesystem or network. Can be configured to disable file/network operations.

**Q: Can I export documents?**
A: Yes - PDF, DOCX, JSON, TXT, and native .WOS format with full session data.

**Q: How do I create custom skills?**
A: Use the Skill Composer UI - natural language dialogue with Claude that generates skill JSON. Skills are saved to localStorage.

**Q: Is this for lawyers only?**
A: No. Designed for legal professionals, social workers, administrators, and anyone needing to generate German social law documents.

**Q: Can I integrate with my own systems?**
A: Yes - export to JSON, integrate via API calls, or build custom skills for specific workflows.

**Q: What about German law updates?**
A: Skills can be manually updated. Download latest .WOS files, update law sections, save again. Automated legal database integration coming in v2.0.

---

## Contributing

We welcome contributions! Please:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Submit a pull request with description

### Contributing New Skills

1. Create skill definition following the structure
2. Test extensively with real legal scenarios
3. Document law sections and examples
4. Submit PR with documentation

### Bug Reports

Please include:
- Description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Browser and system information

---

## License

This project is licensed under the **GNU Affero General Public License v3.0** (AGPL-3.0).

This means:
- ✅ You can use and modify the software
- ✅ Source code must be made available
- ✅ Network use triggers distribution requirements
- ⚠️ Modifications must be licensed under AGPL-3.0

See [LICENSE](LICENSE) for full details.

---

## Project Information

- **Author**: svend4
- **Repository**: https://github.com/svend4/soz150
- **Status**: Active Development
- **Latest Version**: v14
- **Core File**: WritingOS.jsx (~2043 lines, 40+ functions)

## Support

- **Documentation**: [WRITING_OS_HANDOFF.md](WRITING_OS_HANDOFF%20(1).md)
- **Issues**: Report on GitHub
- **Discussions**: GitHub Discussions

---

**Last Updated**: February 2026  
**Status**: Active Development  
**Maintenance**: Active

For more information, visit the [GitHub repository](https://github.com/svend4/soz150).
