# Name That LLM

Codex checked the official pages and the existing account's read-only Kaggle listing on 3 December 2026. The account had not entered. [Tracking issue #254](https://github.com/amyteq/tt_pangu/issues/254)

| Item | Verified detail |
|---|---|
| Task and metric | Identify the authoring model for each text passage. Kaggle scores mean recall across the 18 classes. [Evaluation](https://www.kaggle.com/competitions/name-that-llm/overview/abstract) |
| Official data | The organizer lists 2,699 training passages and 150 prompts. Hidden test prompts differ from training prompts. Group validation by `prompt_id`. [Data](https://www.kaggle.com/competitions/name-that-llm/data) |
| Submission | An offline Kaggle notebook produces `submission.parquet` with one unique `id` and valid `model` per test example. The time limit is nine hours for CPU or GPU. [Code requirements](https://www.kaggle.com/competitions/name-that-llm/overview/abstract) |
| Prize and entry | Ten places receive US$5,000 each. The competition began on 14 October 2026. Entry and team merger close on 6 January 2027 at 23:59 UTC. [Timeline and prizes](https://www.kaggle.com/competitions/name-that-llm/overview/abstract) |
| Final deadline | The public timeline lists 13 January 2027 at 23:59 UTC. The read-only CLI listing returned 14 January at 23:59. Use the earlier date for planning and keep the machine deadline unset pending reconciliation. [Timeline](https://www.kaggle.com/competitions/name-that-llm/overview/abstract) |
| Data use and quota | The overview permits freely available public data and pretrained models. The scoped M0 baseline uses official data. Team-specific daily submissions and the reset boundary remain unverified. [Code requirements](https://www.kaggle.com/competitions/name-that-llm/overview/abstract) · [Rules](https://www.kaggle.com/competitions/name-that-llm/rules) |
