To fix the audio, since some of the files do no want to work nicely with github + Unity you need to:
 - Make sure git lfs is uninstalled by running `git lfs uninstall`
 - Make sure git lfs is not tracking any files by running `git lfs ls-files` and making sure the output is empty.
 - Go to our shared COMP 376 folder on google drive, download the folder called "Audio"
 - Unzip the file, navigate inside it (So that Audio is a folder with audio files) and import it under Assets folder in Unity.