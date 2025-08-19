# Cursor AI Development Rules

A comprehensive collection of rules and workflows for **Cursor IDE** that transforms chaotic AI coding into structured, maintainable development. Based on 100+ projects, these rules prevent over-engineering and guide Cursor to produce better code.

> **Perfect for solo founders and small teams** who want to build faster without sacrificing code quality.

## 🎯 What This Solves

Building with AI can feel like a black box - sometimes you get great code, sometimes you get over-engineered messes. This system brings **structure, clarity, and control** to AI-assisted development by:

- **Defining Scope** - Clear PRDs that prevent feature creep
- **Detailed Planning** - Breaking down PRDs into actionable tasks  
- **Guided Implementation** - Rules that keep code simple and maintainable
- **Preventing Over-Engineering** - Battle-tested patterns from 100+ projects

## 🚀 Quick Start

### 1. Download Cursor
Get [Cursor IDE](https://cursor.com) (it's free) if you haven't already.

### 2. Copy the Rules
Clone this repo and copy the rule files to your project:
```bash
git clone https://github.com/jRichardCotting/cursor-rules-sr-developers
cp cursor-rules-sr-developers/rules/* your-project/
```

### 3. Start Your First Feature
```
@rules_prd.md Create a PRD for user authentication with email/password login
```

That's it! Cursor will now follow structured workflows and anti-over-engineering principles.

## ⚡ The 3-Step Workflow

### Step 1: Product Requirements Document (PRD)
```
@rules_prd.md Create a PRD for [your feature idea]
```
- Cursor asks clarifying questions  
- Generates detailed, junior-developer-friendly requirements
- Saves to `tasks/prd-feature-name.md`

### Step 2: Task Generation
```
@rules_generate_tasks.md Generate tasks from prd-feature-name.md
```
- Analyzes your existing codebase
- Creates hierarchical task breakdown
- Identifies files to create/modify
- Saves to `tasks/tasks-prd-feature-name.md`

### Step 3: Implementation
```
@rules_process_task_list.md Let's work on tasks-prd-feature-name.md
```
- Works through tasks one by one
- Runs tests and commits after each parent task
- Updates progress with checkboxes
- Follows anti-over-engineering principles

## 🛠️ Complete Rule Set

| Rule | Purpose | Usage |
|------|---------|-------|
| `rules_prd.md` | Generate structured PRDs | `@rules_prd.md Create PRD for [feature]` |
| `rules_generate_tasks.md` | Break PRDs into tasks | `@rules_generate_tasks.md Generate tasks from [prd-file]` |  
| `rules_process_task_list.md` | Manage task execution | `@rules_process_task_list.md Work on [task-file]` |
| `rules_project_structure.md` | Consistent project organization | Reference for file/folder structure |
| `rules_dependencies.md` | Standard tech stack | Reference for library choices |
| `rules_best_practices.md` | Anti-over-engineering | Prevents complex solutions |
| `rules_local_reference.md` | Leverage existing code | Reference your own patterns |

## 🎯 Core Philosophy

**SIMPLE FIRST, OPTIMIZE LATER**

The #1 problem with AI coding is over-engineering. These rules enforce simplicity:

### ✅ Do This
```javascript
// Simple authentication hook
const useAuth = () => {
  const [user, setUser] = useState(null);
  
  const login = async (credentials) => {
    const { user, token } = await loginUser(credentials);
    localStorage.setItem('token', token);
    setUser(user);
  };
  
  return { user, login, logout };
};
```

### ❌ Not This  
```javascript
// Over-engineered service architecture
class AuthenticationServiceFactory {
  createAuthService(): IAuthenticationStrategy {
    return new JWTAuthenticationStrategy(
      new TokenManager(),
      new UserStateManager(),
      new SecurityValidator()
    );
  }
}
```

## 🚨 Decision Framework

Before implementing anything, ask these 4 questions:

1. **Is this the simplest solution that works?**
2. **Can I implement this in under 30 minutes?**  
3. **Will a junior developer understand this in 6 months?**
4. **Am I solving a real problem or an imaginary one?**

If any answer is "no," choose a simpler approach.

## 📁 Project Structure

```
your-project/
├── .cursor/                    # Your code patterns & examples
│   ├── examples/              # Component/hook examples
│   ├── patterns/              # Architecture patterns  
│   └── guidelines/            # Project-specific rules
├── src/                       # Source code
├── tasks/                     # Generated PRDs & task lists
│   ├── prd-user-auth.md
│   └── tasks-prd-user-auth.md
└── [rule files]               # Copy the rules here
```

## 🔥 Advanced Usage

### Reference Your Own Patterns
```
@rules_local_reference.md Before implementing, review the auth pattern in .cursor/patterns/auth.md and follow the same approach
```

### Keep Dependencies Consistent  
```
@rules_dependencies.md What's the standard way to handle forms in our tech stack?
```

### Prevent Over-Engineering
```
@rules_best_practices.md I want to add user search - what's the simplest approach?
```

## 💡 Example Commands

```bash
# Start a new feature
@rules_prd.md Create a PRD for user profile editing

# Generate implementation plan  
@rules_generate_tasks.md Generate tasks from prd-user-profile.md

# Begin coding
@rules_process_task_list.md Let's implement tasks-prd-user-profile.md

# Reference existing code
@rules_local_reference.md Follow the pattern in src/components/UserForm.tsx

# Keep it simple
@rules_best_practices.md What's the minimal way to add image uploads?
```

## 🏗️ Tech Stack Defaults

**Frontend**: React + TypeScript + Tailwind + Vite  
**Backend**: Node.js + Express + Prisma + PostgreSQL  
**Testing**: Jest + React Testing Library  
**Linting**: ESLint + Prettier  

> Swap out what you need, but having defaults reduces decision fatigue.

## 🎉 Benefits

- **🚀 Ship Features Faster** - Structured workflow eliminates back-and-forth
- **🧠 Reduce Decision Fatigue** - Pre-defined patterns and tech stack
- **🔧 Maintainable Code** - Consistent structure across all features  
- **👥 Team-Ready** - Clear documentation and patterns
- **💰 Solo Founder Friendly** - Replace full engineering teams

## 🤝 Contributing

Experienced with AI coding? Share your patterns!

1. **Test** the rules on 2-3 real projects
2. **Add** improvements based on your experience  
3. **Keep** the "simplicity first" philosophy
4. **Submit** a PR with examples

## 📺 Learn More

- Watch Ryan Carson's [3-step AI workflow tutorial](https://www.lennysnewsletter.com/p/a-3-step-ai-coding-workflow-for-solo)
- Check out the original [ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks) inspiration
- [Cursor IDE Documentation](https://cursor.com/docs)

---

**Stop over-engineering. Start shipping.** 🚀

*These rules have been battle-tested across 100+ technology projects. Now it's your turn to build faster.*
