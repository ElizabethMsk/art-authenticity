# Art Authenticity with Explainable AI

Система определения подлинности произведений искусства с визуальным объяснением решений на основе XAI (Explainable AI).

##  Задачи проекта
- **Классификация художника**: определение автора картины
- **Классификация стиля**: барокко, импрессионизм, кубизм и др.
- **Определение подлинности**: оригинал vs копия/подделка
- **Объяснимость (XAI)**: визуализация участков, повлиявших на решение модели

##  Технологии
- **Deep Learning**: PyTorch, Vision Transformers, ConvNeXt
- **Explainable AI**: Grad-CAM, Attention Maps
- **Датасеты**: WikiArt, Met Museum API, Kaggle

##  Быстрый старт
```bash
git clone https://github.com/ВАШ_ЛОГИН/art-authenticity.git
cd art-authenticity
pip install -r requirements.txt

#### 2. Создание requirements.txt
```python
%%writefile requirements.txt
torch>=2.0.0
torchvision>=0.15.0
transformers>=4.30.0
datasets>=2.14.0
pandas>=2.0.0
numpy>=1.24.0
Pillow>=10.0.0
opencv-python>=4.8.0
matplotlib>=3.7.0
pytorch-grad-cam>=1.4.0
tqdm>=4.65.0
requests>=2.31.0
%%writefile -a .gitignore

# Data (хранится на Google Drive)
raw_data/
processed_data/
*.jpg
*.png
*.jpeg
*.zip

# Models (слишком большие для GitHub)
*.pth
*.pt
*.h5
*.onnx
models/
checkpoints/

# Secrets
kaggle.json
.env
*.key
