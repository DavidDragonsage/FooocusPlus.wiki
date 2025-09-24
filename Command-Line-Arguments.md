<img width="920" height="231" alt="Startup Batch File - Flux1Krea8" src="https://github.com/user-attachments/assets/d9c8ae93-bea4-41b1-9580-878d2020521a" />

# Startup Batch Files

FooocusPlus has two methods of adjusting the startup configuration, config.txt and command line arguments. The [GPU‐Type, Torch & the Command Line](https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line#command-line-arguments) https://github.com/DavidDragonsage/FooocusPlus/wiki/GPU%E2%80%90Type,-Torch-&-the-Command-Line#command-line-arguments Wiki article discusses the basics of command line arguments in FooocusPlus startup batch files.

The FooocusPlus/UserDir/batch_startups directory has a collection of these startup files, including those for several languages, custom presets (as shown in the attachment above) and technical configurations. As listed below, there are many more options available. The majority of them are used rarely, if ever, so only the most popular are explained.

* --hf-mirror - an alternate location for Hugging Face downloads, for use in East Asia. Set to https://hf-mirror.com/ to activate.
* --output-path - the storage location for generated images. This can also be set with the config.txt "path_outputs" option.
* --temp-path - the location for temporary files. Also set by config.txt "temp_path". Command line arguments always take priority.
* --cache-path - the storage location for the Gradio cache.



* --in-browser - these two browser related arguments determine whether FooocusPlus will use a user interface
* --disable-in-browser - either or both of these arguments may be removed in the future

