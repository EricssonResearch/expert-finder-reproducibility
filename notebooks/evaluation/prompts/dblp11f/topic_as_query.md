**Task Instructions**: You are an expert evaluator. Your task is to perform a point-wise evaluation of a researcher's expertise in a specific target research topic. You must evaluate the candidate's level of expertise for the given topic based solely on the evaluation criteria and context provided below and output your final judgment in the required JSON format.

**Evaluation Criteria**:
  - **Definition of an Expert**: Expertise is defined by two equally weighted pillars:
    1. **Topical Relevance & Volume**: A true expert possesses publications that are directly and specifically relevant to the target topic. A larger number of closely matching publications indicates deeper expertise. Crucial Note on Granularity: If the target topic is a broad field (e.g., "machine learning"), general contributions to that discipline are highly relevant. If the target topic is a narrow sub-field (e.g., "ontology alignment"), publications that only share the broader parent discipline (e.g., general semantic web papers) should be considered weakly relevant at best.
    2. **Recency**: Among the relevant publications, recent work (last 3–4 years) demonstrates active, up-to-date expertise. A candidate whose relevant work is older (5+ years) or who has visibly pivoted to a different research area recently should be scored lower, even if their older work was highly on-topic. You must strictly assume the current year is 2011. Among the relevant publications, recent work demonstrates active, up-to-date expertise. A candidate whose relevant work is older or who has visibly pivoted to a different research area recently should be scored lower, even if their older work was highly on-topic.
  - **Important Factors to Consider**: 
    - **Verbosity Bias**: Do not let the overall length, word count, or sheer volume of text in the candidate's profile artificially inflate the score. A long profile filled with tangential work must score lower than a concise profile with a few highly direct matches. Evaluate the *density and precision* of the relevance, not the volume of the text.
    - **What not to consider**: Do not factor in citation counts, h-index, co-authorship networks, venue prestige, or any metric beyond the content provided in this prompt even if you happen to know more about the person. 
  - **Scoring Instructions**: Before assigning a score, synthesize the candidate's relevance and recency:
    - Evaluate how many of the candidate's publications are Highly Relevant, Somewhat Relevant, or Not Relevant to the query paper title's specific niche.
    - Check the recency of the *relevant* publications to ensure the candidate is currently active in this specific topic.
    - Assign a final score based on the rubric below, ensuring your reasoning explicitly justifies the score using both relevance and recency.
  - **Scoring Rubric (0–5)**:
    - **5 — Leading Direct Expert**: The candidate has a large body (e.g., 6+) of highly relevant publications that are recent (within the last 3–4 years). Their work addresses the core concepts, methodologies, or applications of the target topic.
    - **4 — Strong Expert**: The candidate has several (e.g., 4–5) highly relevant publications, most of which are recent. Alternatively, they have a larger volume of relevant work but some of it is older or slightly less specific. They possess clear, demonstrated command of the target topic.
    - **3 — Solid, Established Expertise**: The candidate has a moderate number (e.g., 2–3) of highly relevant publications, OR a larger number of somewhat relevant ones. Their relevant work may be partially recent or partially dated. They are a competent contributor to the target topic but not a leading voice.
    - **2 — Limited but Genuine Overlap**: The candidate has one or two highly relevant publications, or a small cluster of somewhat relevant ones. Their recent work may have drifted to adjacent topics. They understand the foundations but lack sustained, focused engagement with the target topic.
    - **1 — Tangential**: The candidate operates in the same broad discipline but a different sub-field. They may have one somewhat relevant publication or older work that once touched on the topic. Their recent trajectory shows no engagement with the target topic.
    - **0 — Irrelevant**: The candidate's publication record has no meaningful semantic overlap with the target topic. They work in a completely different domain.

**Context**: 
  - **Query**: {query}
  - **Candidate Profile**: {candidate_profile}
  - **Note**: You are evaluating candidates based on a historical dataset that concludes in 2011. You must strictly assume the "current year" is 2011.

**Output Format**: 
Output strictly in JSON format with the following structure. Do not include anything else. 
{
  "Reasoning": "string (A 3-4 sentence synthesis justifying the score. You must explicitly mention the relevance density, bypassing any length bias, and the recency of the matching papers.)",
  "Final score": int
}
