# 🚀 10-Day Kiro Challenge

Welcome to the 10-Day Kiro Challenge! This gamified learning experience will transform you from a Kiro novice to a power user. Each day builds on the previous, creating a complete project while mastering Kiro's capabilities.

## 🎯 Challenge Overview

You'll build a **Task Management API** with full documentation, tests, and automation - all while learning Kiro's most powerful features.

**What You'll Master:**
- Context management and efficient prompting
- Agent Steering for team standards
- Agent Hooks for automation
- Spec-Driven Development
- Kiro CLI workflows
- Advanced IDE features

---

## 📅 Day 1: First Steps with Context Management
**Difficulty:** ⭐ Beginner  
**Focus:** IDE Basics & Context Management  
**Time:** 30-45 minutes

### Challenge
Create a new Node.js project structure and learn to use Kiro's context features effectively.

### Tasks
1. Start a new chat with Kiro in the IDE
2. Ask Kiro to create a basic Node.js project structure with:
   - `package.json` with Express.js
   - Basic folder structure (`src/`, `tests/`, `docs/`)
   - A simple `README.md`
3. Use `#File` to reference the `package.json` and ask Kiro to add nodemon as a dev dependency
4. Use `#Folder` to reference the `src/` folder and ask Kiro to create a basic Express server in `src/index.js`

### Success Criteria
- [ ] Project structure created
- [ ] You successfully used `#File` context reference
- [ ] You successfully used `#Folder` context reference
- [ ] Express server runs with `node src/index.js`

### Learning Points
- How to start conversations with Kiro
- Using `#File` and `#Folder` for precise context
- Kiro can scaffold projects quickly

---

## 📅 Day 2: Introduction to Agent Steering
**Difficulty:** ⭐⭐ Beginner-Intermediate  
**Focus:** Agent Steering & Team Standards  
**Time:** 45-60 minutes

### Challenge
Create your first steering file to establish coding standards for your project.

### Tasks
1. Create a `.kiro/steering/` directory in your project
2. Ask Kiro to create a steering file called `coding-standards.md` with these rules:
   - All functions must have JSDoc comments
   - Use async/await instead of promises
   - Error handling must use try-catch blocks
   - All API responses must follow format: `{ success: boolean, data: any, error?: string }`
3. Test the steering by asking Kiro to create a new file `src/controllers/taskController.js` with a function to get all tasks
4. Verify the generated code follows your steering rules

### Success Criteria
- [ ] Steering file created in `.kiro/steering/coding-standards.md`
- [ ] Generated code includes JSDoc comments
- [ ] Generated code uses async/await
- [ ] Response format matches your standard

### Learning Points
- Steering files guide Kiro's behavior automatically
- Team standards can be codified and enforced
- Steering applies to all future interactions

---

## 📅 Day 3: Building with Specs - Part 1
**Difficulty:** ⭐⭐ Intermediate  
**Focus:** Spec-Driven Development Basics  
**Time:** 60-75 minutes

### Challenge
Create your first Spec to formally design a feature before implementation.

### Tasks
1. Create a `.kiro/specs/` directory
2. Create a spec file: `.kiro/specs/task-api-endpoints.md`
3. Work with Kiro to document these requirements in the spec:
   - **Feature:** RESTful Task API
   - **Endpoints:** GET /tasks, POST /tasks, PUT /tasks/:id, DELETE /tasks/:id
   - **Data Model:** Task { id, title, description, status, createdAt, updatedAt }
   - **Validation:** Title required, status must be 'pending', 'in-progress', or 'completed'
4. Ask Kiro to review the spec and suggest improvements
5. Don't implement yet - just finalize the spec

### Success Criteria
- [ ] Spec file created with clear requirements
- [ ] All endpoints documented
- [ ] Data model defined
- [ ] Validation rules specified
- [ ] Kiro reviewed and you incorporated feedback

### Learning Points
- Specs formalize requirements before coding
- Iterating on design is cheaper than iterating on code
- Specs serve as documentation and implementation guide

