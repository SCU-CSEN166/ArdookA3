# CSEN 166 — Term Team Project for Social Impact (TTP4SI)

**Team:** [A3]  
**Challenge:** [Ardook]  
**Team members:** [Naomi Wiesen, Olivia Desire, David Lopez-Ryan]  
**Repository:** [https://github.com/SCU-CSEN166/ArdookA3]  
**Last updated:** [12/03/26]

> **How to use this README:** Maintain this single file throughout the project. Complete the Week 5 project plan first, then update the appropriate weekly section before each milestone. Be specific and honest: describe what you attempted, what worked, what did not work, and what evidence supports your conclusions. For every week, document each member's actual contribution. If a task was not completed, explain the blocker and next step. Do not include private or sensitive data in this public README.

## Remember - Best Practices

### Data access and privacy
Authorized data is primarily based on the user-configurable Ardook profile description. Currently only publically known information is used in the profile, but hypothetically if one was to expand the system to consider financial requirements, that data could be accessed but would require first being voluntarily disclosed in the code itself. The code currently doesn't track or record personal information as it only extracts from public data that has been manually inputted or synthetically generated (fake information). 

### Known limitations
While testing the models, there were some limitations along the way. With the miniLM model, one limitation was having a universal way to extract the information from grants. While with the SimLM model, some limitations include the extreme reliance on certain aspects of the model specifically key wording in terms of creating the relevance scores and using excel functions to calculate the evaluation metrics. The BGE model was impacted by restrictions elgibility wise because it tended to confuse similarity with eligibility criteria created and struggled with handling synthetic data.

## Week 5 — Scope: Project Plan

**Deliverable during Week 6 Lab:** A project plan (write in this README file) describing your problem formulation, proposed approach, each team member's responsibilities, proposed baseline models with Hugging Face links, proposed evaluation metrics, proposed data with links, and goals for each week.

### 1. Problem formulation and social impact
- **Problem:** Creating an evaluation system to judge the recommendation value of a given grant opportunity. 
- **Intended users:** Ardook will hopefully be able to utilize this process to find useful grants more easily. 
- **Inputs and outputs:** What will the system receive and produce? Give one concrete example. The system will take in grant information files and output a value corresponding to how recommended the grant is.  
- **Success criteria:** What would make the system useful and reliable? Multiple faucets of ranking factors (e.g. splitting up how a grant is judged into multiple qualifiers) and being able to then output a ranked list of recommended grants to apply for. 
- **Constraints and risks:** [e.g., privacy, missing data, hallucinations, language coverage, human verification] : Given data is very small and limited, so its more than likely that synthetic data would need to be created (oversampling) to better train the model in some way. Also, there are certain features that can completely disqualify a grant in terms of eligibility, so there's a risk of the model being able to find a list of great grant opportunities that aren't actually real, or aren't eligible at all. 

### 2. Proposed technical approach (Info Retrieval style :D)
- **Pipeline:**
     - Create a similarly structured user profile for Ardook for comparison/evaluation stuff
     - One model that would filter through the data (spreadsheet) and gather relevant information
         - Train + test validation --> 80% train, 20% (10% validation and 10% test)
     - E.g. data extraction-y models to be used to format additional (and/or current) grant opportunities into a spreadsheet that can be treated as a corpus, possibly using SQL(?) or some other basic dictionary format for organizing the grant information
     - Second model takes in the data spreadsheet to develop a score + compare to the Ardook mission statement to see if the grants align with their values
     - Rank the score based on evaluation metrics:
            1) Eligibility (yes/no) , can be used to filter out invalid grants
                 -> Eligibility will be first checked based on the following:
                      a) Valid Location (e.g. Europe, US, country) 
                      b) Business type (start up vs established group)
                      c) Primary Audience (preferred recipient, e.g. women leaders, or topic-specific preferences) 
            2) Relevance, which for the baseline will likely be regarding the grant's purpose compared with Ardook's profile(?)
                      or:
                           - Based on thematic relevance, e.g. some form of relevance score based on the primary audience qualifier (separately calculated)
       
