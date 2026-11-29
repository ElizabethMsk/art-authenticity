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
