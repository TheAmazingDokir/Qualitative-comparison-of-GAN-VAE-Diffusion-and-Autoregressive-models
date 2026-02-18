# Qualitative comparison of GAN, VAE, Diffusion, and Autoregressive models

![gan generated image](data/image.png)

**Overview:** This project is an experiment in which I implemented and trained models that follow 4 most common image generative architectures: GAN, VAE, Diffusion and Transformer, and then qualitatively compared the generative outputs and training progress.

- This is my first step to writing actual deep learning research papers.
- The dataset “Fantasy/sci-fi full body character concepts” from Kaggle was chosen for this experiment, so that we can explore how each model architecture performs on a pretty standard practical task - “given a set of character images, generate images for new characters”. Character sprite generation and animation is one of my main areas of interest, so I picked this task in contrast to some well-established training benchmark datasets (like MNIST, Oxford flowers or CIFAR-10) to evaluate the performance of the models on a specific yet pretty standard task.
- To put all models in roughly identical conditions, each model was implemented in the simplest version that adheres to the respective architecture, each model was trained for unconditional image generation (no text labels for the images), and each model was trained for 500 epochs. The models naturally have differences in the number of parameters.
- In conclusion, based on the generated image quality, I would rank models from best to worst in the following way: Diffusion, GAN, Transformer and VAE.
- Diffusion has the most correct character shapes and consistent results, but it has lower diversity than GAN and Transformer; GAN gets character shapes mostly correct and has a great diversity in generated images, but some edges in the images are unnaturally sharp (e.g. sometimes hands and legs of the characters are pointy and super thin); Transformer has a worse shape resemblance but it has the greatest creativity and outputs very intricate color patterns; VAE is images are very blurry and uncreative.

## Links for the model:

Notebook on Kaggle: [link](https://www.kaggle.com/code/kyrylodegtiarenko/vae-gan-diffusion-and-autoregression-experiment)

Model weights: [link](https://www.kaggle.com/datasets/kyrylodegtiarenko/vae-gan-diffusion-experiment-model-weights)