- **Baseline(s):** Manually extract key information from a small set of grants into a CSV or JSON file, including funding priorities, supported activities, eligible locations, applicant types, and deadlines. Use simple rules to exclude grants that Ardook is not eligible for and flag missing eligibility information for review. Use the pretrained all-MiniLM-L6-v2 model to compare each eligible grant's priorities and activities with Ardook's verified mission and funding needs, then rank grants by cosine similarity. No model training or synthetic data is needed for this baseline. Team members will review the grants and measure how many of the top five recommendations are relevant. This baseline will provide a comparison for the later extraction and fit-assessment models.
- **Proposed models/tools:** [Name, purpose, and link to each Hugging Face model or other resource.]
  - [Model name](https://huggingface.co/models) — [What it will do; why selected]
  - [All-mini LM] https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2 - Sentence Similarity/transformer, 22.7M size
  - [Qwen3 VL-Embedding-8B] https://huggingface.co/Qwen/Qwen3-VL-Embedding-8B - Sentence similarity
  - [BAAI] https://huggingface.co/Qwen/Qwen3-VL-Embedding-8B
  - [Sim LM] https://huggingface.co/intfloat/simlm-msmarco-reranker - Text Ranking 
- **Alternative approach:** [What will you try if the baseline underperforms?] If the baseline underperforms, we would change the evaluation criteria to see if that helps with performance. In addition to that, we can also look at more synthetic data to see if that is effective too.

### 3. Proposed data
| Dataset/source | Link or access instructions | Purpose | Size / languages | Privacy or usage considerations |
|---|---|---|---|---|
| Ardook_Data_All_Grant_Recommendations_UPDATED_v_3.xlsx | [URL](https://drive.google.com/file/d/10EcaXrXUItPKAJwdqx6BTepwhGWMQIUn/view?usp=sharing) | Developing the baseline and evaluate recommendations using existing fit ranges | 37 opportunities, 13 columns, English | Provided from instructor.  |

- **Data preparation:** Convert to CSV, standardize fit labels, check missing values and duplicates, seperate development and evaluation examples.
- **Data limitations:** Small dataset, conditional fit labels, and potentially outdated deadlines/status. Need human verification. 

### 4. Proposed evaluation
| Metric / test | What it measures | How it will be calculated | Target / success criterion |
|---|---|---|---|
| [Metric - e.g Accuracy, F1, AoC] | [Quality dimension] | [Method/ Formula] | [Target] |
| Accuracy | This metric will measure how close the data input is to the expected score | (TP + TN)/(TP + TN + FP + FN)| Above 60% accuracy to start, and will increase with future implementations|
| Precision | This metric will be the ability to filter to find the good grants |TP/(TP + FP)| Above 60% correct filter identification of grants for baseline success |
| Recall | This metric will look at how many of these good grants are actually viable | TP/(TP + FN)| Above 60% success when identifying viable grants for the baseline |


- **Evaluation examples:** [How will you build or select a development set?]
    - Compare the data to the expected score to see if it was accurate. For example, when it comes to determining the validity of grants. We can use binary classification to determine if they are valid or not. If they are valid, the grant will be added to the filtered list to check the relevance to Ardook
- **Human verification:** [If relevant, who will check outputs and how?]
    - One or two teammates can ckeck if the outputs are relevant based on the keywords written in the Ardook mission statement. Based on the similarity between the grant and the mission statement, we can have a treshold to determine how well they match to each other.
- **Failure cases to watch:** [At least two anticipated risks]
    - An anticipated risk to look out for is having an uneven balance in terms of which grants are valid and which ones are not. This could lead to overfitting if the amount of valid grants are small.
    - Another risk to watch out for is with the relevance check in terms of matching word by word to the Ardook profile instead of the grant's overall relevance.

### 5. Team responsibilities
| Member | Primary responsibility | Specific Weekly contribution | Planned next task |
|---|---|---|---|
| [Name] | [Data / models / evaluation / integration / etc.] | [Actual work completed] | [Next action] |
| Naomi |Explore models that relate to sentence similarity|Developed the problem formulation in the README|Transform the data into a value to help with ranking|
| Olivia |Analyzing ways to extract data so that it's more readable + searching for text classification models|Worked on the pipeline and alternative approach in the README |Looking for existing models that transform data in a dictionary-like structure|
| David |Developing Synthetic Data to add to the spreadsheet |Contributed to the Baseline and Proposed Data in the README|Normalizing the data|
---

## Week 6 — Build: Working Baseline

**Deliverable during Week 7 Lab:** A runnable baseline, setup/run instructions, and 1–2 example inputs and outputs. Update this section with what worked, what failed, and individual contributions.

### Implementation status
- **What runs end-to-end now?** [Describe exactly.]
       - We currently have the inputs from the Ardook spreadsheet and were able to use fit and the text prompt to decipher the relevance score values.
- **How to run it:** [Commands, dependencies, configuration; refer to Setup below.]
      -  Download the files from github
     - When it comes to TTP4SI_SimLM_model, use Google Colab to run with CPU computing resources. Also make sure to change the file path, before running the code (this applies to the model, baseline, and baseline-revised versions).
     - <img width="845" height="83" alt="Screenshot 2026-11-12 at 1 57 00 PM" src="https://github.com/user-attachments/assets/938e43bc-7281-4337-95d3-73f553d71db1" />

- **Model(s) and data actually used:** [Names, versions, links, and any changes from the plan.]
    - Used SimLM model to help with generating the relevance score: https://huggingface.co/intfloat/simlm-msmarco-reranker
        - Initially, we didn't have a clear criteria for the relevance scoring. However, now we are evaluating the relevance score based on the Ardook profile we created and some eligibility criteria including location, business type, and the intended audience.
    - 
- **Example 1 (SimLM):** Input: bat_di = encode(tokenizer, 'List the scores of the grant available to women entrepreneurs based on the fit', str(row[TEXT_COL]), str(row['Fit'])) → Output: see screenshot below (look at TTP4SI_SimLM_model.ipynb for the full outputs)
<img width="137" height="235" alt="Screenshot 2026-11-10 at 7 25 37 PM" src="https://github.com/user-attachments/assets/5ccd526b-7b00-4b22-9f50-57e7baeee44a" />

  
- **Example 2:** 
- Mini LM Eligibility Training- Current evaluation

  Input = a grant text file, ex. "grantExample.txt" , output = the following data.
<img width="618" height="301" alt="image" src="https://github.com/user-attachments/assets/5a9a8ae2-f8a5-4af8-aece-deaaafe73fad" />

Additionally, training data took in a labelled CSV (sentences.csv) and outputted accuracy checks like this:
location   (11 of 83 test sentences are real requirements)
  zero-shot  recall 1.00  precision 0.50  f1 0.67  accuracy 0.87
  trained    recall 0.91  precision 0.50  f1 0.65  accuracy 0.87
  Missed by trained model (1):
    - "impact in the targeted application areas."

### Attempts and outcomes
| Attempt / change | Worked? (Yes / Partly / No) | Evidence (output, metric, link) | What we learned / next step |
|---|---|---|---|
| [Attempt] | [Status] | [Evidence] | [Learning] |
|Attempted to connect a score to the Ardook data |Partly, presents an output but all the scores are negative though| https://colab.research.google.com/drive/10tfed4YgQFChgk21SibdX6NMZlkokp6t?usp=sharing |I learned that since the data is coming from the same source there could be underfitting due to the familarity in score values.|

### Individual contributions during that week
| Member | What I personally implemented/tested | Result (worked / partly / failed) | Evidence (commit, PR, experiment) | Blocker / next step |
|---|---|---|---|---|
| [Name] | [Specific contribution] | [Status] | [Link] | [Next step] |
| David | Researched online for real potential grant data other than the ones provided | Didn't go well | See Ardook synthetic data | Create synthetic data using LLM to begin training and testing |
| Olivia | I tried to implement relevance scoring based on the data in the ardook spreadsheet | partly |https://colab.research.google.com/drive/10tfed4YgQFChgk21SibdX6NMZlkokp6t?usp=sharing|Continue to work on implentation specifically with output scores. |
| Naomi | Attempted to check against core requirements in the spreadsheet against Ardook's profile via sentence similarity to try and get a relevant score | dropped/switching to different strategy | See Testing Models.ipynb | Changing strategy- use model to identify some set of eligibility-related statements |

## Week 7 — Evaluate: Results Checkpoint

**Deliverable during Week 8 Lab:** Preliminary evaluation results, metrics, development-set details, and 2–3 representative successes or failures. Include what you will improve next.

### Evaluation setup
- **Development data:** A 200-row synthetic grant dataset based on a hypothetical Ardook-like profile, with a predefined split of 160 `Train` and 40 `Test` rows. No supervised training or fine-tuning was performed for the MiniLM/BGE comparison.
- **Input controls:** The embedding experiment uses only `Program`, `Type`, and `Core Requirements`. Eligibility labels, thematic-fit labels, recommendations, status fields, split metadata, and human-written fit explanations are excluded to prevent label leakage.
- **Metrics and rationale:** NDCG@5 measures whether the highest-grade grants appear near the top in the correct order. Precision@5 measures how many of the top five are labeled Excellent or Strong. Spearman correlation measures overall agreement between similarity scores and thematic-fit grades.
- **Comparison:** The earlier SimLM work treated the problem more like similarity classification, using accuracy, precision, and recall. The new experiment treats thematic relevance as a ranking problem and compares `all-MiniLM-L6-v2` with `bge-small-en-v1.5` under identical conditions.

The existing SimLM checkpoint produced:

| System / version | Metric 1 (Accuracy) | Metric 2 (Precision)| Metric 3 (Recall) | Notes |
|---|---:|---:|---:|---|
| SimLM | 62.16% | 30%| 30% | The accuracy was above the 60% threshold so it was successful for the baseline. However, the precision and recall values were on the lower side. This implies that model's strength is identifying similar keywords, but when faced with comparing it to the Ardook profile that is where the model struggles to find matching grants.|

The embedding-ranking follow-up produced:

| Model | NDCG@5 | Precision@5 | Spearman | CPU encode/rank time |
|---|---:|---:|---:|---:|
| all-MiniLM-L6-v2 | 0.828410 | 1.000000 | 0.581156 | 0.883772 s |
| bge-small-en-v1.5 | 0.587034 | 0.600000 | 0.077488 | 1.373303 s |

The SimLM and embedding metrics measure different tasks and should not be
treated as a direct numerical model-to-model comparison. Within the controlled
embedding experiment, MiniLM performed better than BGE by 0.241376 NDCG@5 and
0.400000 Precision@5.



### Successes, failures, and interpretation
| Example / category | Expected behavior | Actual behavior | Success or failure? | Likely reason |
|---|---|---|---|---|
| SimLM predictions| Calculates predictions based on the relevance scores from the SimLM model | Produces predictions/percentage values for the top 10 eligible grants| Success | The reason being is that the prediction values are mainly based on the prompt of the model which influences these outputs. |
| MiniLM primary top five | Excellent and Strong eligible/open grants should appear first. | All five top-ranked grants were Excellent or Strong, producing Precision@5 of 1.0. | Success | MiniLM represented the hypothetical mission and permitted grant descriptions effectively on this synthetic test pool. |
| BGE primary top five | BGE should place the same highly relevant grants near the top. | BGE placed one Moderate and one Weak grant in its top five, producing Precision@5 of 0.6. | Partial failure | The short, requirement-heavy permitted text may not provide enough neutral purpose detail for BGE's representation. |
| Unfiltered ranking | Relevant grants should rank highly, but hard constraints still need separate checking. | Both models placed two Ineligible grants and one non-open grant in their unfiltered top five. | Expected limitation | Embedding similarity measures themes, not geography, applicant restrictions, deadlines, or availability. |
| Model stability | Reasonable embedding models should produce broadly similar rankings. | Several grants moved more than 20 positions between MiniLM and BGE. | Failure / uncertainty | The models emphasize different terms and semantic relationships, especially when descriptions are sparse. |

- **What improved?** The new evaluation uses a fixed held-out split, identical candidate pools, ranking-specific metrics, deterministic ordering, explicit schema validation, and protections against label leakage. Twelve unit tests passed.
- **What did not improve?** Neither embedding model can reliably determine eligibility or availability. The synthetic labels and hypothetical mission also do not establish performance on verified real grants.
- **Next experiment:** Build a separate eligibility/availability stage, obtain independent human relevance judgments for real grants, and evaluate MiniLM on that set without changing the query or feature selection based on test results.

### Individual contributions during that week
| Member | Work completed | Result (worked / partly / failed) | Evidence | Next step |
|---|---|---|---|---|
| Olivia | I worked on normalizing the score values from last week, created prediction values for the model, and developed the evaluation metrics as well. | partially, the accuracy was above the goal threshold but precision and recall were not| https://colab.research.google.com/drive/17F2tcFgMOSILFkfg9LDv9CIuKJQ7tjf9?usp=sharing|Combine the results from the summarization model into the input of the SimLM model to create a single baseline. As well as, look into ways to improve the precision and recall outputs too.|
| David | Prepared and validated the 200-row synthetic dataset and predefined 160/40 split; implemented and ran the leakage-safe MiniLM-versus-BGE ranking evaluation; calculated NDCG@5, Precision@5, and Spearman; exported rankings; analyzed failures; and added 12 tests and reproducibility documentation. | Worked for the synthetic held-out evaluation; MiniLM outperformed BGE, but real-world accuracy remains unverified. | [`results/model_comparison_report.md`](results/model_comparison_report.md), [`results/model_comparison_metrics.csv`](results/model_comparison_metrics.csv), and [`tests/test_grant_comparison.py`](tests/test_grant_comparison.py) | Add a separately verified eligibility stage and evaluate on independently labeled real grants. |
|Naomi| I was out sick this week but worked on improving the training data for the eligibility testing code and ran it to see an improved accuracy compared to a zero shot program|partly worked|See sentences.csv |Data needs further refining, Ardook comparison profile needs more details|
---

## Week 8 — Stress-Test: Reliability on Hidden Data

**Deliverable during Week 9 Lab:** Hidden-test results (as provided by the TA), analysis of at least three important failure cases, and a prioritized improvement plan.

- **Submitted system version / commit:** `experiment/bge-vs`; prediction commit `02ffe7e`, released-label evaluation commit `ab365cd`
- **Hidden-test metrics and leaderboard result:** After the professor released the labels, BGE achieved **70.0% accuracy, 66.7% precision, 80.0% recall, and 72.7% F1**, with Good as the positive class. The confusion matrix contains 4 true positives, 2 false positives, 3 true negatives, and 1 false negative.
- **Difference from development results:** The binary threshold `0.518063154` was selected only from the 160 synthetic `Train` rows, where calibration produced accuracy `0.468750`, precision `0.458599`, recall `1.000000`, and F1 `0.628821`. On the hidden set, accuracy, precision, and F1 were higher, while recall decreased because one truly Good grant fell below the threshold. The small 10-grant sample and synthetic-to-real transfer prevent broad generalization.

### Hidden-test submission

Only `BAAI/bge-small-en-v1.5` was used. The model received `Program`, `Type`,
and `Core Requirements`; deadlines and current status were excluded as directed.
Scores at or above the frozen threshold map to Relevant/Good, and lower scores
map to Not relevant/Bad.

| Grant ID | BGE prediction | Released label | Correct? |
|---:|---|---|---|
| 1 | Good | Good | Yes |
| 2 | Bad | Bad | Yes |
| 3 | Bad | Bad | Yes |
| 4 | Good | Good | Yes |
| 5 | Good | Good | Yes |
| 6 | Good | Bad | No — false positive |
| 7 | Bad | Good | No — false negative |
| 8 | Good | Bad | No — false positive |
| 9 | Bad | Bad | Yes |
| 10 | Good | Good | Yes |

The TA-format submission is in
[`results/hidden_test_outputs.csv`](results/hidden_test_outputs.csv), and the
method, scores, threshold, and limitations are in the
[`BGE hidden-test report`](results/bge_hidden_test_report.md). The verified
[`confusion matrix`](results/hidden_test_bge_confusion_matrix.csv),
[`evaluation metrics`](results/hidden_test_bge_evaluation_metrics.csv),
[`per-grant label comparison`](results/hidden_test_bge_label_comparison.csv),
and [`evaluation report`](results/bge_hidden_test_evaluation_report.md) were
generated after label release.


| Failure case / category | What went wrong | Possible cause | Severity / user impact | Proposed fix |
|---|---|---|---|---|
| Grant 6 false positive | IOM ELEVATE was predicted Good but labeled Bad because it is restricted to SMEs in specific Armenian border regions. | BGE recognized business and vulnerable-group language but did not enforce the geographic eligibility constraint. | High: the system can recommend grants Ardook cannot apply for. | Add a verified rules/extraction stage for geography and applicant type before semantic ranking. |
| Grant 8 false positive | D-Prize was predicted Good but labeled Bad because it funds distribution of proven poverty interventions rather than AI/data products. | Broad social-impact similarity outweighed the more specific mismatch in funded activity. | Medium: thematic overlap can hide a program-purpose mismatch. | Represent required activities separately and require both eligibility and purpose fit. |
| Grant 7 false negative | TiE Women was predicted Bad but labeled Good; its score `0.481710` fell below the synthetic threshold. | The synthetic calibration threshold did not transfer perfectly to a real woman-founded startup competition. | Medium: a viable opportunity could be missed. | Send low-margin cases to human review and recalibrate only on future labeled development data, not this submitted test set. |

### Changes attempted after stress-testing
| Change | Worked? (Yes / Partly / No) | Evidence | Keep, revise, or revert? |
|---|---|---|---|
| BGE-only binary threshold calibrated before hidden inference | Partly | Produced all 10 required binary predictions, but synthetic calibration accuracy was only 46.9%. | Keep as the submitted baseline; replace with a two-stage eligibility-plus-relevance design later. |
| Ignore deadlines and status | Yes | Neither field enters the BGE document text, matching the professor's instructions. | Keep for this hidden evaluation. |
| TA-compatible `grant_id,label,reason` output | Yes | `results/hidden_test_outputs.csv` contains exactly IDs 1–10 and Relevant/Not relevant labels. | Keep for grading. |
| Released-label evaluation | Yes | Joined predictions and labels by grant ID and computed a 4 TP / 2 FP / 3 TN / 1 FN confusion matrix plus accuracy, precision, recall, and F1. | Keep; use the three errors to design the next eligibility-plus-fit system. |

### Individual contributions during that week
| Member | Work completed | Result (worked / partly / failed) | Evidence | Next step |
|---|---|---|---|---|
| David | Implemented the BGE-only hidden-test classifier, calibrated its threshold without hidden labels, submitted all 10 predictions, joined the released labels by grant ID, computed the confusion matrix and verified metrics, and analyzed all three errors. | Completed; BGE classified 7 of 10 correctly, with 70.0% accuracy and 72.7% F1. | [`results/hidden_test_outputs.csv`](results/hidden_test_outputs.csv), [`results/hidden_test_bge_label_comparison.csv`](results/hidden_test_bge_label_comparison.csv), and [`results/bge_hidden_test_evaluation_report.md`](results/bge_hidden_test_evaluation_report.md) | Add a separate eligibility checker and human review for borderline cases. |
|Olivia |I worked on improving the precision and recall scores in the SimLM model. I did this by experimenting with the prompts I used to generate the relevance scores and being more specific in regards to the type of grants Ardook offers.|Partly, the accuracy scores increased to 72.97% while the precision and recall scores improved significantly by 20% leading to a result of 50% in value. However, the precision and recall scores are still below the goal threshold we wanted to attain. |https://colab.research.google.com/drive/17U42zfK--4KaRpuFYHC9Rnf4bdeD64PD?usp=sharing|Continue to work on the SimLM model to improve the precision and recall values.|
|Naomi| Updated the Github with instructions on running the eligibility code, tested and verified that the training code and the functional code both worked as intended. Additionally worked on tuning the training data to improve precision, recall, and accuracy. Was out sick and unavailable for the stress testing session. |See eligibility and training pass revision files.| Need to work on connecting the eligibility process with the relevance/Olivia's code and start considering frontend ux.|
---

## Week 9 — Responsible AI, Peer Testing, and Final Delivery

**Deliverable during Week 10 Lab:** Document peer-testing feedback, Responsible AI concerns, changes made in response, and the final runnable system. Submit the final project report as instructed.

### Peer testing
- **Team evaluated:** ArdookA2
- **One thing that worked well:** One thing that worked well is that when testing the model with the synthetic data. Their model was more accurate than our own model in regards to the evaluation metrics.
<img width="1486" height="816" alt="Screenshot 2026-11-19 at 3 22 57 PM" src="https://github.com/user-attachments/assets/80450c8e-7d8a-4070-9caf-77a40b24e530" />

- **One meaningful failure:**  A meaningful failure is that when we initially tested the local frontend and inputted the Ardook data, it said that the model didn’t exist. The reason being is that a command line is required to add the hugging face model before to doing the frontend section.
<img width="3020" height="976" alt="Screenshot 2026-11-19 at 2 58 07 PM" src="https://github.com/user-attachments/assets/05eb0045-5c19-4ce2-9dcb-ad2eb8c1f0e2" />

- **One actionable recommendation:** One actionable recommendation is to have clear instructions on how to run the local frontend all in one place within the readme so it's easier to access. They should have step by step instructions starting from cloning the repo going all the way to access the front end, specifically they should mention how to open the frontend when the model is already installed.
- **Feedback received from another team:** The instructions were clear and the models mainly ran smoothly. However, when they tried to test it with the  synthetic data for the eligibility portion of our project, there was no output or there were no logs it only errored out. In addition to that, they mentioned that when using Wave it takes time to reserve GPU computing resources. An area of improvement is to make our program more universal when it comes to the types of inputs the data takes.


### Responsible AI assessment
- **Potential harms or affected users:** A false positive could cause Ardook to waste time on an ineligible grant, while a false negative could hide a useful opportunity. The BGE hidden test produced two false positives and one false negative.
- **Privacy and data handling:** The instructor-provided hidden workbooks remain local and are not included in this Week 9 change. The README references only the existing evaluation summary.
- **Reliability and unsupported claims:** BGE correctly classified 7 of 10 hidden grants, which is useful evidence but too small a sample for a broad real-world accuracy claim.
- **Fairness, accessibility, and usability:** Restrictions involving location, organization type, ownership, and revenue must be checked explicitly instead of inferred from general semantic similarity.
- **Human oversight:** A person should verify the official grant source and all eligibility requirements before acting on a recommendation.
- **Remaining limitations:** BGE combines thematic similarity and eligibility into one score, even though they are different decisions. A separate eligibility stage is still needed.

### Final improvements and outcomes
| Feedback / issue | Change made | Worked? (Yes / Partly / No) | Evidence | Remaining limitation |
|---|---|---|---|---|
| BGE missed hard eligibility restrictions | Added a Responsible AI review and proposed checking eligibility before semantic ranking | Yes as a documented safety improvement | [`bge_hidden_test_evaluation_report.md`](bge_hidden_test_evaluation_report.md): 2 false positives and 1 false negative | The separate eligibility checker still needs to be implemented and tested |
|Improve universality of the input that the program takes | With the SimLM model, I added a function that accepts different types of raw files | Yes |https://colab.research.google.com/drive/1TwGP7pLPVEI47oidl6gPidBMWpHtwIAl?usp=sharing | Have to ensure that the different file types works when calculating the evaluation metrics |

### Individual contributions during that week
| Member | Final implementation / evaluation / documentation contribution | Result (worked / partly / failed) | Evidence | Reflection / remaining work |
|---|---|---|---|---|
| David | Reviewed the BGE hidden-test errors, documented potential harms and model limitations, and defined where human review is required. | Completed | [`bge_hidden_test_evaluation_report.md`](bge_hidden_test_evaluation_report.md) | Similarity ranking should be combined with a separately tested eligibility stage. |
|Naomi | Was incredibly sick and most plans of development/improvement had to be put on pause. Double-checked the code to see if it was running, explored frontend implementation, then cleaned and updated the training file data and tested with synthetic grant descriptions. | See most recent training data csv file |Grant testing files with badly partitioned sentences were making the eligibility checker less effective, by improving the format of the input evaluation files, the sentences and accuracy seems to have improved. | Need to further fine-tune the training data and labels, as well as consider potential frontend implementation to make the code more user-friendly and easier to manage|
| Olivia | Documented the feedback from the other team in the peer testing portion of the README. Also, tested the SimLM model with the synthetic data to help improve precision and recall scores along with experimented with different file types too | Worked | https://colab.research.google.com/drive/1TwGP7pLPVEI47oidl6gPidBMWpHtwIAl?usp=sharing| Through this process, I learned about the importance of universality when it comes to making data inputs more accessible to the user. The SimLM model mainly had spreadsheets as the primary input and was only tested on the Ardook data so the accuracy was higher but was more biased. However, when testing it on synthetic data and various inputs, I noticed that with larger datasets the precision increased but the recall varied. This can be due to the amount of noise that's added while more data is accepted.



### Final submission checklist
- [x] Code and final system/prototype are in the repository
- [x] Setup and run instructions are complete and tested
- [x] Data sources, model versions, and dependencies are documented
- [x] Evaluation results are reported and compared with the baseline
- [x] Important failures and limitations are explained
- [x] Hidden-test and peer-feedback findings are addressed
- [x] Responsible AI considerations and human oversight are discussed
- [x] Every team member's contributions are documented for every week

**Final commit / release:** Final submission -commit 'dc82920'

---

## Setup and Reproducibility (keep updated)

## Eligibility.ipynb-specific instructions 

Note: For running Eligibility.ipynb and the training pass ipnyb, you can upload the notebooks to SCU
OnDemand WAVE. I usually reserve 1 GPU. The notebooks include installation checks for the models and related 
software, alongside instructions on which cells to run. 

The CSV file, "train test with synth" contains the training data. You can add and adjust the labeling of the
data to change how MiniLM calculates its weights for sentence recognition. 

IMPORTANT: In order for the model to read the training data, rename the file to "sentences.csv" and place it under labels/ folder. 
I also may have uploaded the properly named csv file if I remembered to update that here as well. 

## Eligibility: How to run

Once the weights from the train_first_pass_Rev1.ipynb have been saved, run grant_eligibility.ipynb in WAVE (same session)

- Rename GRANT_PATH to a grant txt file you want the eligibility checker to evaluate.

 Jupyter Lab file structure:

├── grants/      #put any grant txt files in here
├── labels/      # this folder will be auto-generated by the code and create a "to_label.csv" this is where you place "sentences.csv" 
grant_eligibility.ipynb
grant_utils.py
train_first_passRev1.ipynb 
  
## SimLM Model Instructions 

To run the TTP4SI_SimLM model_revisedfinal, use Google Colab with CPU runtime. 
 - Important changes to make before testing the code:
     - Change the file_path line so it matches the Ardook data file downloaded on your computer  
     - <img width="2268" height="146" alt="image" src="https://github.com/user-attachments/assets/d580db62-286c-49df-8f20-81f34c686f3f" />
- Optional Changes: can change the alt_path to test different types of input data
     - <img width="1247" height="148" alt="Screenshot 2026-11-30 at 11 58 50 PM" src="https://github.com/user-attachments/assets/bc1e7bbe-fb95-4a32-8ecf-7ea6f5ee02c6" />

## BGE-small vs MiniLM comparison in terminal instructions
In terminal once downloaded to run the BGA vs MiniLM comparison (copy and paste in terminal):
       cd /Users/david/Documents/A3

source .venv/bin/activate

clear

python -m src.compare_grant_embeddings \
  --synthetic data/raw/Synthetic_Ardook_ML_Ready_200.csv \
  --labels data/raw/Synthetic_Ardook_Ground_Truth_200.csv \
  --original data/raw/Original_Ardook_Grant_Tracker_37.csv \
  --mission config/hypothetical_mission.txt \
  --output-dir results/
      -

## Requirements

Python 3.10–3.11, CPU by default, and the pinned packages in
`requirements.txt`. First-time execution requires network access to download the
two Hugging Face models.

### Installation

```bash
/usr/local/bin/python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Run the system

```bash
python -m src.compare_grant_embeddings \
  --synthetic data/raw/Synthetic_Ardook_ML_Ready_200.csv \
  --labels data/raw/Synthetic_Ardook_Ground_Truth_200.csv \
  --original data/raw/Original_Ardook_Grant_Tracker_37.csv \
  --mission config/hypothetical_mission.txt \
  --output-dir results/
```

### Run evaluation

```bash
python -m pytest -q
```

### Repository structure
```text
project/
├── README.md
├── config/
├── data/raw/          # local-only inputs; ignored by Git
├── requirements.txt
├── results/
├── src/
├── tests/
└── docs/
```

## MiniLM versus BGE grant-relevance experiment

This repository now includes a reproducible, CPU-first comparison of
`sentence-transformers/all-MiniLM-L6-v2` and `BAAI/bge-small-en-v1.5`. It ranks
grants for thematic relevance to a configurable **hypothetical** Ardook-like
profile. It does not predict eligibility. The primary held-out comparison first
uses an oracle filter (`Eligible` and `Open`) and then evaluates ranking quality
with NDCG@5 and Precision@5. A separate unfiltered ranking demonstrates why
semantic similarity cannot enforce hard grant constraints.

To prevent label leakage, model text is built only from `Program`, `Type`, and
`Core Requirements`. Labels, status, fit explanations, recommended actions,
scenario metadata, and official-source fields are never embedded. This strict
allowlist also limits how much neutral purpose information the models can use.

The instructor-provided original tracker and local experiment CSVs are ignored
by Git. The derived `results/original_grant_rankings.csv` is also local-only by
default because it reproduces source descriptions. Copy authorized files into
`data/raw/` without committing them:

```bash
cp /path/to/Synthetic_Ardook_ML_Ready_200.csv data/raw/
cp /path/to/Synthetic_Ardook_Ground_Truth_200.csv data/raw/
cp /path/to/Original_Ardook_Grant_Tracker_37.csv data/raw/
```

Use Python 3.10–3.11 (3.10 is tested and shown here), create an isolated environment, and
run the tests before downloading either model:

```bash
/usr/local/bin/python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pytest -q
```     

Run the fixed primary experiment (BGE's retrieval instruction is applied to its
query only and is enabled by default):

```bash
python -m src.compare_grant_embeddings \
  --synthetic data/raw/Synthetic_Ardook_ML_Ready_200.csv \
  --labels data/raw/Synthetic_Ardook_Ground_Truth_200.csv \
  --original data/raw/Original_Ardook_Grant_Tracker_37.csv \
  --mission config/hypothetical_mission.txt \
  --output-dir results/
```

On a machine with very little free disk space, append `--low-disk-mode`. This
uses a task-created temporary cache for one model at a time and removes that
cache after its scores have been retained; later runs must download the models
again.

The command validates IDs, schemas, expected label counts, missing values, and
the predefined 160/40 split before inference. It writes metrics, filtered and
unfiltered synthetic rankings, original-data demo rankings, and a detailed
report under `results/`. Model loading/download time is excluded from the
reported encode-and-rank runtime. Results are meaningful only for this synthetic
profile and label design; real deadlines, eligibility, and organizational facts
require official-source and human verification.

### Measured result

| Model | NDCG@5 | Precision@5 | Spearman |
|---|---:|---:|---:|
| all-MiniLM-L6-v2 | 0.828410 | 1.000000 | 0.581156 |
| bge-small-en-v1.5 | 0.587034 | 0.600000 | 0.077488 |

On the 18-candidate oracle-filtered test pool, MiniLM performed better by
0.241376 NDCG@5 and 0.400000 Precision@5. This is a synthetic-only result, not
proof of real-world performance. See the
[full report](results/model_comparison_report.md) and
[Week 7 presentation notes](docs/week7_presentation_notes.md).

## Eligibility Measured Result (Revision 3)

note- after making some edits to the training data, the accuracy of the training appears to have gotten worse. Oops. 

======================================================================
location   (11 of 83 test sentences are real requirements)
  zero-shot  recall 1.00  precision 0.50  f1 0.67  accuracy 0.87
  trained    recall 0.91  precision 0.50  f1 0.65  accuracy 0.87
  Missed by trained model (1):
    - "impact in the targeted application areas."

======================================================================
business_type   (24 of 83 test sentences are real requirements)
  zero-shot  recall 0.67  precision 0.80  f1 0.73  accuracy 0.86
  trained    recall 0.42  precision 0.91  f1 0.57  accuracy 0.82
  Missed by trained model (14):
    - "Open to women (18 years or older) whose business is at least 50% women-owned and based in the United States or Canada."
    - "Women TechEU targets early-stage women-led deep tech startups."
    - "The founder or co-founder must be the woman and will (if selected) participate"
    - "also currently hold a top management position (CEO, CTO, CSO or equivalent)"
    - "of the shares in the CAP table (capitalisation table) of the company."


##Eligibility Results on file evaluations:

======================================================================
1) Location
Ardook claim: A for-profit company based in Armenia and US United States is eligible to apply.
Verdict: likely met   (rough likelihood 0.96)
Evidence found by: trained first pass
  - "Applicants must be for-profit companies registered in the United States or Armenia."
    pass-1 score 0.62 | entail 0.98 | contradict 0.00 | neutral 0.02
  - "Applicants must be at least 18 years old."
    pass-1 score 0.56 | entail 0.00 | contradict 0.01 | neutral 0.98
  - "Applications must be submitted through the official online portal by March 31, 2027."
    pass-1 score 0.45 | entail 0.00 | contradict 0.00 | neutral 0.99
  - "Nonprofit organizations and government agencies are not eligible for this grant."
    pass-1 score 0.41 | entail 0.00 | contradict 0.07 | neutral 0.93
  - "Companies must have been operating for fewer than five years at the time of application."
    pass-1 score 0.38 | entail 0.00 | contradict 0.01 | neutral 0.99

======================================================================
2) Business type / length of operation
Ardook claim: A early-stage startup that is a for-profit company, founded in 2023, is eligible to apply.
Verdict: likely NOT met   (rough likelihood 0.25)
Evidence found by: trained first pass
  - "Companies must have been operating for fewer than five years at the time of application."
    pass-1 score 0.67 | entail 0.00 | contradict 0.50 | neutral 0.49
  - "Nonprofit organizations and government agencies are not eligible for this grant."
    pass-1 score 0.60 | entail 0.00 | contradict 0.14 | neutral 0.86

======================================================================
3) Preferred audience
Ardook claim: A women-led company working on data and AI tools for small businesses and household environment related dataset gathering is the kind of applicant this grant is meant for.
Verdict: unclear - needs a human check   (rough likelihood 0.48)
Evidence found by: trained first pass
  - "Priority will be given to women-led businesses and founders from underrepresented groups."
    pass-1 score 0.80 | entail 0.00 | contradict 0.00 | neutral 0.99
  - "We especially welcome projects that use data or artificial intelligence to help small businesses."
    pass-1 score 0.55 | entail 0.00 | contradict 0.00 | neutral 1.00
  - "Early-stage startups, including pre-revenue companies, are encouraged to apply."
    pass-1 score 0.53 | entail 0.00 | contradict 0.01 | neutral 0.99
  - "Projects focused on environmental data collection are also a strong fit for this program."
    pass-1 score 0.51 | entail 0.00 | contradict 0.00 | neutral 1.00
  - "The Brightpath Foundation is a fictional organization created for testing purposes."
    pass-1 score 0.46 | entail 0.00 | contradict 0.05 | neutral 0.95

======================================================================
audience   (26 of 83 test sentences are real requirements)
  zero-shot  recall 0.42  precision 0.65  f1 0.51  accuracy 0.75
  trained    recall 1.00  precision 0.33  f1 0.50  accuracy 0.37

