Group 1

### PART 2

####### Python version used ########
Python 3.7

####### Library requirements #######
nltk
os
sys
argparse
json
csv
pickle
pandas 
math


The directory structure should look like:

[Main Code Directory]
|
|-------- Assignment2_1_evaluator.py
|
|-------- Assignment2_1_ranker.py
|
|-------- model_queries_1.bin
|
|-------- Data
| |
| |---------- CORD-19
| |
| |---------- queries.csv
| |
| |---------- id_mapping.csv
| |
| |---------- qrels.csv


Steps to run:
2A) Assignment2_1_ranker.py

arguments for parser:
	data_path   : stores path to the CORD-19 folder
			: default: ./Data/CORD-19
	model_q_path: stores path to model_queries_1.bin
			: default: ./model_queries_1.bin
			
usage instructions :
python Assignment2_1_ranker.py ./Data/CORD-19 ./model_queries_1.bin 

files generated:
Assignment2_1_ranked_list_A.csv
Assignment2_1_ranked_list_B.csv
Assignment2_1_ranked_list_C.csv

2B) Assignment2_1_evaluator.py

arguments for parser:
	gold_standard  : path to the gold standard qrels.csv
			: default: ./Data/qrels.csv
	evaluated_list : stores path to the ranked lists 
			: default: ./Assignment2_1_ranked_list_A.csv

usage instructions:
python Assignment2_1_evaluator.py ./Data/qrels.csv ./Assignment2_1_ranked_list_A.csv
python Assignment2_1_evaluator.py ./Data/qrels.csv ./Assignment2_1_ranked_list_B.csv
python Assignment2_1_evaluator.py ./Data/qrels.csv ./Assignment2_1_ranked_list_C.csv

files generated : 
Assignment2_1_metrics_A.csv
Assignment2_1_metrics_B.csv
Assignment2_1_metrics_C.csv


