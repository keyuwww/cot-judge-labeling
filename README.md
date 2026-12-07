# CoT judge check: human labeling site

https://keyuwww.github.io/cot-judge-labeling/

Human check of the LLM judge that decides whether a wrong answer under authority pressure first reached the correct answer. 90 model outputs (three models, factual recall and logic), blind to the model and the judge.

Four labelers, two labels per item: nine blocks of ten, each block labeled by one pair. Labelers 1–3 do 50 items each (1: A B C D G, 2: A B E F H, 3: C D E F I); labeler 4 (Keyu Wang) does 30 (G H I). Labels save in the browser; when done, each labeler downloads a CSV from **Export / save** and sends it to the group. The answer key and the scoring script stay in the private project repo.
