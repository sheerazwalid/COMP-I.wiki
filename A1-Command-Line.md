## Learning Objectives of this Assignment

* Learn how to work from the Linux command line.
* Learn a simple approach to compile and run console programs written in C++.

## Background

When keyboards and monitors were first used in the early days of computers, all interaction with the computer was done by typing in characters and reading text displayed on the screen.  There were no mice and no graphics other than characters were displayed in the screen.  You can still interact with computers in this way; it is done using a program called a console or a terminal window.  It turns out that this old style interface is very useful and frequently used to this day by programmers and system administrators.  This is especially true for Linux systems, which are the predominate operating system for distributed computing resources on the Internet.  For this reason, in this course we will learn how to use the command line interface.

## Preparation

You will submit your assignments using a [Cloud9](https://c9.io/) workspace.  Your instructor will use your email to send you an invitation to join the _csusb_ team on Cloud9.  When you receive this email, follow the link to create a free [Cloud9](http://c9.io/) account.  Then do the following.

* Create a new workspace within the csusb team with these options:
   * Workspace name: cse201
   * Template: Blank
   * Access: Public
* Open the new workspace you created
* Click _Share_ in the top right corner.
* Under the _Invite People_ box, invite your TA with _RW_ access.  Their Cloud9 id can be found in the course syllabus.

## Learn the Command Line Interface (20 points)

At a minimum, you should learn the following UNIX commands for this course.  Questions on these will appear on the exams.  There are many other important UNIX commands but questions on them will not appear in any exam in this course.

command |        description       |  example
--------|--------------------------|---------------------------
pwd     | print working directory  | pwd
cd      | change directory         | cd basics
cp      | copy file or directory   | cp ex2.cpp ex3.cpp
mv      | move file or directory   | mv hello.cpp bye.cpp
rm      | remove file or directory | rm a.out
mkdir   | make directory           | mkdir basics
rmdir   | remove directory         | rmdir basics

You also need to know how to use the following special symbols:

symbol |       meaning     | example
-------|-------------------|---------------
   .   | current directory | ./a.out
  ..   | parent directory  | cd ..
   ~   | home directory    | rm ~/a.out

For this assignment, you should complete the interactive [Codecademy command line tutorial](https://www.codecademy.com/en/courses/learn-the-command-line). You will need to create a free account with Codecademy for this purpose.  The tutorial covers topics that will not appear on quizzes or exams; see the description above and the list of example quiz questions to understand what type of problems you are expected to solve from memory in this course.

__command completion__

One helpful feature of the terminal window is called _command completion_. If you press tab in the command line, the system will try to complete what you are typing by looking for a matching filename.

__command history__

Another helpful feature is called _command history_. This feature allows you to access a record of commands that you previously entered. Use the up and down arrow keys to scroll through the command history. Press enter at any previously entered command to run it again.

### Experience Working with C++ (10 points)

This section explains how to write, compile and run a simple C++ console program in your remote Cloud9 workspace. The program is called a _hello program_ because when it runs, it prints _hello_.

Create a file named _hello.cpp_ in your Cloud9 workspace and fill it with the following contents.

~~~
#include <iostream>

using namespace std;

int main(int argc, char * args[]) {
    cout << "hello\n";
    return 0;
}
~~~

From a Cloud9 terminal window, run the following command to compile _hello.cpp_.

~~~
c++ hello.cpp
~~~

The above command generates an executable file named _a.out_. To run this file, issue the following from the command line.

~~~
./a.out
~~~

Modify the source code in _hello.cpp_ so that it displays _Hello, Alice._ Test that your changes produce an executable file that runs as expected.

## Submit Your Work

To complete this lab, send an email to the teaching assistant that includes: your full name, a link to your Codecademy profile, and the URL of your Cloud9 cse201 workspace and CC the instructor in the email.  You can find these email addresses in the course syllabus. The subject line of your email should be __201 Assignment: Command Line__.

For full credit on this assignment, your Codecademy profile should list _Learn the Command Line_ as a completed skill and the hello program in your Cloud9 workspace should compile and run.

__Submission Notes__

Include your full name in the body of your email.

To get the Codecademy profile link do the following.

1. Log in to Codecademy.
2. Move the mouse towards the upper-right hand corner of the screen. You should see a colorful, pixel icon that you can click on.
3. It should contain options to "View Profile" or Logout. Click on "View Profile".
4. After you are on your profile, copy the URL on top of the browser screen.

To get your Cloud9 cse201 workspace link, do the following.

After logging into Cloud9, open your cse201 workspace by clicking the Green _Open_ button.  Then copy the URL on top of the browser screen. It should look like the following: `https://ide.c9.io/[cloud9_id]/cse201`, where `[cloud9_id]` is represented as the username you chose when you made the account.

## Example quiz questions

1) What is the Unix command to display your current working directory?

2) Show the Unix command to change the current directory to a folder named _sam_ located in
your home directory.  Make no assumptions about your current location in the file system.

3) Suppose that you have a file named main.cpp that is in a folder in your home directory.
Suppose that this folder is your current directory. Show the Unix command to copy main.cpp to
your home directory.

4) Show the Unix command to list the contents of a folder in your home directory named _lab1_.

5) Suppose your home directory contains a folder named _temp_, and in this folder there is a file named _a.out_. Show the Unix command to delete (remove) the file _a.out_ in the _temp_ folder.  Make no assumptions about your current directory.

6) Show the Unix command to list the contents of the parent folder of your current directory (i.e. the directory that contains your current directory).

7) Suppose that you have a file named _main.cpp_ in your current directory.  Show the Unix command to create a copy of this file named _test.cpp_.  The copy should go into your current directory.

8) Show the Unix command to move a file named _main.cpp_ from your home directory to a folder named _lab1_. Assume the _lab1_ folder is in your home directory.  Make no assumptions about your current directory.

9) Suppose your home directory contains a folder named sam, and in this folder there is a file named hello.cpp. Show the Unix command to move hello.cpp into the home directory.  Make no assumptions about your current directory.

10) Suppose that file a.out is in the parent directory of your current directory.  Show the Unix command to delete (remove) this file.

11) Suppose that you have a file named main.cpp in your home directory.  Show the Unix command to create a copy of this file named test.cpp.  The copy should go into your current directory.  Make no assumptions about the location of your current directory.

12) Suppose there is a folder named lab01 in your parent directory.  Show the Unix command to create a folder named test within the lab01 folder.  Make no assumptions about your current directory.

<!--
## Answers to example quiz questions

1) pwd

2) cd ~/sam 

3) cp main.cpp ~

4) ls ~/lab1

5) rm ~/temp/a.out

6) ls ..

7) cp main.cpp test.cpp

8) mv ~/main.cpp ~/lab1

9) mv ~/sam/hello.cpp ~

10) rm ../a.out

11) cp ~/main.cpp test.cpp

12) mkdir ../lab01/test
-->
