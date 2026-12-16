<img width="555" height="700" alt="Check Performance" src="https://github.com/user-attachments/assets/c738cff4-0310-49f7-8ca1-0428e29b079e" />

# The Check Performance Button

Not to be confused with the Performance Options options that set the number of sampling steps used during image generation, the Check Performance button is located under the Extras tab, just above the [System Information](https://github.com/DavidDragonsage/FooocusPlus/wiki/System-Information) group. 

Check Performance has several functions related to NVIDIA video interface support:

* To determine if the video system ([GPU](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line)) configuration is optimal
* To verify if the video driver fully supports FooocusPlus
* To enable optional GPU reconfiguration after FooocusPlus restart
* To report the speed statistics for the last image and the last generative batch

<img width="700" height="871" alt="Performance Metrics" src="https://github.com/user-attachments/assets/a4dbaa0f-89b0-4333-97a6-e746a6c4a0dd" />

## Performance Metrics

For the purpose of testing, troubleshooting or just curiosity, the Metrics section shown above reports on the speed of the last generation and the last generative batch. First, Preset gives the name of the preset used to make the last batch, Speed indicates how fast the last image was generated, Image Quantity shows how many images were in the batch, Batch Time displays the duration in minutes and seconds for that batch, and lastly, "Batch Throughput" displays the generative batch speed in two standard metrics, seconds per image and images per minute.

You may have quite different results when testing your own video hardware. When testing, I recommend that you generate one image first to ensure that system loading times do not affect the GPU performance results, then run a test batch of five or ten images.

<img width="700" height="772" alt="Experimental Configuration" src="https://github.com/user-attachments/assets/1f9f6813-2907-4f1b-9ca0-1c05310040c6" />

## The Performance Check Report

In the Performance Check image above, the Status line provides a quick summary of the graphics system. In this case the user has a non-Blackwell NVIDIA GPU but has used the [run_FooocusPlus_cu130.bat](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line) file to override the automatic setup. The status is therefore reported as "Experimental Configuration Active".

If the video driver were outdated, the Status line would read "Video Driver Upgrade Recommended", with the details that "Your NVIDIA graphics driver is older than 580.65, the required version. Please upgrade your NVIDIA display driver to version 580.xx or newer to ensure maximum performance and stability."

The Details section elaborates on this configuration. The batch file has made CUDA 13.3 active instead of CUDA 12.8. CUDA, the [Compute Unified Device Architecture](https://en.wikipedia.org/wiki/CUDA), is a computer language that runs in the graphics system. CUDA 13 was designed to provide optimal generative performance with Blackwell 50xx GPUs. FooocusPlus user tests have shown that Blackwell GPUs generate Flux images more than 12% faster using CUDA 13.

But for pre-Blackwell NVIDIA GPUs, testing so far has shown that CUDA 12.8 provides better overall performance. Flux models may run from about 6% to 17% slower with CUDA 13 and SDXL models may operate from 3% faster to 9% slower.

If you click on Reconfigure PyTorch the torch identification file will be removed, allowing FooocusPlus to automatically reconfigure PyTorch and its dependencies.
 
<img width="700" height="530" alt="Upgrade Unlocked" src="https://github.com/user-attachments/assets/27b69950-9b2f-4214-8ad5-e141a3c646f1" />

## Initialize Reconfiguration

In this example, the user chose to Reconfigure Pytorch to restore the recommended CUDA 12.8 configuration. The message above will appear and CUDA 12.8 will be restored at the next startup.

<img width="890" height="482" alt="Torch Installation" src="https://github.com/user-attachments/assets/ac4ac05b-33dc-43c3-9eff-4e6e1ffdabae" />

## Installation of Video Components and Optimal Configuration

As shown above, at FooocusPlus startup the Python console display will declare that "Torch needs to be installed" then PyTorch and six related libraries will be downloaded and installed. All being well the Performance Check box will list the Status as "Optimal", as shown in the final image.

<img width="700" height="560" alt="Optimal Configuration" src="https://github.com/user-attachments/assets/5048534a-85db-4e9f-937c-9b3a3e69771c" />

