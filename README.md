# Attiva l'ambiente conda
conda activate gpu-tf

# Installa TensorFlow per GPU (include automaticamente CUDA e cuDNN)
pip install tensorflow[and-cuda]

# Verifica che TensorFlow riconosca la GPU
python -c "import tensorflow as tf; print('GPU disponibili:', tf.config.list_physical_devices('GPU'))"

# Installa le altre librerie necessarie
pip install numpy matplotlib scikit-learn opencv-python pillow albumentations vit-keras

# Verifica installazioni
pip install --upgrade pip