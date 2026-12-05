Exploring Vocabulary Patterns in English Literary Texts

Ulfan Mirzazada

University of Basel

Applied Programming Projects

Autumn 2026

Project Overview

This project explores vocabulary patterns in two English short stories using Python. The main aim is to identify differences and similarities in vocabulary and examine how these patterns relate to the themes of the stories.

Research Question

How can computational text analysis help identify vocabulary patterns and support literary interpretation?

Texts Analysed

* The Gift of the Magi by O. Henry
* The Story of an Hour by Kate Chopin

Methods

The analysis was carried out in Google Colab using Python.

The main steps included:

1. Loading and preparing the literary texts.
2. Tokenization and word frequency analysis.
3. Removing punctuation and common stopwords.
4. Visualizing the most frequent words.
5. Comparing relative word frequencies per 1,000 words.
6. Calculating lexical diversity using the type-token ratio (TTR).
7. Identifying and visualizing frequent bigrams.
8. Analysing word lengths and their distributions.
9. Examining keywords in context (KWIC).
10. Creating reusable Python functions.

Summary of Results      

Measure                            The Gift of the Mag              The Story of an Hour

Total words                          2,071                             1,016

Unique words                         754                                455

Lexical diversity                    36.41%                             44.78%

Average word length                  4.20                               4.33

Key Findings

In The Gift of the Magi, the word “hair” appears 14 times and can be connected to the themes of love and sacrifice.

In The Story of an Hour, words such as “free”, “life”, and “door” have higher relative frequencies and can be associated with freedom and personal independence.

The bigram analysis revealed combinations such as “eighty seven”, “seven cents”, “open window”, and “blue sky”.

The word length distributions are similar in both stories, with three-character words being the most frequent.
The KWIC analysis provided additional context for selected keywords and helped connect the numerical findings with literary interpretation.

Tools and Libraries Used

* Python
* Google Colab
* Matplotlib
* NumPy
* Scikit-learn
* Regular expressions (re)
* Collections (Counter)
* GitHub

How to Run the Project

Open the Jupyter Notebook in Google Colab and select “Run all” to execute the analysis.
The two literary text files are included in this repository.

Limitations

The analysis is based on only two short stories. Lexical diversity is influenced by text length, and some bigrams may cross sentence boundaries because punctuation was removed during text preparation.

Computational results should therefore be interpreted alongside close reading.

Conclusion

This project demonstrates how Python can support literary text analysis through quantitative and contextual methods.
It allowed me to combine my background in English Studies with programming and Digital Humanities. The reusable functions can also be applied to additional literary texts in future research.
