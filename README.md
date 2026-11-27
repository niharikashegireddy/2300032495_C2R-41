CultureCheck -- Culturally Grounded Multilingual Evaluation Platform
Project ID: LANG-55
Project Title: Culturally Grounded Multilingual Everyday-Knowledge
Evaluation and Remediation Platform
Prototype: CultureCheck
1. Project Overview
CultureCheck is a research prototype designed to support the evaluation
of multilingual question-answering systems using culturally relevant
everyday-knowledge datasets. It focuses on organizing multilingual
question-answer (QA) data and retrieving relevant reference evidence for
culture-related queries.

The current Review-2 prototype demonstrates dataset processing and
retrieval using character n-gram TF-IDF and cosine similarity. It
provides a foundation for the broader evaluation and remediation
platform planned for subsequent project development.
2. Project Objectives
- Work with multilingual and culturally relevant QA datasets.
- Prepare and organize question-answer records for evaluation.
- Retrieve relevant reference answers for cultural queries.
- Present benchmark-grounded evidence to support analysis.
- Establish a reproducible foundation for future multilingual
  evaluation.
3. Datasets
The project references the following datasets:
  Dataset                             Description / Use
  MILU                                Multilingual Indian language
understanding data, including
Telugu, Bengali, Hindi and other
languages.

  BLEnD                               Benchmark data for language and
cultural diversity in everyday
knowledge.

  SANSKRITI                           Cultural knowledge dataset used as
a project data source.

  DRISHTIKON                          Dataset source considered for
culturally relevant evaluation.
IndicQuest                          Indic-focused question-answer
resource considered for the
project.
Dataset preparation
The project workflow includes loading dataset files, checking and
preparing question-answer records, handling duplicate records, and
organizing data for retrieval and evaluation.

Reported prototype data processing: 103 files processed and 40,025
unique question-answer pairs retained.

Dataset availability, format, annotations and permitted usage may vary
by source. Refer to each dataset's original publication or repository
for its license and usage conditions. Cite the original dataset
providers when using their data.
Dataset files are not included in this repository by default. Download
them from their original sources and keep them in the appropriate
local data folders. Do not upload restricted or large raw datasets
without checking their licenses and redistribution permissions.

4. Implemented Prototype
The current prototype demonstrates:
- Dataset loading and processing.
- Question-answer record preparation.
- Character n-gram TF-IDF text representation.
- Cosine-similarity-based retrieval.
- Top-5 reference retrieval for cultural queries.
- Display of retrieved reference information in the prototype
  interface.
Example cultural queries
The prototype was tested with queries relating to:
- Onam
- Pongal
- Ugadi
- Durga Puja
- Pookalam
The recorded top-retrieval similarity values for the tested examples
ranged from 0.384 to 0.743. These values represent retrieval
similarity, not model accuracy.
5. System Workflow
6. Load the available dataset files.
7. Prepare and validate question-answer records.
8. Process text using character n-gram TF-IDF.
9. Convert records into numerical text representations.
10. Compare the query with available records using cosine similarity.
11. Retrieve the top-5 relevant reference records.
12. Display the retrieved evidence in the prototype.
13. Technology Stack
  Technology     Purpose
  Python         Main programming language
Streamlit      Prototype user interface
Pandas         Dataset handling and processing
Scikit-learn   TF-IDF vectorization and similarity-based retrieval
NumPy          Numerical operations

The exact installed package versions are defined in requirements.txt.
7. Repository Structure
CultureCheck/
│
├── app.py                 # Streamlit application
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
│
├── data/
│   ├── MILU/              # Place downloaded MILU files here
│   ├── BLEnD/             # Place downloaded BLEnD files here
│   ├── SANSKRITI/         # Place downloaded files here, if used
│   ├── DRISHTIKON/        # Place downloaded files here, if used
│   └── IndicQuest/        # Place downloaded files here, if used
│
└── outputs/               # Optional generated outputs
The data/ and outputs/ folders are suggested locations for local
project files. They may need to be created if they are not already
present in the repository.
8. Installation and Execution
Prerequisites
- Python 3.10 or a compatible Python version.
- pip package manager.
- Git (optional, for cloning the repository).
Step 1: Clone the repository
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd CultureCheck
Step 2: Create a virtual environment (recommended)
python -m venv venv
Activate it on Windows:
venv\Scripts\activate
Step 3: Install dependencies
python -m pip install -r requirements.txt
Step 4: Add dataset files
Download the datasets you are authorized to use from their original
sources. Place the files in the corresponding local data folders and
update the dataset paths in the application if required.
Step 5: Run the application
python -m streamlit run app.py
Streamlit will display a local URL in the terminal. Open that URL in
your browser to use the prototype.
9. Prototype Results
The current prototype processing and retrieval evidence includes:

  Metric / Activity                                        Reported Result
  Files processed                                                      103
Unique QA pairs retained                                          40,025
Retrieval method                                 Character n-gram TF-IDF
Similarity measure                                     Cosine similarity
Retrieved references                                               Top-5
Observed similarity range in tested examples                0.384--0.743

Note: Retrieval similarity is not equivalent to accuracy, precision,
recall or overall LLM performance. Those evaluation metrics should be
reported only after the corresponding evaluation experiments have been
executed.
10. Current Scope and Future Development
The current prototype establishes dataset processing and
similarity-based reference retrieval.

The broader project direction includes further development of:
- Leakage-resistant dataset partitioning.
- Exact-match and semantic evaluation.
- Confidence calibration.
- Language-wise performance comparison.
- Cultural-error analysis.
- Evidence-based remediation and re-evaluation.
These are future development areas and should not be interpreted as
completed features of the current prototype unless supported by
implementation and test results.
11. Limitations
- Retrieval quality depends on the available dataset records and their
  preparation.
- Similarity scores indicate textual relevance, not factual
  correctness.
- Dataset coverage may differ across languages and cultural contexts.
- The current retrieval prototype does not by itself establish the
  quality or fairness of an LLM.
- Results should be interpreted within the scope of the tested queries
  and available data.
12. Team and Academic Submission
This repository contains the software prototype and documentation
developed for the LANG-55 capstone project.

Project: Culturally Grounded Multilingual Everyday-Knowledge
Evaluation and Remediation Platform
Prototype Name: CultureCheck
13. Acknowledgement
We acknowledge the authors and maintainers of the multilingual and
cultural datasets used or considered in this project. Please consult and
cite the original dataset publications and repositories when reusing
their resources.
