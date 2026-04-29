# Agentic Coding with Claude Code — Workshop

## 1. Vibe Coding vs. Old-School Programming

**Vibe coding:**
- Difficult to scale, locked in their ecosystem, can be very expensive, technical limitation, how to put payment, login, separate database for different users
- As well as n8n, drag and drop workflows, which can contain lots of bloat
- These products are great for prototype or proof of concept

**Old-school programmers:**
- The other side of the spectrum there are old school programmers, that do a lot of research to write their lines of codes, they read the documentation, can be slow, deadline pressure, they don't trust AI tools, and humans can make mistake, however they know in-depth the code

**The goal of this workshop:**
So the idea of this workshop is to move everyone closer to the middle here where we have AI coding agents that you can use to build robust and scalable products that you can sell to clients. That you are proud of.

---

## 2. What is a Token?

It's the AI unit.
- Token input
- Token output
- Tokens per second

If you clear the context window or clear the session the agent loses the context.

Everything you add there you are paying for it — skills, MCP servers, etc.

Models have a limited context window. When it reaches 75% it compacts or summarises, losing quality, nuances and important information.

---

## 3. Difference Between LLM and Agents

LLM are token predictors whereas agents are wrappers or harness around the LLM that can have access to tools, memory, interact with the environment, plan, act, observe.

**Examples:**
- Access to calculator tool
- Access to internet and retrieve the latest documentation since the cutoff data training might have been prior to that (e.g. October 2024)

---

## 4. What's a Context Window?

Is everything that the AI model can see in the current session.

Use `/context` and you can see:
- System prompt
- User message
- Tools and the responses
- Reasoning
- Files

It is better to have a focused context on a single feature, instead of using the 1M context window that might go on context drift problem and losing things such as *don't use library X*.

Don't rely on auto compact, it is best for you to compact yourself or clear the context window and move on to the next feature.

Keep the CW small and focused on small features. Commit each feature and start a fresh session.

If you are running a long planning agent it is better to store that in a separate MD file so you don't lose that when clearing or comparing the context window. So it is persistent.

> **Key takeaway:** the context window is not just a size limit but a quality limit.

What is a session?

---

## 5. Models and Providers

Different providers have different models.

- Some of them are **closed weights** which you can only run through an API. Top tier ones.
- Some others are **open weights** and you can run locally and deal with the infrastructure yourself or you can put in a VPS.

Reference: <https://artificialanalysis.ai/>

Different models are better/cheaper for different tasks. E.g. planning use Sonnet, coding use Opus, documentation use Haiku.

---

## 6. What is a Subagent?

The agentic coding pattern that keeps your main conversation clean and your workers focused on one job at a time.

It is like having a team in which each agent has their own context, access to tools.

- Whenever we are interacting with Claude Code we are interacting with the main agent
- They are in the `agents` folder
- You can use `/agents` to see or to create one
- Can be run in parallel
- They have context isolation
- They burn their own tokens in their own context window but return to the main thread only a summary of the response
- Keeping the main thread context window lean

**Good for:**
- Big codebase searches
- Repetitive specialist work — write documentation, test, code review
- Cheap and fast side quests, such as commit pull requests, use Haiku
- Parallel exploration

**Don't use when:**
- Chaining dependent work — they don't know the output of the other agents
- Not suitable for really small tasks, since they have an overhead, initialization tokens, return trip
- You don't need several agents for the same tasks, e.g. only one for front end
- Don't use lots of parallel agents with a powerful model, think about the token cost

**Building a sub-agent:**
- Be specific, use clear delegation
- Specify the output you want back, if needed
- Specify if parallel work needed
- One agent = one role/task

---

## 7. Statusline

If on Linux/macOS download and install `jq`:

```bash
sudo apt-get install jq
```

We will use the statusline agent.

```
/statusline I am using Linux/Windows. This needs to be set up globally. Please use a separate .sh [or ps1 for window] file for the script.
```

This should be created in your USER folder, get the path:
- Windows: `C:/Users/yourname/.claude`
- Linux: `~/.claude`

```
/statusline what is all the available data we can display in the statusline?
```

Then you can see them and choose.

```
Please add these to the statusline, in order:
- Model name, progress bar, percentage context used, tokens, git branch, project name
```

Then we need to check if `/context` matches the progress bar:

```
The progressbar and context window doesnt match. We are actually using this amount of percentage of the context window xk/yk tokens (z%)
```

If you are unsure, ask Claude to create a debug file / log file and reference to it.

```
Please assign different colours to each data point in the statusline
```

Now we can have different terminals open and we will know which branch or project we are pushing.

---

## 8. Agent Skills

Assign different capabilities to your agents — how they behave or execute a workflow.

Instead of relying on agents taking their own decisions, we can define capabilities/workflow once, package, and then make it available for others to install.

