# Agent registry: [company or domain]

An agent that is not listed here may not operate.

| ID | Name | Owner | Domain | Status (testing, active, suspended, retired) | Next review |
| --- | --- | --- | --- | --- | --- |
| AG1 | | | | | |

Copy the record below for each agent.

## AG1: [agent name]

| Field | Content |
| --- | --- |
| Human owner | Name of a person |
| Intents served | |
| Declared capabilities | What it can do |
| Read permissions | |
| Write permissions | |
| Explicitly denied | |
| Reads untrusted content? | Yes or no. For example, incoming email or web pages |
| Reads confidential data? | Yes or no |
| Can communicate externally? | Yes or no |
| Cost limit | |
| AI model, provider and version | |
| Agent version | |
| Evaluation | Test sample, date and result |
| How to revoke access | Who does it, and how fast |
| Next review date | |

## Check before use

- [ ] If the agent reads untrusted content, it neither reads confidential data nor communicates externally.
- [ ] Every permission is needed for the intents served.
- [ ] Permissions do not exceed the levels in the [autonomy matrix](autonomy-matrix.md).
- [ ] The agent was tested on cases whose correct result is known.
- [ ] Access can be revoked immediately.
