Welcome to the puppet_script Contribution wiki!

## For people who knows how to know git

* Create a fork of git repository
* View **Common Guide** below to add your command
* Create a pull request to the **puppet_script:dev** which says that you are making changes to the dev branch and not to the master branch

## For people who don't know git

* Go to the Issues tab by clicking - [issue link](https://github.com/codekidX/puppet_script/issues)
* Add **issue title** with your package name which will avoid duplicates if any
* In your **issue message** these two things are very important:
    * command that you used to install the package
    * if you did install a package with more than two commands please order it properly
    * **MOST IMPORTANT** - mark it as **Enhancement** as the tag which is located at the right.



---------------------

### Common Guide

* First step is to edit the **puppet-apt-list.sh** (if you are on Debian based distro i.e: if you use apt-get command to install packages) file with your following command:

Example:

`
echo " 11. Install MY_PACKAGE"
`

* Now integrate the option by adding command int the **puppet.cl** file for:

Example:

`
'a11' : 'sudo apt-get YOUR_PACKAGE'
`

here **'a11'** is the key that the script will search for, please note that the number **11** is the 11th option in the puppet-apt-list.


## Why a before the number ?

These prefixes differentiate packages for the puppet_script algorithm so that no cluttering of commands occur.

Here, 

* **a** - denoting that it is an apt package
* **p** - denoting that it is a pacman package



