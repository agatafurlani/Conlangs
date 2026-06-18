### **Content and columns**
The dataset contains 19 features for each conlang:
- Name (str) – name of the conlang
- Year (int), Century\* (int), Decade\* (int) – year of creation and derived temporal groupings
- Author (str) – creator's background/occupation
- Author category\* (str) – categorized field: language, education, science, art, or other
- Age (float) – author's age at creation
- Cohort\* (str) – author's age group
- Purpose (str) – intended use: AUX (auxiliary), ART (artistic), ENG (engineered), CON (constructed worlds), ZON (zonal), VIS (visual), RIT (ritual), or other
- Morphology (str) – morphological typology: ISOL, AGG, FLEX, POLY (combinable)
- Structure (str) – word order: SVO, SOV, VSO, etc.
- Base Languages (str) – source natural languages
- Speakers (float) – estimated number of speakers (0–3,000,000)
- Alphabet (float) – number of characters in the writing system
- Vowels / Consonants (float) – phonemic inventory counts
- Location, Country\*, Continent\* (str) – geographic origin of the author

\* only in the .pickle file

### **Information**
The categorization of authors is based on personal and subjective associations.  

This dataset collects information on 120 constructed languages (conlangs) spanning from the 12th century to 2021.  
Data was gathered from multiple sources, including Wikipedia, official conlang websites, and – when possible – direct correspondence with the language creators themselves.

Find the dataset here: https://www.kaggle.com/datasets/agataf17/conlangs
