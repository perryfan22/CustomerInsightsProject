# CustomerInsightsProject
Amazon Text Analysis for Product Review
Beyond Star Ratings: Tapo C210 vs. Wyze Cam Pan v3
This project analyzes 134 Amazon customer reviews of two similarly priced pan-and-tilt security cameras: 81 for the Tapo C210 and 53 for the Wyze Cam Pan v3. An executed Jupyter notebook combines review text with ratings, dates, verified purchase status, and helpful votes to examine what customers praise, where they run into problems, and what they consider good value.
- Sampling and review metadata: Documents how reviews were selected and compares rating distributions, date coverage, verified purchase share, and helpful votes.
- Distinctive language: Uses TF-IDF to rank terms and phrases, visualizes them with word clouds, and checks whether differences persist after balancing the sampled star ratings.
- Review length and sentiment: Estimates product-specific Spearman correlations with bootstrap intervals and compares the language and VADER sentiment of reviews with and without helpful votes.
In the collected reviews, Tapo customers praised image quality and value while reporting contrasting experiences with setup and connectivity. Wyze reviews stood out for discussion of microSD recording, problems that appeared after months or years of use, and support. The analysis links these patterns to individual reviews so readers can inspect the evidence.
Reproduce the analysis
Open customer_insights.ipynb to read the saved outputs and figures. To rerun it, install the dependencies with pip install -r requirements.txt, keep the CSV files beside the notebook, and run all cells in order. Start with customer_reviews.csv for the source data and sampling_protocol.md, collection_log.csv, and data_dictionary.csv for provenance and field definitions.

Amazon’s review pagination limited coverage in some rating and date groups. The sample deliberately oversamples lower ratings, so its averages cannot estimate Amazon-wide ratings or product failure rates. The sentiment reference labels were AI-assisted and lack independent human validation.
