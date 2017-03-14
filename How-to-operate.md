
## 1.	 Required Installation
In order to use this product, the most recent version of the Java runtime environment is required as well as the command line version of pdftk must be installed on your system. The link: https://www.pdflabs.com/tools/pdftk-server/ has downloads for each operating system with the exception of Debian based Linux operating systems. However that can be fixed by going to the command line and running: sudo apt-get install pdftk
After installing the program onto your computer do a reboot of your machine. Once the reboot finishes, PDFtk-lite will be able to run on your machine. If you do not do a reboot, the application will open but no pdfs will be created.

## 2.	 Using the product
### 2.1	Concatenate Two PDFs
Selecting the Add PDF button will allow you to choose pdfs to manipulate. Pdfs can be selected individually or in large groups within the file browser.  

Implementation of the FileChooser Java class will bring up the operating system’s default file browser and allow you to select the files you would like to operate on.
 
After selecting the pdfs, they will appear in a list in the top right. The items in the list can be selected for additional customization that I will discuss later. 
 
After, you must select what you want the output to look like. In this case, we want to join two pdfs so we select the ‘Join’ option. 
 
Once the option is selected you can select where you would like to save the pdf, once selected the application will create your pdf according to your preferences. 
 
The application will then tell you if there were any errors in creating your new pdf. If there are any errors the errors will be taken directly from system.err. However, depending on the type of tasks you select, you may find that the error message may not be helpful as multiple pdftk operations are done in certain cases and the specific error may not have taken place when executing the specific command. The default join however uses only one command.
 

### 2.2	Burst One or Multiple PDFs
 
When bursting one or more pdfs follow the same steps for selecting pdfs as in ‘Concatenate Two PDFs.’ From now on, these steps will be assumed. The ‘Burst’ command in pdftk causes the pdf to be split into individual pages. In pdftk server, the examples suggest that only one pdf can be split into its separate pates at a time, however this application allows you to burst multiple pdfs at one time. This is done by creating a pipeline of pdftk commands. It first joins all of the pdfs into a single document that is given a temporary name, that temporary file is then run through with the burst command. After processing your input the application will clean up and delete any temporary pdfs it created in the pipeline.

### 2.3	Using the Shuffle Option
 
Shuffling in pdftk works very similar to ‘Join’ except that it takes one page at a time from each pdf selected, joining them together in a ‘shuffled’ manner. For example, the resulting pdf from shuffling the two pdfs would be: Page 1, page 1-first.pdf; Page 2, page 1-second.pdf; Page 3, page 2-first.pdf; Page 4, page 2-second.pdf; continue until completion. This gives functionality for something that would be very hard to accomplish with standard ‘Join’ and ‘Burst’ commands. More on this can be found on www.pdflabs.com . 

### 2.4	Adding Tasks to a PDF
The term ‘Task’ is used in this application for commands given that deal with pages in a pdf. Select the pdf you would like to work on from the list of active pdfs 
 
### 2.4.1	Accepting Valid Input
This application uses the same input syntax as the syntax used in pdftk. If the application detects input that is invalid, a response will appear telling the user that there is an issue with the previous input. 
Some examples of valid input include: 1-2, 1-end, 1-19odd, 5-27even, end-1, even, odd, end. What this means is that a certain number range of pages is specified and can then be modified  with additional arguments such as selecting even or odd pages from the range: <start_page>-<end_page><optional_arguments>. However, selecting even or odd by itself will only take even or odd pages from the entire document.

###2.4.2	Select Rotation
 
Selecting one of the options on the side for rotation will allow the range that is selected to be rotated by that amount in degrees. The default is set as no rotation. As long as the input is valid, there will be no issues with rotating.

### 2.5	Removing PDFs
A pdf can be removed easily by selecting the pdf in question from the list of active pdfs, this will bring up the “Specify Tasks” popup. Selecting the button “Remove PDF” will remove the pdf and all associated tasks.
 
All pdfs can be removed from the main window by selecting the “Clear List” command. This will remove all tasks and all pdfs.
 
### 2.6	Add Watermarks/Stamps
Adding a watermark or stamp is fairly easy with this application. The first step is to select the tab indicated.
  
That tab will display the interface for adding a watermark or stamp.
 
From here, a pdf file can be added for the stamp or watermark. Unfortunately, pdftk does not allow for non-pdfs to be used for stamps, that functionality is included in one of their proprietary products. However, this will allow you more customizability in stamping your pages. For instance, if you have a stamp/watermark pdf that is 5 pages, those images will appear on the first 5 pages of your new pdf and then repeat for the rest in a set of 5 for the rest of the pages. Note, watermarks and stamps are mutually exclusive, and if a watermark is selected and a stamp is added, the watermark will be removed immediately.

### 2.7	Encrypt PDF
In order to add a password to your PDF, select the tab “Add Password.”
 
Once you select the tab the interface for adding a password will appear.
 
Attach a password to the pdf by filling in both fields and pressing “Set” to save a local password. If another password is set, the previous one will be overridden. The owner password is used for managing all permissions on a pdf and will be required to decrypt any previously encrypted file. The user password is what lets an outside user open and read the pdf. Note that the two passwords are not allowed to be the same. Selecting the option “Allow Printing” will allow users who are reading the pdf to print the pages. Removing the locally saved password can be done by selecting the “Clear Password” command on the “Select Pages/PDFs” tab.

### 2.8	Decrypt Single PDF
 
Encrypted files in PDFtk-lite can only be decrypted one at a time. The interface is opened by selecting the “Decrypt” tab at the top of the application. Selecting the file locations work exactly the same way as the rest of the application. After the file and the output are selected, you will need the owner password for the pdf. If the owner password is correct, a new pdf containing all of the information as the original file will be created, this time without a password lock.
