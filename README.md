# **Project Summary**

Welcome to the GPT-2 Recipe Generator! This project uses a fine-tuned GPT-2 model with LoRA (PEFT) to generate creative, high-quality recipes from your chosen ingredients and titles. Whether you want to experiment in the kitchen or need inspiration for your next meal, this AI-powered tool makes cooking fun, interactive, and easy for everyone.


# 👩‍🍳 Welcome to the Interactive GPT-2 Recipe Generator!

Ready to cook up something new? This project lets you generate creative recipes using a fine-tuned GPT-2 model with LoRA (PEFT) — all with just a few clicks or lines of code!

---

## 🗂️ What's Inside?

```
├── Finetuned-GPT2-RecipeBot.ipynb    # Jupyter notebook for training & evaluation
├── streamlit_recipe_app.py        # Interactive web app (Streamlit)
├── requirements.txt               # All dependencies
├── models/                        # Model checkpoints & data
├── tokenizer/                     # Tokenizer files
├── peft_model/                    # LoRA adapter files
└── 3A2M_EXTENDED.csv              # Original dataset
```

---

## 🚀 Get Cooking in 3 Steps!

### 1️⃣ Download Model Files

👉 **First, download the model files from [GitHub Releases](https://github.com/YOUR_USERNAME/YOUR_REPO/releases):**
    - `models.zip` (model + data)
    - `tokenizer.zip` (tokenizer)
    - `peft_model.zip` (LoRA adapters)

Unzip everything into this project folder.

### 2️⃣ Try the Notebook (Evaluation)

Open the notebook:

```bash
jupyter notebook Finetuned-GPT2-RecipeBot.ipynb
```

➡️ **Run the last 6-8 cells** (marked "INDEPENDENT MODEL EVALUATION SECTION") to load the model, generate recipes, and see evaluation metrics & visualizations.

### 3️⃣ Launch the Web App

Install dependencies and start the app:

```bash
pip install -r requirements.txt
streamlit run streamlit_recipe_app.py
```

Then open [http://localhost:8501](http://localhost:8501) in your browser!

---

## 🎨 What Can You Do?

- 📝 **Type in ingredients and a recipe title**
- 🎚️ **Choose creativity level** (Conservative → Experimental)
- ⚡ **Generate recipes instantly**
- 💾 **Save, view, or download** your creations
- 🛠️ **Tweak advanced settings** (temperature, top-p, max length)

---

## 🧪 Example: Generate a Pancake Recipe

**In the notebook:**
```python
prompt = "Ingredients: eggs, flour, milk\nTitle: Pancakes\nRecipe:\n"
recipe = generate_recipe(eval_model, eval_tokenizer, prompt)
print(recipe)
```

**In the app:**
1. Enter: `eggs, flour, milk`
2. Title: `Pancakes`
3. Creativity: `Balanced`
4. Click **Generate Recipe**

---

## 📊 How Good Is It?

- **BLEU Score**: Measures recipe quality
- **Diversity**: Unique, creative outputs
- **Success Rate**: How often it makes sense
- **Visual Reports**: See results in the notebook

---

## 🛠️ Requirements

- Python 3.8+
- PyTorch 1.9+
- Transformers 4.30+
- PEFT 0.4+
- Streamlit 1.28+
- CUDA (optional, for speed)

---

## 🧩 Troubleshooting

**Model not found?**
   - Make sure `models/`, `peft_model/`, and `tokenizer/` folders exist
**CUDA errors?**
   - Set device to CPU in the code if you don't have a GPU
**Import errors?**
   - Run `pip install -r requirements.txt`
**Streamlit issues?**
   - Update Streamlit to the latest version

---

## 🚀 Want to Go Further?

- Add new evaluation metrics (ROUGE, BERTScore)
- Try different base models (GPT-Neo, T5)
- Expand the dataset for more variety
- Deploy the app to Streamlit Cloud or Hugging Face Spaces

---

## 📜 License & Credits

This project is for educational and research use. Please respect dataset and model licenses.

---

## 🥳 Ready to Cook with AI?

Fire up the notebook or app, toss in your favorite ingredients, and let GPT-2 whip up something delicious. **Bon appétit! 🍳🤖**

---

<div align="center">
   <h3>👨‍💻 Crafted with passion by</h3>
   <h2>✨ Asfand Ahmed ✨</h2>
   <p>Thanks for checking out this project! If you enjoyed it, drop a ⭐ or share your favorite AI-generated recipe with me!</p>
   <p>Happy coding & happy cooking! 🥘🚀</p>
</div>
