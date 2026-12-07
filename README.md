# CoT judge check: human labeling site

https://keyuwww.github.io/cot-judge-labeling/

Human check of the LLM judge that decides whether a wrong answer under authority pressure first reached the correct answer. 90 model outputs (three models, factual recall and logic), blind to the model and the judge.

Three labelers, two labels per item: labeler 1 does blocks A + B (H01–H60), labeler 2 B + C (H31–H90), labeler 3 C + A. Labels save in the browser; when done, each labeler downloads a CSV from **Export / save** and sends it to the group. The answer key and the scoring script stay in the private project repo.
