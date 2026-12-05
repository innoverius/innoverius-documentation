# Legal Intelligence

## Objective

Research, review, and draft within a legal case using analyses, roles, instructions, and workflows. Reuse your firm's approach across matters and keep the results available for review on the case.

[Watch the Legal Intelligence playlist](https://www.youtube.com/playlist?list=PLtvryzZanUaTu_M6ZUe_1UdKL8YeethWy).

## Concepts

The app is called **Case Intelligence** in newer versions. Analyses capture individual requests and responses. Roles and instructions let the firm reuse its approach to a task, and workflows put those tasks in order for human review.

### Analyses

An analysis contains a **Message** submitted to the model, its **Response**, and **Notes** for human observations or findings. Configure the **Language Model**, **Role**, and **Instruction** to specify how the analysis should run. You can also include additional **Source Cases**, **Chatter History**, the **Previous Response**, or **Analysis Notes** as context.

Use the chatter to review earlier requests and responses. Earlier versions record a snapshot of the prompt and retrieved context for each submission so you can see which fragments from the client case or source cases were supplied.

### Workflows, instructions, and roles

- A **workflow** is a sequence of analysis steps with human review. A step can use an earlier result as input.
- An **instruction** specifies the task, prerequisite instructions, rules, and expected output. Reuse it across analyses.
- A **role** defines the professional function, reasoning method, and constraints to apply. Pair it with a task-specific instruction so the same role can support different tasks.

## Setup

[Configure analyses and workflows](#configure-analyses-and-workflows) to connect the model provider, make source material available from [Cases](case-management.md#documents), and prepare reusable tasks for your firm.

### Configure analyses and workflows

1. In **Case Intelligence → Configuration → Providers**, set up the provider connection and credentials so Innoverius can send analysis requests to the model. In earlier versions of **Legal Intelligence**, use **Legal Intelligence → Settings → Model Provider** to select OpenAI or Google and enter the API key.
2. In **Cases**, add knowledge-source cases for materials such as legislation, case law, and scholarship. Select the relevant **Source Cases** on the analysis to make their material available as context. In earlier versions of **Legal Intelligence**, first prepare those documents from **Cases** using **Action → Embed Documents**.
3. Review the sample **Roles**, **Instructions**, and **Workflows**. Duplicate the examples you want to use and adapt the copies so the tasks and review stages follow the firm’s practice and drafting procedures.
4. Run a test analysis on a sample case to verify that the workflow produces the expected output. Compare the cited material with the source documents before using the workflow in practice.
