Now that you have the software, it's time to run your first program! However, we're going to learn a new method to compile a program, other than the `g++ <filename> -o <executablename>` that you've been used to! 

# The Makefile
First things first, open an instance of terminal, and navigate into the `finchtutorial-master` directory, which you are welcome to rename. 
* In case you've forgotten, the bash command to navigate into a directory on your desktop is: `cd ~/Desktop/<foldername>`

There, type `ls` to list all the files in the directory. There, you should see a file called `testFinch.cpp`.
* Try compiling normally by typing in `g++ testFinch.cpp -o testFinch`
* You should notice that you get a compiler error stating that the file `Finch.h` could not be found!

This is because that file is stored in another directory, but don't worry, there is a file in the `finchtutorial-master` folder that is going to make our lives much easier, and it is called the `Makefile`. 
* The Makefile is a mainstay of programming in C++, and is frequently used to manage builds on large projects that have multiple files in order to make compiling much more efficient. 
* If this all seems a little obscure right now, fear not and keep reading!

The Makefile essentially allows us to type the simple command `make` into our terminal window, and handles compiling and finding all the necessary files for us. It's amazingly powerful, and simplifies your life greatly as a programmer!
* Go ahead and try it for yourself! Type `make` into terminal and see the result!
