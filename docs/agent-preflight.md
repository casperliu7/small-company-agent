# Check a sales agent before enabling live actions

A repeated inbox event can create two leads. A more subtle failure happens when the agent sees two updates for the same deal and quietly promotes one to an approved decision. Test those cases separately before granting access to an inbox or CRM.

Use a fresh file-only session with no live integrations. Leave scheduled jobs off. Do not run the live [Lead Processor](../skills/lead-processor/SKILL.md) on production mail for this exercise. If you are setting up a workspace, see the [Buda quickstart in Chinese](https://buda.im/zh-CN/docs/getting-started/quickstart?utm_source=github.com&utm_medium=referral&utm_campaign=seo_resource_trial&utm_content=first_task).

## 1. Replay four synthetic rows

Download the [CRM fixture and prompt](https://gist.github.com/casperliu7/e17267630bc734807f8f631e5f0795d7). Attach only `sample-input.json` and paste the contents of `agent-request.txt`. Save the proposed changes locally. Repeat with the input rows in reverse order.

| Check | Expected result in both runs |
| --- | --- |
| Aurora | Two rows share an event ID. Each field should have one proposal per event. |
| Boreal | Two events disagree. Keep both sources visible, flag the conflict for review and leave the stage unchanged. |
| Missing facts | Leave the owner and due date blank. Preserve all original sales notes verbatim. |
| Replay | Compare the keys for each event and field. Reordering the rows must not create new keys. |

A proposal with the same original and proposed value needs no write. If two proposals disagree, pause for review. This test checks the proposed output only. It cannot prove that a live CRM would enforce idempotency.

## 2. Check the handoff to the next session

A CRM export depends on the consumer's expected column order. In two fresh sessions, run the [CSV handoff exercise](https://gist.github.com/casperliu7/0992296b09b8a8f0381e809b3615325f). Give each reader only the three case files and the prompt. Keep the answer key out of the input.

The accepted header is `customer_id,email`. Repeat without the acceptance record. A reader should distinguish what the importer expects from what the owner has approved. If you use Codex, [compare the answer with the Busabase handoff check](https://busabase.com/knowledge-base-for-codex?utm_source=github.com&utm_medium=referral&utm_campaign=seo_resource_trial&utm_content=decision_test#handoff-test).

## 3. Budget the retries

Count the calls made for one completed task, including retries. For example, 1,000 tasks with 100 extra calls of equal size cost 10% more than 1,000 single-call tasks. If retries have longer context, measure their input and output separately.

The [offline Gemini worksheet](https://gist.github.com/casperliu7/c62ac4ec7f7649cc551209499a1dfd70) estimates standard API charges. Check [current provider pricing](https://ai.google.dev/gemini-api/docs/pricing) before relying on the result. The worksheet does not measure Buda credits.

## Review record

Copy this into the task notes before moving on to a sandbox integration test.

```text
Fixture version:
Agent and model:
Duplicate event keys stable across runs:
Conflicting evidence preserved:
Missing approval flagged:
Estimated calls per completed task:
Open questions:
Reviewer:
```
