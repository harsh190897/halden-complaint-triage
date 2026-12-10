# Halden Credit: Complaint Desk Triage

## Situation

Halden Credit needs to send customer complaints to the right one of eight desks. When a complaint goes to the wrong desk, the customer waits longer and staff have to reroute it.

## What I built

I trained a TF-IDF and logistic regression model to predict the desk from the complaint text. I also prompted Gemini to return one of the eight desk names. I used the same 40 complaints to compare both routers and saved the run results in MLflow.

## Results

| Router | Accuracy | Macro-F1 | Misroutes per 1,000 |
| --- | ---: | ---: | ---: |
| TF-IDF + logistic regression | 67.50% | 0.592 | 325 |
| Gemini | 92.50% | 0.924 | 75 |

Gemini sent 3 complaints to the wrong desk, compared with 13 for the classical router. That's 10 fewer complaints for staff to reroute on this test. The per-1,000 figures scale up the test rates for comparison; they are not a forecast.

In the main dataset, always guessing Credit reporting would achieve 60.43% accuracy while missing every complaint meant for the other seven desks. That's why I also report macro-F1, which gives each desk equal weight.

## What I would deploy

I'd pilot Gemini with staff reviewing its recommendations before routing complaints. I would reconsider if Gemini no longer had fewer misroutes than the classical router on a larger test that reflects Halden's normal complaint mix.

## Risks

The test was small and included exactly five complaints per desk. The classical router misrouted 13 of them, and Gemini still chose Cards instead of Bank and transfers on one complaint even after I clarified the prompt. Either mistake can delay a customer's response. I did not test guardrails, so I don't know what they would cost or how much they would help.

## What I would monitor

Each week, I'd check how often staff reroute complaints, which desks are most often confused, and how long misrouted complaints wait before reaching the right desk.
