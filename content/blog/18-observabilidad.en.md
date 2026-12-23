---
title: "Observability: what happens to your assistant with real customers"
date: 2026-12-22
order: 18
draft: false
description: "What to record from each message, what a trace is, why time is measured with percentiles and cost per order instead of per call, the errors nobody sees, and how Claude, GPT and Gemini handle it with OpenTelemetry."
---

La Esquina's assistant passed its evals and is now serving customers. One Friday night, the owner hears two customers say the same thing: "the bot is slow". The owner opens what they have, and there is nothing to look at. They don't know which messages were slow, by how much, or why. It could be the model, the stock system or the pizzeria's internet connection.

Evals test the assistant with saved cases, before you change something. What happens with real customers, every day, is another matter, and that is what observability is for.

## What observability is

**Observability** is being able to answer, without guessing, what happened to a message: what came in, what the model answered, which tools it used and what they returned, how long each step took, how much it cost and whether there was an error.

For that you need a **log**: what gets written down about each message while the assistant is working. For La Esquina, one line per customer message with the chat it belongs to, the time, each call to the model (how it ended and how many tokens it used), the tools it asked for, the error if there was one, and how many seconds the customer waited.

The important word is "message". When a customer writes "Any Neapolitan? Send me two", the assistant doesn't make a single call to the model. As seen with agents, it makes one to ask for the tool, your code checks the stock, and it makes another one to answer. If you only log each call, how long the customer waits and what it costs to serve them don't show up anywhere.

## The trace: one message, several steps