---

## 📅 Day 4: Building with Specs - Part 2
**Difficulty:** ⭐⭐⭐ Intermediate  
**Focus:** Spec Implementation  
**Time:** 60-90 minutes

### Challenge
Implement the Task API using your spec as the source of truth.

### Tasks
1. Reference your spec using `#File .kiro/specs/task-api-endpoints.md`
2. Ask Kiro to implement the endpoints according to the spec
3. Ensure implementation includes:
   - Route definitions in `src/routes/taskRoutes.js`
   - Controller logic in `src/controllers/taskController.js`
   - In-memory data store in `src/models/taskModel.js`
   - Input validation middleware
4. Test each endpoint manually using curl or Postman
5. Update the spec with any changes made during implementation

### Success Criteria
- [ ] All 4 endpoints implemented
- [ ] Code follows your steering rules from Day 2
- [ ] Validation works correctly
- [ ] Spec updated to reflect final implementation
- [ ] All endpoints tested and working

### Learning Points
- Specs guide implementation
- Specs are living documents
- Implementation reveals design gaps

---

## 📅 Day 5: Kiro CLI Fundamentals
**Difficulty:** ⭐⭐ Intermediate  
**Focus:** CLI Workflows  
**Time:** 45-60 minutes

### Challenge
Learn to use Kiro CLI for quick tasks and automation.

### Tasks
1. Open your terminal and explore Kiro CLI: `kiro --help`
2. Use CLI to add error handling to your task controller:
   ```bash
   kiro chat "Add try-catch error handling to all functions in src/controllers/taskController.js"
   ```
3. Use CLI to generate a utility file:
   ```bash
   kiro chat "Create src/utils/logger.js with functions for info, warn, and error logging"
   ```
4. Use CLI with file context:
   ```bash
   kiro chat --files src/index.js "Add the logger to this file and log server startup"
   ```
5. Compare CLI vs IDE workflows - when would you use each?

### Success Criteria
- [ ] Successfully ran at least 3 Kiro CLI commands
- [ ] Error handling added via CLI
- [ ] Logger utility created via CLI
- [ ] Logger integrated into existing code
- [ ] You understand CLI vs IDE use cases

### Learning Points
- CLI is great for quick, focused tasks
- CLI can be scripted and automated
- `--files` flag provides context to CLI
- IDE is better for exploratory work, CLI for targeted changes

---

## 📅 Day 6: Agent Hooks - Automation Magic
**Difficulty:** ⭐⭐⭐ Intermediate-Advanced  
**Focus:** Agent Hooks & Automation  
**Time:** 60-75 minutes

### Challenge
Create Agent Hooks to automate repetitive tasks in your workflow.

### Tasks
1. Open the Agent Hooks UI (Command Palette → "Open Kiro Hook UI")
2. Create Hook #1 - "Update Tests on Save":
   - Trigger: When you save a file in `src/controllers/`
   - Action: Send message to agent: "Update the corresponding test file in tests/ to match any changes in #File"
3. Create Hook #2 - "Lint Check":
   - Trigger: Manual button
   - Action: Execute shell command: `npm run lint`
4. Create Hook #3 - "Session Reminder":
   - Trigger: On new session
   - Action: Send message: "Remember to follow the coding standards in .kiro/steering/coding-standards.md"
5. Test each hook by triggering it

### Success Criteria
- [ ] Three hooks created successfully
- [ ] "Update Tests on Save" hook triggers when saving controller files
- [ ] Manual lint hook executes successfully
- [ ] Session reminder appears on new chat
- [ ] You understand hook trigger types

### Learning Points
- Hooks automate repetitive tasks
- Hooks can trigger on events or manually
- Hooks can send messages or run commands
- Hooks save time and enforce consistency

---

## 📅 Day 7: Advanced Context with #Codebase
**Difficulty:** ⭐⭐⭐ Advanced  
**Focus:** Codebase Search & Context  
**Time:** 45-60 minutes

