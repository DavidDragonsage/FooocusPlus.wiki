<img width="890" height="915" alt="Check Performance" src="https://github.com/user-attachments/assets/a3876e15-3ee0-4244-bfe9-2476fafd235e" />

# The NVIDIA Check Performance Button

Not to be confused with the Performance Options options that set the number of sampling steps used during image generation, the Check Performance button is located under the Extras tab, just above the [System Information](https://github.com/DavidDragonsage/FooocusPlus/wiki/System-Information) group. 

Check Performance has several functions related to NVIDIA video interface support:

* To determine if the video system ([GPU](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line)) configuration is optimal
* To verify if the video driver fully supports FooocusPlus
* To enable optional GPU reconfiguration after FooocusPlus restart
* To report the speed statistics for the last generative batch

<img width="700" height="721" alt="Experimental Configuration" src="https://github.com/user-attachments/assets/a07fb201-b1d7-4879-a542-2bb4bea98be1" />

## The Performance Check Report

In the Performance Check image above, the Status line provides a quick summary of the graphics system. In this case the user has a non-Blackwell NVIDIA GPU but has used the [run_FooocusPlus_cu130.bat](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line) file to override the automatic setup. The status is therefore reported as "Experimental Configuration Active".

If the video driver were outdated, the Status line would read "Video Driver Upgrade Recommended", with the details that "Your NVIDIA graphics driver is older than 580.65, the required version. Please upgrade your NVIDIA display driver to version 580.xx or newer to ensure maximum performance and stability."

The Details section elaborates on this configuration. The batch file has made CUDA 13.3 active instead of CUDA 12.8. CUDA, the [Compute Unified Device Architecture](https://en.wikipedia.org/wiki/CUDA), is a computer language that runs in the graphics system. CUDA 13 was designed to provide optimal generative performance with Blackwell 50xx GPUs. Testing so far has shown that CUDA 12.8 provides better overall performance when pre-Blackwell NVIDIA GPUs are used. As noted in the Details section, while Flux models may run about 6.3% slower with CUDA 13 but SDXL models may operate 2.6% faster.

You may find different results when testing your own video hardware, and if so please contact the FooocusPlus team to let us know. When testing, I recommend that you generate one image first to ensure that system loading times do not affect the GPU performance results, then run a test batch of about ten images.

<img width="700" height="850" alt="Performance Metrics" src="https://github.com/user-attachments/assets/120b8145-fbc1-48f8-93b4-f44eae212741" />

## Performance Metrics

For the purpose of testing, troubleshooting or just curiosity, the section shown above reports on the speed of the last generative batch. The Generation Time displays the duration in minutes and seconds for the last batch, and Image Quantity shows how many images were in the batch. Lastly, "Throughput" displays the generative speed in two standard metrics, images per minute and seconds per image.
 
<img width="700" height="350" alt="Upgrade Unlocked" src="https://github.com/user-attachments/assets/c91e7fa4-6ff6-4750-a743-c8c87b0c08ab" />

## Initialize Reconfiguration

In this case, if you choose to restore the recommended CUDA 12.8 configuration, press OK. The message above will appear and CUDA 12.8 will be restored at the next startup.

<img width="865" height="519" alt="Torch Installation" src="https://github.com/user-attachments/assets/34e00464-e54e-495f-ac77-dc63e3a54e85" />

## Installation of Video Components and Optimal Configuration

As shown above, at FooocusPlus startup the Python console display will declare that "Torch needs to be installed" then PyTorch and six related libraries will be downloaded and installed. All being well the Performance Check box will list the Status as "Optimal", as shown in the final image.

<img width="700" height="481" alt="Optimal Configuration" src="https://github.com/user-attachments/assets/1822cf18-f949-45b3-b92e-188df197e5ec" />