**Where to find skills:**
- Through `/skills`
- Or `/plugins` if through Claude Code marketplace
- Or through the `skills.sh` webpage — copy the npx command, install it, then run `/skills`

**A skill has:**
- Name
- Description
- Body

The body will only be pulled to memory when needed.

In the Skills folder — e.g. skill X can have scripts and reference files, like the PowerPoint skill.

We can check how much token is being used in the context with all the skills downloaded versus when the skill has been pulled to the memory. Meaning that this **progressive disclosure** keeps your context window lean.

We can build the same app but using the `frontend-design` skill.

**When to use:**
- File-format
- Team's recurrent voice like brand
- Internal domain knowledge, e.g. API convention, documentation convention
- Anything that gets repeated
- Portable expertise across tools

**Mitigate these risks:**
- Short focused descriptions
- Avoid vague descriptions
- Avoid long skills
- Prune skills you don't need
- Merge if possible
- Don't place secrets

You can create a skill that has reference to various other md files — this is OK.

**Lead the description with triggers**, for example:

> Your prompt: "i need to edit a pdf"
> Skill description should contain: *"Edit PDFs. Use when the user mentions PDFs, .pdf files"*

Write the body as a good playbook, with headings, numbered steps. Avoid blocks. If anything long, place in `/references/file.md` or `/examples`, then in the body there should be refer to this file in `/references/file.md`. Test your skill in a clean session.

```
I need you to create a new skill using your Skill Creator skill. This skill will allow us to ...
```

**Discussion questions:**
- How is a skill different from a prompt?
- How is a skill different from sub-agents?

---

## 9. Running Claude Code with a Local Model

1. Go to the Ollama webpage and install Ollama.
2. Choose the model: `gemma4`
3. Pull it:

```bash
ollama pull modelname/gemma4:26b
ollama list
ollama run gemma4:26b   # just to check
```

4. Open VSCode, create a new folder `.claude`, and create a new file `settings.json`. Inside put:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:1234"
  },
  "model": "google/gemma-4-26b-a4b"
}
```

Now when you start Claude you can see the `gemma4:26b` — say *"what model are you?"* or `/model`.

**Possible issue:** you might face an Ollama bug trying to run on CPU and it can be slow. If so you can use **LM Studio**:

- Download it for your OS
- Once inside, select a model to download — download `gemma 5 26B A4B` — then load model
- Click on **Developer**, then enable server
- Copy the URL and replace it in `settings.json`, and the same for the model name `google/gemma-4-26b-a4b`
- Then you can run Claude, say *"Hey"* inside, and put LM Studio on the side and see the processing happening

**Test prompts:**

```
Create a todo list app which trakcs the task status using a kanban board. Use a neobrutalism design. Separate the html, css and js into different files.
```

```
Please add data persistance. You can use local storage
```

---

## 10. Using Claude Code with an OpenAI API Key

### 1. Get the translator

```bash
git clone https://github.com/fuergaosi233/claude-code-proxy
cd claude-code-proxy
cp .env.example .env
```

### 2. Edit `.env`

Put your OpenAI key and the models:

```env
OPENAI_API_KEY=sk-your-openai-key-here
OPENAI_BASE_URL=https://api.openai.com/v1
BIG_MODEL=gpt-5.3-codex
SMALL_MODEL=gpt-5.4-mini
```

### 3. Start the translator

Leave this terminal running:

```bash
python start_proxy.py
```

### 4. Edit `~/.claude/settings.json`

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://127.0.0.1:8082",
    "ANTHROPIC_AUTH_TOKEN": "anything"
  }
}
```

### 5. Run Claude Code

In a new terminal:

```bash
claude
```

Then type `/status` to confirm the base URL shows `127.0.0.1:8082`.

### Fallback

If `/status` does not show the right URL, add this to `~/.bashrc`:

```bash
export ANTHROPIC_BASE_URL=http://127.0.0.1:8082
export ANTHROPIC_AUTH_TOKEN=anything
```

Then `source ~/.bashrc` and run `claude` again.

### If you were logged in before

Run `/logout` inside Claude Code once to clear cached credentials.

---

## 11. Hands-On Exercise

You will create a **restaurant website**, with the menu, with title, images, prices, description, food restrictions. And a reservation option.

**Instructions:**
- Deploy multiple review agents to check the plan
- Use multiple planning agents to create a `plan.md` file that has phases and that can be run in parallel
- Deploy multiple coding agents to work in parallel through the phases
- Deploy multiple testing / deep-dive agents to test the website (Playwright?)

**Questions to consider:**
- Which agents do you need to create?
- Which skills do they need to have access to?
- What will be your tech stack?
- Can you use the Claude Code planning mode to go through interactive prompts to choose the right tech stack and so on?

**Hints:**
- You can create a skill that generates images using stable diffusion
- You can create a folder with `design-system` to keep the design standard

bonus: MCP playwright to use in an testing agent