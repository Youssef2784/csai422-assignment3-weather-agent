# Assignment 3 — Weather chatbot (tools + reasoning)

This is a small command-line assistant that answers weather questions using real data. It talks to an LLM with function calling, and can use a calculator for comparisons. There’s a basic mode, a “think step by step” mode, and an advanced mode with safer tools and parallel calls when it makes sense.

## How to run it

**1.** Go into this folder and (optionally) make a virtual environment:

```bash
cd "Assignment 3"
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**2.**  add your keys:

- `API_KEY`, `BASE_URL`, `LLM_MODEL` — whatever your course or OpenAI-compatible provider gives you.
- `WEATHER_API_KEY` — sign up at [weatherapi.com](https://www.weatherapi.com/); the free tier is enough for this.

**3.** Start the program:

```bash
python conversational_agent.py
```

You’ll get a menu: **1** = basic weather only, **2** = weather + calculator with clearer reasoning instructions, **3** = advanced (multi-step, parallel tool runs, optional JSON output). If you only press Enter at the menu, it will ask again instead of guessing.

You can also skip the menu and pick the mode from the command line:

```bash
python conversational_agent.py 1
python conversational_agent.py --mode 2
```

Don’t commit `.env` or put real keys on GitHub.

## Bonus mode (optional)

If you did the bonus task, you can compare all three agents on one question and save ratings to a CSV:

```bash
python conversational_agent.py --bonus "Compare the current weather in Cairo, Riyadh, and London."
```

## What’s in the code (short version)

- **Part 1:** Fetches current weather and forecasts from WeatherAPI, wires them up as tools, and runs a normal chat loop until the model is done calling tools.
- **Part 2:** Adds a calculator tool and a system prompt that nudges the model to reason in steps before answering.
- **Part 3:** Safer tool execution, sequential vs parallel timing helpers, a loop that can do several tool rounds per question, and helpers to validate a final JSON blob when you want structured answers.

The advanced agent doesn’t force the JSON helper on every reply by default — simple questions don’t always fit that schema. If you need to show the structured output for the report, turn it on in code (`emit_structured_output=True` on `run_conversation_advanced`) or call `get_structured_final_response` yourself after a longer exchange.

## Ideas for prompts

Try a simple one-liner on mode 1, then something that needs math on mode 2, then something that needs several cities or steps on mode 3. Examples:

- “What’s the weather in Tokyo right now?”
- “Which is warmer in °C: 20°C in Paris or 68°F in New York?”
- “What’s the temp difference between Cairo and London right now?”
- “Average max temp in Cairo over the next 3 days?”
- “Compare weather in Cairo, Riyadh, and London.” (good for seeing parallel vs sequential timing when the model fires multiple tools at once.)

## Notes for the write-up

Basic mode is the lightest: weather tools only. Mode 2 helps when you need numbers after fetching weather. Mode 3 adds error handling around tools, parallel execution for independent calls (mostly saves time when each call waits on the network), and room for more than one back-and-forth with tools before the final answer. Parallelism won’t fix everything — if step B needs the result of step A, you still need multiple rounds.

If something breaks, it’s usually a wrong key, wrong base URL, or a location string the weather API doesn’t understand. For the JSON validation part, use a comparison or calculation-style question so the model has enough context to fill every field.

## Links that helped

- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [JSON / structured outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [WeatherAPI docs](https://www.weatherapi.com/docs/)
