# Creative Complaint Handler LangChain Lab

This lab shows how to build a fun LangChain agent that handles complaints using themed tools inspired by the Upside Down.

The goal is to help beginners understand:

- how to set up a LangChain notebook
- how to create custom tools
- how to build an agent that can choose tools on its own
- how to test the agent with sample inputs
- how to analyze tool usage and compare it with a structured approach

## Project Files

- `creative_complaint_handler_langchain.ipynb` - the main notebook for the lab
- `.env` - stores your OpenAI API key
- `.gitignore` - keeps local secrets and unwanted files out of git

## What You Need

Before running the notebook, make sure you have:

- Python installed
- a valid OpenAI API key
- Jupyter Notebook or VS Code notebook support

## Step-by-Step Guide

### Step 1: Setup

In the first step, the notebook:

- installs the required packages
- loads environment variables from `.env`
- checks for `OPENAI_API_KEY`
- creates the `ChatOpenAI` model

If your key is missing, add it to `.env` like this:

```env
OPENAI_API_KEY=your_api_key_here
```

### Step 2: Create Creative Tools

This step defines four custom tools:

- `consult_demogorgon`
- `check_hawkins_records`
- `cast_interdimensional_spell`
- `gather_party_wisdom`

These tools do not call real external systems. They return creative responses so you can focus on how agents use tools.

What beginners should notice:

- each tool has a clear name
- each tool has a docstring that explains what it does
- the `@tool` decorator turns a regular function into a LangChain tool

### Step 3: Create Agent with Tools

This is where the agent is created.

The notebook:

- creates a prompt that encourages creative problem-solving
- connects the prompt to the tools
- builds an `AgentExecutor`

The agent can now decide which tool to use based on the complaint it receives.

### Step 4: Test with Sample Complaints

This step runs the agent on a few sample complaints such as:

- demogorgon behavior
- portal timing
- psychic abilities
- strange electrical effects

The purpose is to see whether the agent:

- selects useful tools
- combines tool outputs into a response
- stays creative while still being helpful

### Step 5: Analyze Agent Behavior

This step helps you understand what happened during the runs.

It now includes:

- a tool usage tracker
- a summary table for tool counts
- tool chaining patterns
- a comparison between the agent and a structured baseline

This is useful because it shows the difference between:

- a flexible agent that chooses tools dynamically
- a structured approach that follows fixed rules

## How to Run the Lab

1. Open `creative_complaint_handler_langchain.ipynb`
2. Run the setup cell in Step 1
3. Make sure your `.env` file contains `OPENAI_API_KEY`
4. Run the creative tools cell in Step 2
5. Run the agent setup cell in Step 3
6. Run the test complaints in Step 4
7. Run the analysis cell in Step 5

## What You Should Expect

When everything is working, the notebook should:

- create the creative tools successfully
- build an agent that can call those tools
- print responses for sample complaints
- show a summary of tool usage
- compare agent behavior with a structured baseline

## Beginner Notes

- If a cell fails, run the cells above it again first.
- If you change the tools, rerun the agent setup cell so the agent sees the latest tool list.
- If you update `.env`, restart the notebook kernel so the new API key is loaded.

## Possible Next Improvements

- add more creative tools
- log tool calls to a file
- use real data instead of simulated themed responses
- turn the analysis into charts

## License

Use this lab for learning and experimentation.

