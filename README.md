# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 



# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"
```
mkdir my-folder
```
<img width="387" height="53" alt="image" src="https://github.com/user-attachments/assets/110ea33c-1fe8-497f-91aa-fce026399d48" />

## COMMAND AND OUTPUT


Create the file Rose.txt
```
type nul > Rose.txt
```
<img width="439" height="55" alt="image" src="https://github.com/user-attachments/assets/5eda86e5-dbe0-419d-a5cb-ad36647f3543" />


## COMMAND AND OUTPUT

Remove the directory "my-folder"
```
rmdir my-folder
```

## COMMAND AND OUTPUT
Create the file hello.txt using echo and redirection
```
echo Hello World > hello.txt
```
<img width="558" height="52" alt="image" src="https://github.com/user-attachments/assets/26b2ff8c-11b5-4043-b795-a1fa106793ea" />


## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt
```
copy hello.txt hello1.txt
```
<img width="497" height="69" alt="image" src="https://github.com/user-attachments/assets/45efd913-682a-4cf8-8ef6-f6f7d1e54303" />


## COMMAND AND OUTPUT

Remove the file hello1.txt
```
del hello1.txt
```
<img width="390" height="49" alt="image" src="https://github.com/user-attachments/assets/51d5cd22-5fec-407e-82e5-b31ecdbadb69" />


## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory
```
dir hello1.txt
```
<img width="438" height="182" alt="image" src="https://github.com/user-attachments/assets/b5735f09-1dd7-4f9d-bd83-c82cf93991a4" />

## COMMAND AND OUTPUT

List out all the associated file extensions 
```
assoc
```
<img width="625" height="880" alt="image" src="https://github.com/user-attachments/assets/78fa46b6-3342-4cba-8cb3-a2ea50cef6c9" />

## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt
```
fc hello.txt Rose.txt
```
<img width="536" height="159" alt="image" src="https://github.com/user-attachments/assets/6f10d02e-a819-4136-804b-318f002b1c84" />

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
## CODE:
```
@echo off
set name=John
echo Hello, %name%
pause
```

## OUTPUT
<img width="494" height="77" alt="image" src="https://github.com/user-attachments/assets/969f16e9-af67-44b9-977b-95cae11ec2e3" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.
## CODE:
```
@echo off
:START
set /p num=Enter a number: 

set /a rem=%num% %% 2

if %rem%==1 (
    echo The number %num% is ODD
) else (
    echo The number %num% is NOT ODD
)

:CHOICE
set /p choice=Do you want to check another number? (Y/N): 

if /I "%choice%"=="Y" goto START
if /I "%choice%"=="N" goto END

echo Invalid choice. Please enter Y or N.
goto CHOICE

:END
echo Thank you!
pause
```


## OUTPUT

<img width="656" height="202" alt="image" src="https://github.com/user-attachments/assets/a63f48ab-8073-4765-98ff-7c38588f19fd" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
## CODE:
```
@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause
```



## OUTPUT
<img width="457" height="165" alt="image" src="https://github.com/user-attachments/assets/08ad1011-504f-4c4d-be73-8d096f131efb" />




Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## CODE:
```
@echo off
if exist sample.txt (
    echo sample.txt exists
) else (
    echo sample.txt does not exist
)
pause
```

## OUTPUT
<img width="422" height="52" alt="image" src="https://github.com/user-attachments/assets/39f72504-0ebe-45e8-bfb8-709394c3cdc9" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.

## CODE:
```
@echo off
:MENU
cls
echo ===== MENU =====
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
echo =================
set /p choice=Enter your choice: 

if "%choice%"=="1" goto HELLO
if "%choice%"=="2" goto CREATE
if "%choice%"=="3" goto EXIT

echo Invalid choice!
pause
goto MENU

:HELLO
echo Hello, World!
pause
goto MENU

:CREATE
echo This is a new file > newfile.txt
echo File created successfully!
pause
goto MENU

:EXIT
echo Goodbye!
pause
exit
```

## OUTPUT1
<img width="410" height="192" alt="image" src="https://github.com/user-attachments/assets/45593693-0583-4abb-9530-6f922ea53524" />

## OUTPUT2
<img width="441" height="203" alt="image" src="https://github.com/user-attachments/assets/286e26f4-bebc-4e5e-9abb-af6fe8480f40" />

## OUTPUT3
<img width="431" height="197" alt="image" src="https://github.com/user-attachments/assets/29f99d44-5dfe-4713-8b15-446e75ebc905" />


# RESULT:
The commands/batch files are executed successfully.

