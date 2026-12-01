# Bharat ADAS - V2V prototype (Indian roads)

pip install -r requirements.txt

python generate_dataset.py   # 1,00,000 synthetic rows -> data/indian_roads_adas.csv

python train_model.py        # compares 4 models, saves the best -> model/best_model.joblib

python app.py                # open http://127.0.0.1:5000
