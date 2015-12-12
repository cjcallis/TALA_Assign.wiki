
**APPLICATION DESCRIPTION**

This is a python program designed to assist and automate TA and LA assignment for the UD Computer Science Department. It factors in student schedule and their eligibility to become a TA or LA for a course.

  

**SYSTEM REQUIREMENTS**

- Python 
    - The program has been programmed and tested in Python 3.4. 

- Linux 
    - We cannot suggest using Linux since we have never tested this program in the Linux environment. 

- Mac (OS X) 
    - Do not attempt to run the program until you have the VirtualBox running. Ensure that you have terminated the program (TA_assign_v2.exe) before exiting VirtualBox, otherwise you may encounter an issue where the program runs even after the VirtualBox process has been terminated.  
    - If you have Windows installed on your Mac whether by partitioning the drive or using Parallels, you should not encounter any bugs.  
    - Note that an executable file cannot run on a Mac without using one of the above methods.  

- Windows 
    - This is the preferred and ideal environment to run the program in. 

  

**INPUT DATA REQUIREMENTS**

- For the text file containing courses to which TAs are to be assigned: 
    - Each course should start with its course ID, e.g. “CISC474010” (without quotation mark). 
    - In each course, it must contain the capacity information, e.g. “18 OF 30”. Otherwise the program will parse this course as being cancelled. 
    - Monday to Friday are denoted by ‘M, T, W, R, F’ respectively. 

- For the text files containing the schedule of TA candidates: 
    - Each student should start with his/her name and ID number. The ID number should be enclosed by parenthesis. For example, “William Gates (314159265)”. These two should be within a single line. 
    - The information of each course he/she will take should start with the course ID, e.g. “MATH243010”. Basically, this is the format you will get when you copy his/her schedule from the website. 
    - Monday to Friday are denoted by ‘M, T, W, R, F’ respectively. 

- For the text file containing the background information of TA candidates: 
    - The first line for each student should start with his/her ID number, without parenthesis, followed by his/her name and his/her language skill. 
    - The language skill of a foreign student is denoted by: (I), (II), (III), (IV), (V), (), from best to worst. The empty parenthesis denotes that the student do not have any score of language skill. If no parenthesis is present in the first line, the program will consider the student as a native speaker. For example, the first line is 971528516 Mayert, Blain (I) 
    - The second line should contain his/her grades of the courses he/she has taken. Different courses are separated by commas. For each course, course number and the corresponding grade are separated by space. The course number is a three-digit number, and should be placed before its grade. An example of the grades line is 621 B+, 440 C+, 475 A, 615 A-, 637 A, 414 A, 451 C, 614 A- 
    - The grades can span multiple lines. Each line should start with the course number. 
    - The next single line right after the grades should contain all the programming languages he/she is familiar with. Different languages are separated by commas. 
    - The programming languages should be within a single line. If he/she cannot program in any language, fill this line by ‘None’. 
    - The remaining arbitrary many lines contain the additional information of this student. The only requirement is that each line of this additional information should not start with a number which is more than 7 digits. 

  

**INSTRUCTIONS**

1. Ensure the main program folder contains 3 folders labelled Courses, Student_Info, and Results. 
    1. Remove old files from previous semesters from each of these folders before starting the application. You may find it easier to update the course file containing criteria rather than deleting it.  

2. Prepare a text (.txt) file each for the schedule of the undergraduate students who took CISC106, the schedule of the undergraduate students who took CISC108, the schedule of the graduate students, the background information of those graduate students, the information of the courses to which TAs need to be assigned. Reference INPUT REQUIREMENTS to prevent errors in the program. 
3. To run the program, you should be cognizant of the potential issues you may encounter depending on which operating system you use. Double check SYSTEM REQUIREMENTS before continuing. 
    1. Once you have ensured your system is properly prepared, make sure you have your prepared .txt files on hand or at least know where you saved them on your computer in order to save time. 
    2. Double click on a file called TA_assign_v2.exe in order to start the program. 
    3. First the program will require you to select the .txt file containing courses that require a TA or LA assignment. Once selected, the program will acknowledge how many classes have been scanned from the document. 
    4. Next you will reach the main screen, where you will have three options: Undergraduate 106 TAs/LAs, Undergraduate 108 TAs/LAs, and Graduate TAs/LAs  
        1. Assign Undergraduate 106 
            1. You’ll be prompted to save the generated potential assignments to a .txt file. It is highly suggested that for the sake of organization, you save these files in the Results Folder in your program folder and name the files something easily recognizable for later usage. 
            2. You can pull up the newly generated .txt file to view the results. Use student search, as described below, to look up the student IDs to review the student’s credentials. 

        2. Assign Undergraduate 108  
            1. Upload a text file which contains the schedule of undergraduate who have taken CISC108 and save it. 
            2. Save the result in a text file. 
            3. You can also search each student’s information using “Student Search” Button 

        3. Assign Graduate TAs 
            1. Upload the text file which contains the schedule of graduate students. 
            2. Upload the text file which contains the background information of graduate students. 
            3. Save the result. 

        4. Student Search 
            1. Copy the student ID number from the generated assignment file (using Ctrl + C if using a Windows PC and Command + C if using a Mac). 
            2. Paste it into the Student Search (using Ctrl + V if using a Windows PC and Command + V if using a Mac). Hit the Search button or Enter key. 
            3. You can repeat the same steps to view another student’s information and compare their background information side by side.