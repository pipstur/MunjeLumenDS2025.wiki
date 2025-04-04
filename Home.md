# Roadmap/todo

#### Add to preprocessing:
- Scaling with padding (bcs scaling can change lesion symmetry)
- Segmentation of lesion
- Lighting normalization (CLAHE, histrogram equalization)
- Artificial skin tone darkening/color normalization

#### Classification and model optimizations
- Model quantization
- Model pruning 
- Take best models and make ensembles
   - Use models with different hyperparameters, different preprocess flags, and different architectures. The more independent they are from each other, the better the ensembles will be
   - Try different voting schemes
  

#### Towards end:
- Build inference script according to competition requirements
- Separate requirements.txt for training and inference
- Separate readme for model training and inference
- Make readmes pretty and nice 🌈🌈🌈