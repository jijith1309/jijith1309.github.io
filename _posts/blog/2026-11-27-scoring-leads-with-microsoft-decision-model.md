---
title: "Scoring Leads with the Microsoft Decision Model in .NET"
image: /assets/img/og/scoring-leads-with-microsoft-decision-model.png
date: 2026-11-27
layout: post
categories: [blog]
tags: [dotnet, ai, azure, foundry, decision-model, classification]
description: "Using Microsoft Foundry's decision-1.1 model from a .NET 10 console app to classify how well a contact fits your buyer personas, with probabilities instead of free text"
---

"Is this person worth reaching out to?"

In a CRM, that question comes up for every new contact. You have a job title, maybe a line of notes, and a rough idea of who your buyers are. A chat model can answer it, but you get back a paragraph that you then have to parse, and it is hard to tell how sure the model is.

The Microsoft **Decision model** (`decision-1.1` on Microsoft Foundry) works differently. You give it some state, ask a question, list the allowed answers with criteria, and it returns **one choice plus a probability for every option**. No prompt engineering to force JSON, no parsing free text.

This post walks through a small .NET 10 console app I built to try it: the `10-Microsft-Decision-Model` project in my [AI Apps Collection](https://github.com/jijith1309/ai-apps-collection/tree/master/10-Microsft-Decision-Model).

## What it looks like

You type a job title and a short description. The app asks the model how well the contact fits two buyer personas (a CIO, or an IT/Admin manager with decision-making power) and prints the result.

A CIO driving digital transformation is a clear match:

![Console run: Chief Information Officer classified as strong fit with 99.9% probability](/assets/img/blog/microsoft-decision-model/run-strong-fit.png)

A recruiter is explicitly listed as out of scope in the criteria, and the model picks that up:

![Console run: Senior Technical Recruiter classified as not_relevant with 99.9% probability](/assets/img/blog/microsoft-decision-model/run-not-relevant.png)

The interesting case is the vague one. "Operations Lead, manages a small team" could be an adjacent persona, or there may just not be enough to go on. The model picks `medium`, but the probabilities show the doubt: 28.6% on `cannot_tell`.

![Console run: Operations Lead classified as medium with 66.4%, cannot_tell at 28.6%](/assets/img/blog/microsoft-decision-model/run-medium-fit.png)

That spread is the main reason to use this model. With a chat completion you would only see "medium". Here you can see that this contact needs more data before anyone acts on it.

## The request shape

The API takes three things:

| Field | What it is |
|---|---|
| `model` | The deployment name, e.g. `decision-1.1` |
| `state` | Any JSON object describing the thing you are deciding about |
| `questions` | One or more named questions, each with `type`, `instructions` and `criteria` |

In C#, I modelled these as records with `JsonPropertyName` attributes so the wire format stays snake_case:

```csharp
public record DecisionRequest(
    [property: JsonPropertyName("model")] string Model,
    [property: JsonPropertyName("state")] ContactState State,
    [property: JsonPropertyName("questions")] Dictionary<string, ChoiceQuestion> Questions
);

public record ContactState(
    [property: JsonPropertyName("job_title")] string JobTitle,
    [property: JsonPropertyName("description")] string Description
);

public record ChoiceQuestion(
    [property: JsonPropertyName("type")] string Type,
    [property: JsonPropertyName("instructions")] string Instructions,
    [property: JsonPropertyName("criteria")] Dictionary<string, string> Criteria
);
```

`state` is free-form. Here it is just `job_title` and `description`, but it could be a whole contact record with company size, industry and recent activity. The instructions refer to these fields by name (`` `job_title` ``), which helps the model know where to look.

## Writing the question

Most of the work is in the criteria. Each key is a possible answer and each value says when to pick it:

```csharp
["person_fit"] = new ChoiceQuestion(
    Type: "choice",
    Instructions: $"How well does this contact match the seller's buyer personas? " +
                  $"Buyer personas: {buyerPersonas} " +
                  "Judge the person's role and seniority from `job_title` and `description`.",
    Criteria: new Dictionary<string, string>
    {
        ["strong"]       = "Role and seniority match one of the seller's buyer personas, and the company plausibly fits the ICP.",
        ["medium"]       = "Partial match: related function or adjacent seniority, or the role matches but company fit is unclear.",
        ["not_relevant"] = "Clearly outside the personas: unrelated function, job seeker, student, recruiter, or a vendor/agency pitching the seller.",
        ["cannot_tell"]  = "Too little information to judge."
    }
)
```

Two things made a difference:

1. **Name the negatives.** Listing "recruiter, job seeker, vendor/agency" under `not_relevant` is what made the recruiter example come back at 99.9%. Without it, a senior title can drift towards `medium`.
2. **Always include an "I don't know" option.** `cannot_tell` gives the model somewhere to put its uncertainty. Without it, thin inputs get forced into a real category and the probabilities look more confident than they should.

## Calling the endpoint

There is no SDK involved, just `HttpClient` with a bearer token. Settings come from .NET User Secrets, so nothing sensitive is in the repo:

```csharp
var config = new ConfigurationBuilder()
    .AddUserSecrets<Program>(optional: true)
    .Build();

var endpoint  = config["AZURE_ENDPOINT"]   ?? throw new InvalidOperationException("AZURE_ENDPOINT user secret is not set.");
var apiKey    = config["AZURE_API_KEY"]    ?? throw new InvalidOperationException("AZURE_API_KEY user secret is not set.");
var modelName = config["AZURE_MODEL_NAME"] ?? "decision-1.1";

using var httpClient = new HttpClient();
httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", apiKey);

// StringContent sends a fixed Content-Length (no chunked encoding), unlike PostAsJsonAsync.
var json = JsonSerializer.Serialize(payload);
using var content = new StringContent(json, Encoding.UTF8, "application/json");
using var response = await httpClient.PostAsync(endpoint, content);
```

One detail: the obvious choice is `PostAsJsonAsync`, but it streams the body with chunked transfer encoding. Serializing to a string first and sending `StringContent` gives a fixed `Content-Length` header instead, which is the safer option for this endpoint.

To run it yourself:

```bash
cd 10-Microsft-Decision-Model/MsDecisionModelDemo
dotnet user-secrets set "AZURE_ENDPOINT" "https://<your-resource>.services.ai.azure.com/providers/microsoft/v1/<your-deployment-path>"
dotnet user-secrets set "AZURE_API_KEY" "<your-key>"
dotnet user-secrets set "AZURE_MODEL_NAME" "decision-1.1"
dotnet run
```

## What comes back

Here is the raw response for the "Operations Lead" example:

![Raw JSON response showing choice, confidence, probabilities and token usage](/assets/img/blog/microsoft-decision-model/raw-response.png)

The app reads `choice` and `probabilities` into two small records and prints them:

```csharp
public record DecisionResponse(
    [property: JsonPropertyName("answers")] Dictionary<string, QuestionAnswer>? Answers
);

public record QuestionAnswer(
    [property: JsonPropertyName("choice")] string? Choice,
    [property: JsonPropertyName("probabilities")] Dictionary<string, double>? Probabilities
);
```

The raw response has two more fields the console app does not use yet:

- **`confidence`** is one score for the whole decision (0.55 here). It is a simple value to set a threshold on, e.g. only auto-tag contacts above 0.8 and send the rest to a human.
- **`usage`** shows **210 input tokens and 1 output token**. The model outputs a single token for the decision, which is why the call took under a second. That makes it cheap enough to run on every contact as it comes in.

## Where this fits

The Decision model is not a chat model, and it does not try to be. It is good for **small, repeated, structured judgements** where you already know the possible answers:

- Lead or contact qualification (this sample)
- Routing support tickets to a queue
- Flagging content for moderation review
- Deciding whether a record needs a human to look at it

Because `questions` is a dictionary, you can ask several things about the same state in one call, e.g. `person_fit`, `seniority` and `buying_intent` together.

The next steps for this sample are to read `confidence` into the response DTO, add more questions to the same request, and connect it to real CRM data instead of console input. The full source is in the [repo](https://github.com/jijith1309/ai-apps-collection/tree/master/10-Microsft-Decision-Model).
