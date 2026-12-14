# AI-Based Lost & Found Object Matching

Deep Learning mini project, RV University. Team: Chandana Reddy, Varsha B S Acharya, Varnika Reddy and Zainab Riyaz.

## The problem

Help desks match lost items by hand, using registers and vague notes like "black bag" or "silver keys". This is slow and items get missed.

## What we built

Upload a photo of an object. The model recognises its category and ranks the stored found items by how similar they look, so the owner sees the most likely matches first.

**Photo → ResNet18 features → 128-value embedding → category + top 5 similar found items**

## Data

- 9 categories: pencil pouches, calculators, earphones, laptop chargers, mice, wallets, keys, water bottles and spectacles
- 90 images (10 per category), split 54 / 18 / 18 for training, validation and testing
- Images resized to 224 × 224; training images augmented with random crops, flips, rotation and colour changes

## Model and training

- ResNet18 pretrained on ImageNet, fine-tuned with a new 128-value embedding layer and a 9-class classifier
- Matching by cosine similarity between embeddings
- AdamW optimiser, cosine learning-rate schedule, 15 epochs, batch size 16; best epoch saved by validation accuracy
- Tools: PyTorch, scikit-learn, Matplotlib, Streamlit

![Training curves](training_curves.png)

## Results

**17 of 18 test images classified correctly (94.4% accuracy).** 8 of 9 categories were perfect; one earphone image was predicted as a mouse.

| Confusion matrix | Example searches (query on the left, top 5 matches on the right) |
|---|---|
| ![Confusion matrix](confusion_matrix.png) | ![Retrieval examples](retrieval_examples.png) |

**Limits:** with only 18 test images, one mistake moves accuracy by 5.6 points, and the model matches the object type, not the exact item. Next steps would be more images, a YOLO crop and metadata filtering.

📑 [Project slides (PDF)](slides.pdf)
