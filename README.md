# AI Image Captioning - Student Version

## Welcome Students!

This directory contains everything you need to learn about AI image captioning through hands-on practice.

## 📁 What's Included

- `student_notebook.ipynb` - Your interactive learning notebook
- `modules/` - Pre-built Python modules for the AI model
- `images/` - Sample images to test with
- `requirements.txt` - Python packages needed

## 🚀 Getting Started

### Step 1: Set Up Your Environment

1. Create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

### Step 2: Download the AI Model

Before running the notebook, you need to download the BLIP model:

```bash
python -c "from transformers import BlipProcessor, BlipForConditionalGeneration; BlipProcessor.from_pretrained('Salesforce/blip-image-captioning-base'); BlipForConditionalGeneration.from_pretrained('Salesforce/blip-image-captioning-base')"
```

This will download approximately 1GB of model files to your cache directory.

### Step 3: Start JupyterLab

For local use:
```bash
jupyter lab
```

For remote access:
```bash
jupyter lab --no-browser --allow-root
```

Then open `student_notebook.ipynb` and start learning!

## 📚 What You'll Learn

1. How to load and work with AI models
2. Image processing techniques
3. Generating captions using AI
4. Building modular, reusable code
5. Real-world applications of AI

## 🔧 Troubleshooting

### Kernel Not Found
If you don't see the correct Python kernel in Jupyter:
```bash
python -m ipykernel install --user --name=image_caption_venv --display-name="Python (image_caption_venv)"
```

### Module Import Errors
Make sure you've activated your virtual environment and installed all requirements.

## 💡 Tips for Success

- Read all instructions carefully before running code cells
- Experiment with different images
- Try modifying the code to see what happens
- Ask questions if you get stuck!

## 📖 Additional Resources

- [BLIP Model Documentation](https://huggingface.co/Salesforce/blip-image-captioning-base)
- [Transformers Library](https://huggingface.co/docs/transformers/index)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)

---

Happy Learning! 🎉
