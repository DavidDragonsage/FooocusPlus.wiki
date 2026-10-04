<img width="890" height="645" alt="Features - VAE Profiles" src="https://github.com/user-attachments/assets/43d623f2-abe0-47ec-bd8f-ecb7bc811148" />

# The Variational Autoencoder (VAE)

The generative process for diffusion based models consists of three stages:

## Stage 1
CLIP text encoders that translate the prompts into references for the generative process.

## Stage 2
The diffusion denoising process which develops a random noise source into a coherent latent image using a number of cycles or steps. A tiny VAE Approximator is used to provide provide low resolution previews at the end of each step.

## Stage 3
Once the denoising process is over the latent image is transferred to the VAE for final conversion into a high resolution pixel based image.

All presets specify what VAE to use, even if the entry is simply "Default (model)" which indicates that the VAE is built-in to the model. 
Whether built-in or not, FoooocusPlus enables the user to select an external VAE from the dropdown selector located in the Features section under the VAE Profiles tab. As the finishing step in the generative process, VAE settings are considered to be a creative control.