The full record of a message, with all its steps, is called a **trace**. Each step inside the trace, whether it is a call to the model or a tool, is a **span**. Anthropic defines it like this in [its documentation](https://platform.claude.com/docs/en/manage-claude/opentelemetry): "A trace is the full record of one request through your system. A span is one step in a trace, such as a model request or a tool use."

This is the trace of the message that was slow:

<figure>
<p class="fig-title">A trace: where the 9 seconds went</p>
<svg viewBox="0 0 400 330" width="100%" role="img" aria-labelledby="g18t" style="max-width:480px;display:block;margin:12px auto 0;font-family:inherit">
<title id="g18t">Diagram of a trace: the customer's message 'Any Neapolitan? Send me two' took 9 seconds in total. The first call to the model lasted 2.3 seconds and asked to check the stock; the query to the stock system took 5.1 seconds; the second call to the model lasted 1.6 seconds and answered. Most of the time went to the tool, not to the model.</title>
<defs></defs>
<text x="104" y="30" font-size="14" fill="var(--color-ink)" text-anchor="start">Any Neapolitan? Send me two</text>
<path d="M112 44V292" fill="none" stroke="var(--color-ink)" stroke-opacity=".3" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="112" y="312" font-size="13" fill="var(--color-muted)" text-anchor="middle">0 s</text>
<path d="M202 44V292" fill="none" stroke="var(--color-ink)" stroke-opacity=".3" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="202" y="312" font-size="13" fill="var(--color-muted)" text-anchor="middle">3 s</text>
<path d="M292 44V292" fill="none" stroke="var(--color-ink)" stroke-opacity=".3" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="292" y="312" font-size="13" fill="var(--color-muted)" text-anchor="middle">6 s</text>
<path d="M382 44V292" fill="none" stroke="var(--color-ink)" stroke-opacity=".3" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="382" y="312" font-size="13" fill="var(--color-muted)" text-anchor="middle">9 s</text>
<text x="104" y="77" font-size="14" fill="var(--color-ink)" text-anchor="end">Message</text>
<rect x="112" y="52" width="270.0" height="40" rx="6" fill="oklch(88% 0.07 230)" stroke="var(--color-ink)" stroke-opacity=".25"/>
<text x="247.0" y="76.2" font-size="14" fill="var(--color-ink)" text-anchor="middle">9.0 s in total</text>
<text x="104" y="137" font-size="14" fill="var(--color-ink)" text-anchor="end">Model</text>
<rect x="112" y="112" width="69.0" height="40" rx="6" fill="oklch(88% 0.08 150)" stroke="var(--color-ink)" stroke-opacity=".25"/>
<text x="146.5" y="136.2" font-size="14" fill="var(--color-ink)" text-anchor="middle">2.3 s</text>
<text x="104" y="197" font-size="14" fill="var(--color-ink)" text-anchor="end">Stock</text>
<rect x="181.0" y="172" width="153.00000000000003" height="40" rx="6" fill="oklch(89% 0.09 75)" stroke="var(--color-ink)" stroke-opacity=".25"/>
<text x="257.5" y="196.2" font-size="14" fill="var(--color-ink)" text-anchor="middle">5.1 s</text>
<text x="104" y="257" font-size="14" fill="var(--color-ink)" text-anchor="end">Model</text>
<rect x="334.0" y="232" width="47.999999999999986" height="40" rx="6" fill="oklch(88% 0.08 150)" stroke="var(--color-ink)" stroke-opacity=".25"/>
<text x="358.0" y="256.2" font-size="14" fill="var(--color-ink)" text-anchor="middle">1.6 s</text>
</svg>
<figcaption><ul><li>Light blue: the customer's message, from when it arrives until it is answered: what they wait.</li><li>Green: each call to the model. The first asks for the tool; the second answers.</li><li>Orange: the tool your code runs. The stock system took 5.1 of the 9 seconds.</li><li>Without the trace, the log would only say 9 seconds, and the model would get the blame.</li></ul></figcaption>
</figure>

The customer waited 9 seconds, and the model used less than 4. The rest was the stock system. Without the trace, the log would say "9 seconds" and the model would get the blame. With the trace, you can see that what needs fixing is the stock query.

Google explains it well in [the documentation of its kit for building agents](https://adk.dev/observability/traces/): metrics tell you how long something took, logs tell you what happened, and traces "connect these events, showing you exactly where the time was spent".

## How long it takes: the average misleads

The time the assistant takes to answer is called **latency**. The first temptation is to look at the average. With these 20 example messages, in seconds:

```text
2.1  2.3  2.4  2.5  2.6  2.6  2.7  2.8  2.9  3.0
3.0  3.1  3.2  3.3  3.5  3.6  3.8  9.0  9.4  41.0
```

The average is 5.4 seconds. But 17 of the 20 customers waited less than 4, and one waited 41. That single message raises the average from 3.6 to 5.4. The average describes nobody: not the 17 who waited a little, nor the one who waited 41.

That is why **percentiles** are used: the value that leaves a certain percentage of the messages below it.

- **The median, or p50:** half of the messages take less than that. Here, 3 seconds. The 41-second message doesn't move it.
- **The p95:** 95% of the messages take less than that. Here, 9.4 seconds. The slowest 5% take that long or longer.
- **The p99, or the maximum:** to see the 41-second customer. With 20 messages the p99 is the maximum; with thousands, they are different things.

It isn't a new idea. Google covers it in its book on how it runs its services (the SRE book, for site reliability engineering), in [the chapter on monitoring](https://sre.google/sre-book/monitoring-distributed-systems/): "If you run a web service with an average latency of 100 ms at 1,000 requests per second, 1% of requests might easily take 5 seconds."

### In an agent, the rare becomes common

The same chapter has another line that fits agents perfectly: when a page depends on several services, "the 99th percentile of one backend can easily become the median response of your frontend", which is what the user waits for. At La Esquina it means this: if each call to the model has a 5% chance of being slow, a message that makes several calls is more likely to have at least one slow one.

| Calls in the message | At least one in the slowest 5% | At least one in the slowest 1% |
|---|---|---|
| 1 | 5.0% | 1.0% |
| 2 | 9.8% | 2.0% |
| 3 | 14.3% | 3.0% |
| 6 | 26.5% | 5.9% |

The math assumes that each call is slow or not independently of the others. In this post's example, a full order at La Esquina is three customer messages and six calls: with that, one in four orders has at least one call in the slowest 5%. That is why time is measured per customer message, not per call.

One more thing, if the assistant answers piece by piece as the model writes (streaming): there, the **time to the first word** also matters, which is how long the customer waits before seeing anything. [OpenAI explains why](https://developers.openai.com/api/docs/guides/production-best-practices): the tokens the model reads add little latency, and generating the answer takes much longer, "as tokens are generated one at a time". What the model reads weighs little; what it writes, a lot.

## What it costs: per order, not per call

Cost works the same way as time: it depends on what you count. An example day at La Esquina, with the numbers used when talking about caching: 300 messages and 8,000 fixed tokens, now spread over 100 chats. To keep it simple, the fixed part is always read from the cache. The model is Claude Opus 5.6 (USD 4 per million input tokens, USD 0.20 per million read from the cache and USD 20 per million output tokens). Of the 100 chats, 60 end in an order. A full order is six calls, because the history grows on each round; a chat that doesn't buy, three.

| What is measured | Cost |
|---|---|
| Each call to the model | USD 0.0063 |
| Each customer message | USD 0.0100 |
| Each chat | USD 0.0301 |
| Each order placed | USD 0.0502 |

The day costs USD 3.01, about USD 90 a month. The same bill gives 0.006 or 0.05 dollars depending on what you divide it by. The owner cares about the last one: how much each order costs, also counting the chats that don't buy. It is eight times more than a call.

OpenAI says it in [its agents guide](https://developers.openai.com/api/docs/guides/agents-api/observability): "Compare the cost of completing the same task at the quality and latency your application needs." A cache that hits often doesn't tell you how much it costs to finish the task. How to bring that number down is another topic, later in the series.

## The errors nobody sees

Anthropic's library for Python (the SDK) retries on its own when the API fails because of something temporary. Anthropic explains it in [its documentation](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python): by default, the SDK retries a failed call up to twice (three attempts in total) when the error is about the connection, a timeout, a rate limit or the server, and it waits a little longer between one attempt and the next.

It helps, but it has a downside. In a test without connecting to the API, with simulated responses, the API first returned a 529 error (overloaded) and then a good response. The SDK retried on its own and your code received the good response, as if nothing had happened. The only sign was left in the trace: a field that says the call was sent twice. Without traces, the retry doesn't exist: the log shows a slower message and nothing else.

That is why it helps to log two more things:

- **The ID of each call.** The API gives one to each response, in [the `request-id` header](https://platform.claude.com/docs/en/api/errors) ("Every API response includes a unique `request-id` header"), and the SDK exposes it as `_request_id`. If something fails, it is what you give the provider's support team. When there is an error, it also comes in the error.
- **How long errors take, separately.** A message that fails fast and one that fails after 30 seconds are not the same. The SRE book sums it up like this: "a slow error is even worse than a fast error!" If you mix them with the ones that go well, fast errors make the assistant look faster than it is.

## What it looks like in code

With the Claude API, in Python, the agent loop already seen in the series, with one log line for each customer message:

```python
import json, time
import anthropic

client = anthropic.Anthropic()

def serve(chat, messages, run_tools, **params):
    """Runs the agent loop for one customer message and leaves one line in the log."""
    row = {"chat": chat, "time": time.strftime("%H:%M:%S"),
           "calls": [], "tools": [], "error": None}
    start = time.monotonic()
    try:
        for round_ in range(10):  # the round limit
            r = client.messages.create(messages=messages, **params)
            u = r.usage
            row["calls"].append({"request_id": r._request_id, "end": r.stop_reason,
                                 "uncached": u.input_tokens, "cached": u.cache_read_input_tokens or 0,
                                 "written": u.cache_creation_input_tokens or 0, "output": u.output_tokens})
            messages.append({"role": "assistant", "content": r.content})
            if r.stop_reason != "tool_use":
                return r
            row["tools"] += [b.name for b in r.content if b.type == "tool_use"]
            messages.append({"role": "user", "content": run_tools(r.content)})
        row["error"] = "round_limit"
    except anthropic.APIError as e:
        row["error"] = type(e).__name__
        row["error_request_id"] = getattr(e, "request_id", None)  # to raise it with the provider
        raise
    finally:
        row["seconds"] = round(time.monotonic() - start, 2)
        with open("log.jsonl", "a", encoding="utf-8") as f:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")
```

One line of the log, from a test with simulated responses:

```text
{"chat": "c001", "time": "12:27:01", "calls": [{"request_id": "req_1", "end": "tool_use", "uncached": 450, "cached": 8000, "written": 0, "output": 90}, {"request_id": "req_2", "end": "end_turn", "uncached": 450, "cached": 8000, "written": 0, "output": 90}], "tools": ["check_stock"], "error": null, "seconds": 0.01}
```

Four things to look at:

- The `finally` writes the line no matter what: with an answer, with an error or on hitting the round limit.
- `seconds` measures the whole message, tools included: it is what the customer waits.
- `end` says how each call ended. If `max_tokens` shows up, the answer was cut off; if `refusal` shows up, the model refused.
- It stores tokens, not text: the log doesn't have what the customer wrote. It is a decision, covered below.

`run_tools` is the function that runs the tools, the same one seen with agents. And `chat` is the chat's own ID, not the customer's phone number.

With that log, getting the day's numbers takes another 25 lines:

```python
import json, math, statistics

rows = [json.loads(line) for line in open("log.jsonl", encoding="utf-8")]

def percentile(values, p):  # the value that leaves p% of the cases below it
    ordered = sorted(values)
    return ordered[max(1, math.ceil(p / 100 * len(ordered))) - 1]

def usd(c):  # Claude Opus 5.6 prices per million tokens
    return (c["uncached"] * 4 + c["cached"] * 0.20 + c["written"] * 5 + c["output"] * 20) / 1e6

sec = [r["seconds"] for r in rows]
print(f"{len(rows)} messages | average {statistics.mean(sec):.1f} s | p50 {percentile(sec, 50):.1f} s "
      f"| p95 {percentile(sec, 95):.1f} s | p99 {percentile(sec, 99):.1f} s")

total = sum(usd(c) for r in rows for c in r["calls"])
calls = sum(len(r["calls"]) for r in rows)
chats = len({r["chat"] for r in rows})
orders = sum("place_order" in r["tools"] for r in rows)
print(f"USD {total:.2f} | per call {total / calls:.4f} | per chat {total / chats:.4f}")
if orders:
    print(f"per order placed: USD {total / orders:.4f} ({orders} orders)")

errors = [r for r in rows if r["error"]]
print(f"errors: {len(errors)} of {len(rows)} messages")
```

On an example log of 300 messages, put together for the test (it didn't come from a model):

```text
300 messages | average 4.5 s | p50 4.4 s | p95 7.4 s | p99 18.2 s
USD 2.97 | per call 0.0063 | per chat 0.0297
per order placed: USD 0.0496 (60 orders)
errors: 3 of 300 messages
```

### The same, with the standard

Building your own log helps you understand what gets stored. In practice, the SDK can do it for you with **OpenTelemetry**: an open standard for recording traces, accepted by almost every monitoring platform. With Anthropic's SDK, setting it up at startup is enough:

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, SimpleSpanProcessor

provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))  # later, your platform's
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("la-esquina")

with tracer.start_as_current_span("customer_message"):
    ...  # the same loop as always: each call to the model ends up inside as a span
```

Each call to the model shows up as a span inside the message's trace, with its request ID, how it ended, the tokens and how long it took, without touching the calls. The tools your code runs have to be opened as spans of their own, with another `start_as_current_span`. It works with every Claude model.

One confusing detail: in the trace, the input tokens include the ones from the cache, and in the API response they don't. In one call from the test, the response said 400 input tokens (what comes after the cache marker, as seen when talking about caching) and the trace said 8,400. Anthropic makes it clear in [the list of fields of its traces](https://platform.claude.com/docs/en/api/opentelemetry/spans): `gen_ai.usage.input_tokens` is "The input tokens, cache reads and writes included." If you add the cache tokens to it, you count them twice.

## What to look at every day

With the log in place, the list for La Esquina is short:

- **How long it takes:** the median and the p95 per message, with errors separately.
- **What it costs:** per chat and per order.
- **Errors and retries:** how many, and of what kind.
- **How each call ended:** answers cut off by `max_tokens` and chats that hit the round limit.
- **Tools:** how often each one fails and how long it takes. In the example, the culprit was a tool.
- **Checks that go off:** every time a guardrail stops something, and every chat handed to a person.
- **The cache hit rate**, as seen when talking about caching.

What is missing is quality: whether the assistant answers well. That doesn't come out of the numbers. You take a sample of the day's chats and grade it with the judge from the previous post. With the example numbers (1,500 input tokens and 200 output tokens per answer), grading the day's 300 answers with Claude Sonnet 5.6 (USD 2 per million input tokens and USD 10 per million output tokens), a different model from the one serving customers, as recommended for the judge, costs USD 1.50: half of what it costs to serve the customers. With Claude Haiku 5.5, Anthropic's smallest, it costs less than 8 cents, but a new judge has to be compared with a person again. The reasonable thing is a sample with a model like Sonnet 5.6, or everything with a small one that is already calibrated. And on top of that, read a few chats every week: no metric replaces that.

## What gets stored

La Esquina's log has customer data: phone numbers, addresses, sometimes a child's allergy. What gets stored is a decision, and each provider does something different by default:

- **Anthropic**, in its traces, stores only data about each step (times, tokens, status), without the text of the chat, unless you ask for the full content.
- **OpenAI**, in its kit for building agents (the Agents SDK), traces by default and stores what goes in and out of each call: [its documentation](https://openai.github.io/openai-agents-python/tracing/) says that, by default, `trace_include_sensitive_data` is `True`.
- **Google**, in Gemini's web console (AI Studio), [stores API calls by default](https://ai.google.dev/gemini-api/docs/logs-datasets) in new projects since October 26, 2026, only on the paid plan. It deletes them after 55 days, unless they are saved as a dataset.

A simple rule: don't use the customer's phone number as the chat ID, because that ID travels to every trace. How to mask personal data before storing it comes later in the series.

### Alerts with little traffic

An **alert** is an automatic warning when a number goes past a limit. With little traffic, percentages mislead. As seen with caching, at 4 pm La Esquina gets one message every 36 minutes. If two messages arrive in that hour and one fails, the dashboard says "50% errors", and nothing serious is going on. With few messages, it is better to alert on the number of errors, or to look at longer time windows.

## Tools and the standard

You don't need to build the dashboard from scratch. There are platforms that receive the traces and display them, with charts and alerts:

- **Langfuse:** an observability platform for applications with models, which you can install on your own server. Since January 2026 it belongs to ClickHouse, a database company.
- **LangSmith:** the commercial service from LangChain, seen when talking about orchestration, with a free plan. It shows step by step what an agent did.
- **Arize Phoenix:** a tool from Arize, a monitoring company for artificial intelligence, to view traces and grade answers. It is free and you can install it on your server.
- **Braintrust:** an observability and evals platform for agents.

Almost all of them accept OpenTelemetry. [Anthropic lists 19 partner platforms](https://platform.claude.com/docs/en/manage-claude/opentelemetry) that receive its traces, these four among them, and notes that you can send them to "any platform that accepts the OpenTelemetry Protocol (OTLP)", the standard's way of sending the data. That matters, because in 2026 several of these companies changed owners. Helicone, another observability platform, was bought in March by Mintlify, a documentation company, and went into maintenance mode: [Mintlify said](https://www.mintlify.com/blog/mintlify-acquires-helicone) it will work with every customer "to support a smooth migration to another platform". If your log uses the standard, switching tools means changing where the traces are sent, not redoing the log.

One caveat: the standard isn't stable yet. [OpenTelemetry's conventions for language models](https://github.com/open-telemetry/semantic-conventions-genai) are still marked as "Development" in December 2026: the names of some fields can still change.

## The same in Claude, GPT and Gemini

This is how it looks in Claude (from Anthropic), GPT (the OpenAI models that ChatGPT uses) and Gemini (from Google):

| | Claude | GPT | Gemini |
|---|---|---|---|
| Provider's dashboard | Console: usage and cost, with charts for limits and the cache hit rate | Logs in the OpenAI dashboard; agent traces, in their own section | Logs in AI Studio, only on the paid plan; deleted after 55 days by default |
| Traces with OpenTelemetry | The SDK and the API send them to your platform | The Agents SDK traces by default to the OpenAI dashboard, and they can be sent to others | Google's agent kit follows the standard; on Google Cloud it is turned on with a variable when deploying |
| What it stores by default | Only data about each step, without the text | The Agents SDK stores what goes in and out | New projects store calls since October 26, 2026; on Google Cloud, without the text unless you ask for it |

Anthropic, OpenAI and Google speak OpenTelemetry: what you record with the standard can be viewed on any platform.

## From the log to the golden set

Observability doesn't replace evals: it completes them. Anthropic, in [its evals guide](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), lists the downsides of monitoring real customers: it is "Reactive; problems reach users before you know about them", and it "Lacks ground truth for grading", that is, there is no correct answer to compare against.

Evals stop the known errors before they go out. Monitoring finds the ones nobody imagined. And they meet at one point: every failure that shows up with a real customer becomes a case in the golden set. If on Friday the stock query took 5 seconds and the assistant told the customer there was no Neapolitan, that message goes into the golden set, and the next change is tested against it too.

## In short

- Observability is being able to answer what happened to a message without guessing.
- The unit is the customer's message, not the call to the model. Each message is a trace, with a span for each call and each tool.
- Time is measured with percentiles: the average hides the customer who waited 41 seconds. In an agent, the slow call becomes common.
- The cost that matters is per order, not per call: in the example, eight times more.
- The SDK retries on its own. Without traces, retries don't exist; with the ID of each call, you can raise it with the provider.
- It pays to record with OpenTelemetry, which Claude, GPT and Gemini speak, so you can switch tools.
- Every failure that shows up with real customers is added to the golden set.

Now you know how much each order costs. How to make it cost less, in the next post.
