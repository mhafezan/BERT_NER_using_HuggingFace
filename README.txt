# Requirements
pytorch-transformers==1.2.0
torch==1.2.0
seqeval==0.0.5
tqdm==4.31.1
nltk==3.4.5
Flask==1.1.1
Flask-Cors==3.0.8

# Run the following command to train and test the BERT model on CoNLL-2003
python3 bert_train_test.py --bert_model=bert-base-cased --task_name=ner --data_dir=data/ --output_dir=output_base --max_seq_length=128 --do_train --num_train_epochs 5 --do_eval --warmup_proportion=0.1 --learning_rate 5e-5