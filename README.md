## CloudBreaker

### Main Notebook

* **`Working_version_of_CloudBreakerLarge (1).ipynb`** contains the complete code for training and testing the model.

### Pretrained Weights

* **Best Cosine Scheduler Model Weights:**
  [Download from Kaggle](https://www.kaggle.com/datasets/sakibahmed91/weights-of-cloudbreaker-larger-version)

* **Scaler and VQ Model Weights (for Sentinel-1 and Sentinel-2 encoding/decoding):**
  [Download from Kaggle](https://www.kaggle.com/datasets/sakibahmed91/vq-model-and-scaler-model-weights)

### Fine-Tuning

* Use **`Fine_Tuning_CloudBreaker_for_Disaster.ipynb`** to fine-tune the model on specific disaster scenarios using cloud-free images.
* **Important:** Make sure to **uncomment the fine-tuning loop** in the notebook during this step.
* Also use **`Fine_Tuning_CloudBreaker_for_Disaster.ipynb`** to test the model on specific disaster scenarios after fine-tuning.

