## Welcome to the AnnotateMammo wiki!

AnnotateMammo is an application for annotating location of lesions on mammographic images and also recording radiologists’ opinion on image quality, presence of the lesion on prior images, and selecting appropriate cancer type. 

Developed by Ziba Gandomkar (ziba.gandomkar@sydney.edu.au) in the Medical Imaging Sciences discipline at the University of Sydney. Please report any issues to this email address. Please find more information about my research in this area in [Google Scholar](https://scholar.google.com.au/citations?user=-v5GiB4AAAAJ&hl=en) and 
[Researchgate](https://www.researchgate.net/profile/Ziba_Gandomkar2).

### Instruction to use the application:

1- Please download the exe file from [release page](https://github.com/ZibaGandomkar/AnnotateMammo/releases) and run the exe file. Please note your system's virus protection may ask you to confirm that you trust the source. Please say yes to proceed.
 
A window like this will be appeared:

![](https://user-images.githubusercontent.com/37933707/59546666-3682d400-8f75-11e9-94c2-8916402aab7c.png)

After a few second, you’ll be asked to select a folder.

![](https://user-images.githubusercontent.com/37933707/59546667-3682d400-8f75-11e9-8499-ff07e7ab21bd.png)

2- Select the folder, where .png images are stored (sample data I’ve drop boxed to you; i.e. Test_Cases folder). All png files will be shown. I’ll send you images in batches (folders) with each batch containing 100  images.  
 
![](https://user-images.githubusercontent.com/37933707/59546668-3682d400-8f75-11e9-8339-162abd91a8dc.png)

By clicking on Annotation button, you can select the location of cancer:

![](https://user-images.githubusercontent.com/37933707/59546669-371b6a80-8f75-11e9-8817-74a16b15e112.png)

3- After annotating, click on “Done”. For each case, annotate button should be pressed for starting annotating. You can annotate multiple areas within an image. A rectangular area around the cancer can be drawn. 

![](https://user-images.githubusercontent.com/37933707/59546670-37b40100-8f75-11e9-81bf-af6bb228f3a4.png)

4- Also, please select appropriate answers for other items:

![](https://user-images.githubusercontent.com/37933707/59546659-34b91080-8f75-11e9-9f26-dbf4860e897a.png)

5- You may select multiple types:

![](https://user-images.githubusercontent.com/37933707/59546660-3551a700-8f75-11e9-872e-87aac3ed3ce2.png)

6- Then, please press Next to go to the next case. After clicking Next or Previous, the app will save all annotations/selections in a folder called “Data”, which will be created automatically by the app in the folder, which contains images. 

![](https://user-images.githubusercontent.com/37933707/59546661-3551a700-8f75-11e9-9829-021c16dfea57.png)
 
7- You can do each batch (i.e. folder) in multiple sessions. To do so, you can simply close the app. Later, you can restart the app and select the last case, you’ve previously assessed from the left side list by double clicking on the file:

![](https://user-images.githubusercontent.com/37933707/59546662-3551a700-8f75-11e9-8ae7-459d88f96cf9.png)

To find the name of the last file, you may check the Data folder (this folder will be created automatically by the app in the folder, which contains the png images):

![](https://user-images.githubusercontent.com/37933707/59546663-35ea3d80-8f75-11e9-980b-7344b857474a.png)
 
And find how many cases were previously assessed:

![](https://user-images.githubusercontent.com/37933707/59546664-35ea3d80-8f75-11e9-89d4-bf2dbe070497.png)

In the above case, we should start from “12.png” as we have the pickle files (stored data files) for the first four cases.

![](https://user-images.githubusercontent.com/37933707/59546665-35ea3d80-8f75-11e9-8951-1c2623831b72.png)