### Challenge
Use advanced context features to refactor and improve your codebase.

### Tasks
1. Ensure your codebase is indexed (Kiro does this automatically)
2. Use `#Codebase` to ask: "Find all places where we handle task validation"
3. Use `#Codebase` to ask: "Show me all functions that interact with the task data store"
4. Ask Kiro to create a centralized validation module:
   - "Using #Codebase context, extract all validation logic into src/validators/taskValidator.js"
5. Use `#Problems` to check for any issues introduced
6. Use `#Git Diff` to review all changes made

### Success Criteria
- [ ] Successfully used `#Codebase` for searching
- [ ] Validation logic centralized
- [ ] No new problems introduced (check with `#Problems`)
- [ ] Reviewed changes with `#Git Diff`
- [ ] Code still works after refactoring

### Learning Points
- `#Codebase` searches across entire project
- Centralized logic is easier to maintain
- `#Problems` helps catch issues early
- `#Git Diff` helps review changes before committing

---

## 📅 Day 8: Complex Spec with External References
**Difficulty:** ⭐⭐⭐⭐ Advanced  
**Focus:** Advanced Spec Features  
**Time:** 75-90 minutes

### Challenge
Create a spec that references external files and implements authentication.

### Tasks
1. Create an OpenAPI spec file: `docs/api-spec.yaml` for your Task API
2. Create a new spec: `.kiro/specs/authentication.md`
3. In the spec, reference the OpenAPI spec using: `#[[file:docs/api-spec.yaml]]`
4. Define authentication requirements:
   - JWT-based authentication
   - Login endpoint: POST /auth/login
   - Protected routes require valid JWT
   - Middleware to verify tokens
5. Ask Kiro to implement authentication according to the spec
6. Update your OpenAPI spec to include auth endpoints
7. Test authentication flow

### Success Criteria
- [ ] OpenAPI spec created
- [ ] Authentication spec references OpenAPI spec
- [ ] JWT authentication implemented
- [ ] Protected routes require authentication
- [ ] Login endpoint works
- [ ] OpenAPI spec updated with auth

### Learning Points
- Specs can reference external files
- OpenAPI specs integrate with Kiro workflows
- Complex features benefit from detailed specs
- External references keep specs DRY

---

## 📅 Day 9: Multi-File Refactoring & Testing
**Difficulty:** ⭐⭐⭐⭐ Advanced  
**Focus:** Complex Refactoring & Test Generation  
**Time:** 90-120 minutes

### Challenge
Perform a major refactoring and generate comprehensive tests.

### Tasks
1. Create a new steering file: `.kiro/steering/testing-standards.md`
   - All tests use Jest
   - Minimum 80% code coverage
   - Test file naming: `*.test.js`
   - Include unit and integration tests
2. Ask Kiro to refactor your project to use a proper database layer:
   - Create `src/db/database.js` with connection logic
   - Create `src/repositories/taskRepository.js` for data access
   - Update controllers to use repository pattern
3. Generate comprehensive tests:
   - "Generate unit tests for all controllers following #File .kiro/steering/testing-standards.md"
   - "Generate integration tests for all API endpoints"
4. Run tests and fix any failures
5. Use `#Terminal` to show Kiro test output if there are failures

### Success Criteria
- [ ] Testing standards steering file created
- [ ] Repository pattern implemented
- [ ] Controllers refactored to use repositories
- [ ] Unit tests generated and passing
- [ ] Integration tests generated and passing
- [ ] Code follows both coding and testing standards

### Learning Points
- Multiple steering files work together
- Large refactorings are manageable with Kiro
- Test generation follows your standards
- `#Terminal` helps debug test failures

---

## 📅 Day 10: Complete Automation Pipeline
**Difficulty:** ⭐⭐⭐⭐⭐ Expert  
**Focus:** Full Workflow Integration  
**Time:** 90-120 minutes

