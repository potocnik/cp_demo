# Getting Started with VS Code & GitHub Copilot — Followup Guide

Hi everyone! Thanks for attending the CoPilot presentation. This guide will help you get everything set up so you can start using these amazing tools yourself.

Don't worry if you're not super technical — we'll walk through everything step by step!

---

## What You'll Need

- A Windows computer (these instructions are for Windows, but the process is similar on Mac/Linux)
- An internet connection
- About 30-45 minutes to set everything up
- A GitHub account (we'll help you create one if needed)

---

## Step 1: Download and Install VS Code (5 minutes)

VS Code (Visual Studio Code) is a free code editor from Microsoft that works with Copilot.

1. **Go to the VS Code website:**
   - Open your web browser and go to: https://code.visualstudio.com

2. **Download VS Code:**
   - Click the big blue "Download for Windows" button
   - The file will be called something like `VSCodeUserSetup-x64-1.XX.X.exe`
   - Save it to your Downloads folder

3. **Install VS Code:**
   - Find the downloaded file and double-click it
   - Click "Yes" when Windows asks if you want to allow the app to make changes
   - Follow the installation wizard:
     - Accept the license agreement
     - **Important:** Check the box that says "Add to PATH" (makes it easier to use later)
     - Check "Create a desktop icon" if you want one
     - Click "Install"
   - Click "Finish" when done

4. **Launch VS Code:**
   - Double-click the VS Code icon on your desktop, or
   - Search for "Visual Studio Code" in the Windows Start menu

---

## Step 2: Create a GitHub Account (5 minutes)

You need a GitHub account to use Copilot. If you already have one, skip to Step 3!

1. **Go to GitHub:**
   - Open your browser and go to: https://github.com

2. **Sign up:**
   - Click "Sign up" in the top right corner
   - Enter your email address
   - Create a password (make it strong!)
   - Choose a username (this will be public)
   - Complete the verification puzzle
   - Click "Create account"

3. **Verify your email:**
   - GitHub will send you an email
   - Open it and click the verification link

**Tip:** Write down your username and password somewhere safe!

---

## Step 3: Configure GitHub Copilot in VS Code (10 minutes)

### Install the GitHub Copilot Extension

1. **Open VS Code** (if it's not already open)

2. **Open the Extensions panel:**
   - Click the blocks icon on the left sidebar (it looks like four squares), OR
   - Press `Ctrl+Shift+X` on your keyboard

3. **Search for Copilot:**
   - Type "GitHub Copilot" in the search box at the top
   - Look for the extension published by "GitHub"
   - Click the blue "Install" button

4. **Wait for installation:**
   - It should only take a few seconds
   - You'll see a "Installing..." message, then it will say "Installed"

### Sign in to GitHub

1. **VS Code will prompt you to sign in:**
   - A notification should pop up asking you to sign in to GitHub
   - Click "Sign in to GitHub"

2. **Authorize in your browser:**
   - Your browser will open
   - Click "Authorize Visual-Studio-Code"
   - You may need to enter your GitHub password

3. **Return to VS Code:**
   - The browser should say "Success! You may close this tab"
   - Go back to VS Code — you should now be signed in!

### Activate Copilot

- If you see a notification about Copilot, follow the prompts
- You may need to start a free trial or activate your subscription (see next section)

---

## Step 4: Copilot Free vs. Paid Versions

GitHub offers different tiers for Copilot. Here's what you need to know:

### **Free Version (GitHub Copilot Free)**
- **Cost:** $0/month
- **What you get:**
  - Limited number of code completions per month
  - Access to basic code suggestions
  - Works in VS Code
  - Good for learning and small projects

### **Paid Version (GitHub Copilot Individual)**
- **Cost:** $10/month or $100/year
- **What you get:**
  - Unlimited code completions
  - Faster response times
  - Access to Copilot Chat (conversational AI in VS Code)
  - Priority access to new features
  - Better for daily use and larger projects

### **Enterprise/Business Versions**
- For teams and companies
- $19-$39 per user/month
- Includes admin controls, policy management, and more

### **How to Choose:**
Start with the **free version** to try it out! You can always upgrade later if you find it useful.

### **Activating:**
1. Go to https://github.com/settings/copilot
2. Choose your plan (Free, Individual, etc.)
3. Follow the prompts to activate

---

## Step 5: Install Useful Extensions (5 minutes)

Let's install two helpful extensions for our demos:

### Extension 1: Markdown Preview

This lets you preview markdown files (like this one!) beautifully.

1. Open Extensions panel (`Ctrl+Shift+X`)
2. Search for "Markdown Preview Enhanced"
3. Find the one by "Yiyi Wang" (or just "Markdown All in One" by "Yu Zhang")
4. Click "Install"

**How to use it:**
- Open any `.md` file
- Press `Ctrl+Shift+V` to see a preview
- Or right-click the file and choose "Open Preview to the Side"

### Extension 2: Draw.io Integration

This lets you create diagrams right in VS Code!

1. Open Extensions panel (`Ctrl+Shift+X`)
2. Search for "Draw.io Integration"
3. Find the one by "Henning Dieterichs"
4. Click "Install"

**How to use it:**
- Create a new file with a `.drawio.svg` or `.drawio.png` extension
- It will open the diagram editor automatically
- Save your diagrams in your project!

---

## Step 6: Create Your First Project (5 minutes)

Let's create a folder for experimenting with Copilot!

### Create a New Directory

1. **Open File Explorer:**
   - Press `Windows key + E`

2. **Navigate to where you want to work:**
   - For example: `C:\Users\YourName\Documents\`

3. **Create a new folder:**
   - Right-click in the empty space
   - Choose "New" → "Folder"
   - Name it something like "CopilotDemo" or "MyFirstProject"

### Open the Folder in VS Code

1. **In VS Code, click "File" → "Open Folder..."**
   - Or press `Ctrl+K` then `Ctrl+O`

2. **Navigate to your new folder:**
   - Find "CopilotDemo" (or whatever you named it)
   - Click on the folder once to select it
   - Click "Select Folder"

3. **Trust the workspace:**
   - VS Code may ask "Do you trust the authors?"
   - Click "Yes, I trust the authors"

You should now see your folder name in the left sidebar (Explorer panel)!

---

## Step 7: Your First Copilot Test! (10 minutes)

Let's create a simple Python script with Copilot's help.

### Create a New File

1. **In VS Code, create a new file:**
   - Click "File" → "New File" or press `Ctrl+N`
   - Click "File" → "Save As..." or press `Ctrl+S`
   - Name it `hello.py`
   - Save it in your CopilotDemo folder

### Write a Prompt for Copilot

2. **Type a comment describing what you want:**
   ```python
   # Create a function that greets a user by name and tells them the current time
   ```

3. **Press Enter and wait:**
   - Copilot should suggest code in gray text
   - If you see a suggestion, press `Tab` to accept it
   - If not, try pressing `Ctrl+Enter` to open the Copilot suggestions panel

4. **Keep going:**
   - Add another comment:
   ```python
   # Call the function with the name "Alice"
   ```
   - Press Enter and accept Copilot's suggestion

### Your First Working Program!

You should have something like this:

```python
# Create a function that greets a user by name and tells them the current time
def greet_user(name):
    from datetime import datetime
    current_time = datetime.now().strftime("%H:%M:%S")
    print(f"Hello, {name}! The current time is {current_time}")

# Call the function with the name "Alice"
greet_user("Alice")
```

**Congratulations!** You just wrote code with AI assistance! 🎉

---

## Understanding Copilot Modes

Copilot has different ways of helping you. Here's a quick overview:

### 1. **Inline Suggestions** (Default Mode)
- **What it is:** Gray text appears as you type
- **When to use:** Writing code line by line
- **How to use:**
  - Type normally
  - Press `Tab` to accept
  - Press `Esc` to reject
  - Press `Alt+]` to see the next suggestion
  - Press `Alt+[` to see the previous suggestion

### 2. **Copilot Chat** (Paid version feature)
- **What it is:** A chat window where you can ask questions
- **When to use:** When you want to discuss code, ask for explanations, or get help
- **How to use:**
  - Press `Ctrl+Shift+I` or click the chat icon
  - Type your question like "How do I read a file in Python?"
  - Get conversational responses

### 3. **Inline Chat** (Paid version feature)
- **What it is:** Chat directly in your code editor
- **When to use:** Quick questions or edits to code you're looking at
- **How to use:**
  - Press `Ctrl+I` while in a file
  - Ask a question about the current code
  - Accept or reject suggestions

**Note:** If you're on the free version, you'll mainly use inline suggestions. Chat features require the paid version.

---

## Available AI Models & Usage

GitHub Copilot uses different AI models behind the scenes. Here's what you should know:

### Models Used by Copilot

1. **GPT-4** (for paid plans with Chat)
   - Most powerful
   - Better at complex reasoning
   - Used for Copilot Chat

2. **GPT-3.5 / Codex** (for completions)
   - Fast and efficient
   - Great for code completions
   - What powers the inline suggestions

### Usage Limits

- **Free version:** Limited completions per month (exact number varies)
- **Paid version:** Effectively unlimited for normal use
- **Chat:** Paid users get more chat interactions per day

### Data & Privacy

- Your code snippets may be used to improve Copilot (you can opt out in settings)
- GitHub provides privacy controls in your account settings
- Enterprise versions offer better data protection

**Where to check your usage:**
- Visit https://github.com/settings/copilot
- Look for usage statistics and settings

---

## Quick Reference: Commands (/) and References (#)

During the presentation, we talked about special syntax for working with Copilot. Here's a summary:

### Commands (/) — Only in Copilot Chat (Paid)

Commands are shortcuts you can use in the Copilot Chat to perform specific tasks.

**Common commands:**
- `/explain` — Explain selected code
- `/fix` — Fix problems in selected code
- `/tests` — Generate tests for selected code
- `/help` — Show available commands
- `/clear` — Clear the chat history

**Example:**
1. Select some code in your editor
2. Open Copilot Chat (`Ctrl+Shift+I`)
3. Type `/explain` and press Enter
4. Copilot explains what the code does

### References (#) — Only in Copilot Chat (Paid)

References let you point Copilot to specific files, symbols, or context.

**Common references:**
- `#file:filename.py` — Reference a specific file
- `#selection` — Reference currently selected code
- `#codebase` — Reference the entire project
- `#terminal` — Reference terminal output

**Example:**
- In Copilot Chat, type: `How can I improve #file:hello.py?`
- Copilot will read `hello.py` and give suggestions

### When to Use Them

- **Use commands (/)** when you want Copilot to perform a specific action (explain, fix, test)
- **Use references (#)** when you want Copilot to look at specific parts of your code
- **Combine them:** `/fix #selection` to fix the selected code

**Remember:** These features are only available in the **paid version** of Copilot that includes Chat!

---

## Optional (Advanced): Create a GitHub Repository

Want to save your code to the cloud? Create a GitHub repository!

### Why Create a Repository?

- **Backup:** Your code is saved online
- **Version control:** Track changes over time
- **Share:** Show your work to others (or keep it private)
- **Collaborate:** Work with others on the same code

### Steps to Create a Private Repository

1. **Go to GitHub:**
   - Open https://github.com
   - Sign in if you're not already

2. **Create a new repository:**
   - Click the "+" in the top right
   - Choose "New repository"
   - Give it a name (e.g., "CopilotDemo")
   - Add a description (optional)
   - Choose "Private" (keeps it secret)
   - Don't check "Initialize with README" (we'll do it ourselves)
   - Click "Create repository"

3. **Connect VS Code to GitHub:**
   - In VS Code, open the folder you want to push
   - Click the Source Control icon (looks like a branch, 3rd icon on the left)
   - Click "Initialize Repository"
   - You'll see your files listed as "Changes"

4. **Commit your files:**
   - Type a message like "Initial commit" in the message box
   - Click the checkmark above the message box
   - Your files are now "committed" (saved in version control)

5. **Push to GitHub:**
   - Click the three dots (•••) in the Source Control panel
   - Choose "Remote" → "Add Remote"
   - Go back to GitHub and copy the repository URL (should be on the screen)
   - Paste it in VS Code and press Enter
   - Give the remote a name: "origin"
   - Click "Publish Branch" or the cloud icon with an arrow
   - Your code is now on GitHub!

**Troubleshooting:**
- If you get an authentication error, VS Code may prompt you to sign in to GitHub again
- Follow the prompts to authorize VS Code

---

## Optional (Advanced): MCP Servers

**MCP (Model Context Protocol)** is an advanced feature for connecting Copilot to external data sources and tools.

### What Are MCP Servers?

MCP servers are special programs that:
- Extend Copilot's capabilities
- Give it access to external data (databases, APIs, files)
- Let you create custom tools and commands

### How MCP Works — Simple Diagram

```
┌─────────────────┐
│   VS Code +     │
│  GitHub Copilot │
│                 │
└────────┬────────┘
         │
         │ (requests data/actions)
         │
┌────────▼────────┐
│   MCP Server    │  ← Your custom server
│                 │
└────────┬────────┘
         │
         │ (fetches data)
         │
┌────────▼────────┐
│  External       │
│  Resources:     │
│  • Databases    │
│  • APIs         │
│  • Files        │
│  • Tools        │
└─────────────────┘
```

### When to Use MCP Servers

**Use MCP when you want Copilot to:**
- Access your company's internal database
- Read from specialized file formats
- Integrate with third-party services (Slack, Jira, etc.)
- Use custom tools specific to your workflow
- Work with sensitive data that stays on your servers

### Examples of MCP Use Cases

1. **Corporate Compliance:**
   - MCP server reads company policy documents
   - Copilot can answer questions about policies
   - All data stays internal (secure!)

2. **Customer Support:**
   - MCP connects to your CRM system
   - Copilot can look up customer information
   - Helps draft personalized responses

3. **Data Analysis:**
   - MCP connects to your database
   - Copilot generates SQL queries
   - Helps visualize data

### Setting Up MCP (Very Brief)

**This is advanced!** Only try this if you're comfortable with technical setup:

1. Create a simple server (Node.js, Python, etc.)
2. Implement the MCP protocol (see Microsoft's documentation)
3. Configure VS Code to connect to your MCP server
4. Use Copilot with access to your custom data!

**Resources:**
- Search for "Model Context Protocol" in the VS Code documentation
- Check out the MCP GitHub repository for examples
- Start simple: create a server that reads local files

**Remember:** MCP is powerful but complex. Start with basic Copilot features first, then explore MCP when you have a specific need!

---

## Summary & Next Steps

Congratulations on setting up VS Code and GitHub Copilot! Here's what you accomplished:

✅ Installed VS Code  
✅ Created a GitHub account  
✅ Set up GitHub Copilot  
✅ Installed helpful extensions  
✅ Created your first project  
✅ Wrote code with AI assistance  
✅ Learned about Copilot modes and features

### What to Do Next

1. **Practice daily:**
   - Try using Copilot for 15-30 minutes each day
   - Write simple scripts (calculators, to-do lists, data parsers)

2. **Experiment with prompts:**
   - Try different ways of describing what you want
   - More detailed comments = better suggestions

3. **Explore other languages:**
   - Try JavaScript, HTML/CSS, or whatever interests you
   - Copilot works with 30+ languages!

4. **Consider upgrading:**
   - After a week or two, decide if the paid version is worth it
   - The Chat feature is really helpful for learning!

5. **Join the community:**
   - GitHub Discussions: https://github.com/orgs/community/discussions
   - VS Code Discord servers
   - Local coding meetups

### Getting Help

If you run into issues:
- **VS Code Help:** Press `F1` and search for what you need
- **Copilot Issues:** https://github.com/community/community/discussions
- **VS Code Docs:** https://code.visualstudio.com/docs
- **Reach out:** Feel free to email or message with questions!

---

## Resources & Links

### Official Documentation
- **VS Code:** https://code.visualstudio.com/docs
- **GitHub Copilot:** https://docs.github.com/copilot
- **Markdown Guide:** https://www.markdownguide.org

### Learning Resources
- **VS Code Tips:** https://code.visualstudio.com/docs/getstarted/tips-and-tricks
- **Copilot Quickstart:** https://docs.github.com/copilot/quickstart
- **Free Coding Courses:** https://www.freecodecamp.org

### Extensions Mentioned
- **Markdown Preview Enhanced:** by Yiyi Wang
- **Markdown All in One:** by Yu Zhang
- **Draw.io Integration:** by Henning Dieterichs

---

## Thank You!

Thanks again for attending the presentation! I hope this guide helps you get started with these powerful tools.

Remember: **AI is a tool to augment your creativity, not replace it.** Use Copilot to speed up boring tasks and spend more time on the interesting parts of your projects!

Happy coding! 🚀

---

*Questions? Feedback? Found a typo?*  
*Feel free to reach out anytime!*

---

**Last updated:** December 2025
