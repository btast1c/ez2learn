# Tool-using AI agents

An agent combines a model with a bounded set of tools, state and decision logic to work toward a goal. A chatbot that can only generate text cannot independently modify your task list.

For a task assistant, define a search tool and a separate update tool. Search for the existing list, resolve ambiguity, validate the intended change, then write exactly once to the chosen record. Read it back to verify success.

A tool should enforce permissions and validate arguments independently of the model. Limit the number of steps and handle errors explicitly. Require human approval where the potential impact warrants it.

Try the [task-agent exercise](../../exercises/task-agent.md). For a real example of managing coding agents, explore [JADA](../../projects/jada.md).
