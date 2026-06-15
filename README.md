## To Run the project
1. Connect to T4 GPU (google's GPU) using google colab for faster model training
2. To Get LLM model: create your hugging face account, then for "llama-3.2-3B-Instruct" model accept the LICENSE AGREEMENT to access this model
3. Create a huggingface access token from your profile, name of the token should be "HF_TOKEN"; then copy the access key
4. In google colab notebook, Add a new secret key from the menu (left side): Name of Key: "HF_TOKEN" and paste the access key in the value field
5. Run all cells (Initially it takes around 10 to 15min to load the model)
6. Then, in the last cell, Provide your medical doubts / queries in the input text field or click to load PubMED abstract and click "Generate/detect" button 
