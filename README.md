# 🐄🐃 Cattle and Buffalo Classifier

Deep Learning model using Transfer Learning with MobileNetV2.

## Quick Start
```python
from tensorflow.keras.models import model_from_json
import json

with open('model_architecture.json', 'r') as f:
    model = model_from_json(f.read())
model.load_weights('model_weights.h5')

with open('class_names.json', 'r') as f:
    class_names = json.load(f)['class_names']
```

See files for detailed metrics and visualizations!
