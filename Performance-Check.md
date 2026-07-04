<img width="890" height="953" alt="Check Performance" src="https://github.com/user-attachments/assets/a22c3002-dd28-4a9a-b6f9-526ad91772a2" />

# The NVIDIA Check Performance Button

Not to be confused with the Performance Options options that set the number of sampling steps used during image generation, the Check Performance button is located under the Extras tab, just above the [System Information](https://github.com/DavidDragonsage/FooocusPlus/wiki/System-Information) group. 

Check Performance has several functions related to NVIDIA video interface support:

* To determine if the video system ([GPU](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line)) configuration is optimal
* To verify if the video driver fully supports FooocusPlus
* To enable optional GPU reconfiguration after FooocusPlus restart
* To report the speed statistics for the last generative batch

<img width="700" height="606" alt="Performance Metrics" src="https://github.com/user-attachments/assets/adf929c3-e8a1-4f77-b3c7-c8be870d6ec5" />

## Performance Metrics

For the purpose of testing, troubleshooting or just curiosity, the Metrics section shown above reports on the speed of the last generative batch. The Generation Time displays the duration in minutes and seconds for the last batch, and Image Quantity shows how many images were in the batch. Lastly, "Throughput" displays the generative speed in two standard metrics, images per minute and seconds per image.

You may have quite different results when testing your own video hardware. When testing, I recommend that you generate one image first to ensure that system loading times do not affect the GPU performance results, then run a test batch of about ten images.

<img width="700" height="716" alt="Experimental Configuration" src="https://github.com/user-attachments/assets/057d8e02-0867-4185-a711-38b2a9c77603" />

## The Performance Check Report

In the Performance Check image above, the Status line provides a quick summary of the graphics system. In this case the user has a non-Blackwell NVIDIA GPU but has used the [run_FooocusPlus_cu130.bat](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line) file to override the automatic setup. The status is therefore reported as "Experimental Configuration Active".

If the video driver were outdated, the Status line would read "Video Driver Upgrade Recommended", with the details that "Your NVIDIA graphics driver is older than 580.65, the required version. Please upgrade your NVIDIA display driver to version 580.xx or newer to ensure maximum performance and stability."

The Details section elaborates on this configuration. The batch file has made CUDA 13.3 active instead of CUDA 12.8. CUDA, the [Compute Unified Device Architecture](https://en.wikipedia.org/wiki/CUDA), is a computer language that runs in the graphics system. CUDA 13 was designed to provide optimal generative performance with Blackwell 50xx GPUs. FooocusPlus user tests have shown that Blackwell GPUs generate Flux images more than 12% faster using CUDA 13.

But for pre-Blackwell NVIDIA GPUs, testing so far has shown that CUDA 12.8 provides better overall performance. Flux models may run from about 6% to 17% slower with CUDA 13 and SDXL models may operate from 3% faster to 9% slower.

If you click on Reconfigure PyTorch the torch identification file will be removed, allowing FooocusPlus to automatically reconfigure PyTorch and its dependencies.
 
<img width="700" height="530" alt="Upgrade Unlocked" src="https://github.com/user-attachments/assets/27b69950-9b2f-4214-8ad5-e141a3c646f1" />

## Initialize Reconfiguration

In this example, the user chose to Reconfigure Pytorch to restore the recommended CUDA 12.8 configuration. The message above will appear and CUDA 12.8 will be restored at the next startup.

<img width="865" height="519" alt="Torch Installation" src="https://github.com/user-attachments/assets/ce05921d-b412-4367-b22f-337cc0519b14" />

## Installation of Video Components and Optimal Configuration

As shown above, at FooocusPlus startup the Python console display will declare that "Torch needs to be installed" then PyTorch and six related libraries will be downloaded and installed. All being well the Performance Check box will list the Status as "Optimal", as shown in the final image.

<img width="700" height="495" alt="Optimal Configuration" src="https://github.com/user-attachments/assets/e4a598ee-a841-4947-8517-b2654a7277fc" />