### Challenge
Create a complete automated development workflow using everything you've learned.

### Tasks
1. Create a comprehensive spec: `.kiro/specs/ci-cd-pipeline.md`
   - Define CI/CD requirements
   - Linting, testing, and build steps
   - Documentation generation
2. Create additional hooks:
   - "Pre-commit Check": Runs tests before allowing commits
   - "Documentation Update": Updates API docs when routes change
   - "Code Review": Analyzes changed files for potential issues
3. Use Kiro CLI to create a script: `scripts/dev-workflow.sh`
   ```bash
   kiro chat "Create a bash script that runs lint, tests, and generates API documentation"
   ```
4. Create a final steering file: `.kiro/steering/documentation.md`
   - All public APIs must be documented
   - README must be kept up-to-date
   - Include usage examples
5. Ask Kiro to generate complete project documentation:
   - Update README with full project overview
   - Create CONTRIBUTING.md
   - Create API.md with all endpoints
6. Set up a hook that reminds you to update docs when adding new endpoints

### Success Criteria
- [ ] CI/CD spec created
- [ ] Three new automation hooks working
- [ ] Dev workflow script created and functional
- [ ] Documentation steering file created
- [ ] Complete documentation generated
- [ ] All hooks, steering, and specs working together harmoniously
- [ ] You can explain the entire workflow to a teammate

### Learning Points
- Kiro features work together synergistically
- Automation reduces cognitive load
- Good documentation is maintainable with Kiro
- Specs + Steering + Hooks = Powerful workflow

---

## 🏆 Challenge Complete!

Congratulations! You've completed the 10-Day Kiro Challenge. You've built a complete Task Management API with:

✅ RESTful endpoints with validation  
✅ JWT authentication  
✅ Repository pattern architecture  
✅ Comprehensive test suite  
✅ Complete documentation  
✅ Automated workflows with hooks  
✅ Team standards with steering  
✅ Spec-driven development process  

### 🎯 Next Steps

1. **Share Your Success**: Show your team what you built
2. **Create Team Steering**: Adapt your steering files for team use
3. **Build More Hooks**: Identify repetitive tasks to automate
4. **Teach Others**: Help teammates through the challenge
5. **Go Deeper**: Explore MCP servers and advanced Kiro features

### 📊 Self-Assessment

Rate yourself (1-5) on these skills:

- [ ] Context management (#File, #Folder, #Codebase)
- [ ] Agent Steering creation and usage
- [ ] Spec-Driven Development
- [ ] Agent Hooks for automation
- [ ] Kiro CLI proficiency
- [ ] Multi-file refactoring with Kiro
- [ ] Test generation and debugging
- [ ] Documentation with Kiro

### 🎓 Bonus Challenges

Ready for more? Try these:

1. **MCP Integration**: Add an MCP server (like AWS docs) and use it in your project
2. **Multi-Language**: Port your API to Python or Go using Kiro
3. **Frontend**: Build a React frontend for your API
4. **Advanced Hooks**: Create hooks that integrate with your CI/CD
5. **Custom Steering**: Create language-specific steering for your team's tech stack

---

## 💡 Tips for Success

- **Don't Rush**: Each day builds on the previous - take your time
- **Experiment**: Try different ways of prompting Kiro
- **Ask Questions**: Kiro can explain concepts - use it as a learning tool
- **Iterate**: If something doesn't work perfectly, refine and try again
- **Document**: Keep notes on what works well for you
- **Share**: Discuss challenges and solutions with your team

## 🆘 Getting Help

- **Stuck?** Ask Kiro: "Explain how [feature] works in Kiro"
- **Errors?** Use `#Problems` and `#Terminal` to give Kiro context
- **Confused?** Review the learning points for each day
- **Need Ideas?** Ask Kiro for alternative approaches

---

**Happy Coding! 🚀**

*Remember: The goal isn't just to complete the challenge, but to internalize these workflows so they become second nature in your daily development.*
