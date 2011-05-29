# Coding Style

This page provides an overview over the coding policies and associated coding
guidelines of the ISIS source code.

## Coding Policies

 * interface declarations and implementations of classes should be provided in separate files (.h/.c and .hpp/.cpp respectively).
 * all source files start with a comment header which contains at least the following informations:
```c++
/****************************************************************
 *
 * <Copyright information>
 *
 * This program is free software; you can redistribute it and/or
 * modify it under the terms of the GNU General Public License
 * as published by the Free Software Foundation; either version 3
 * of the License, or (at your option) any later version.
 * 
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 * 
 * You should have received a copy of the GNU General Public License
 * along with this program; if not, write to the Free Software
 * Foundation, Inc., 59 Temple Place - Suite 330, Boston, MA  02111-1307, USA.
 * 
 * Author: <first name> <last name>, <email>, <year>
 *
 *****************************************************************/
```

 * The mandatory <copyright information> for programmers from the Max Planck Institute of Human Cognitive and Brain Sciences Leipzig should be the following line:
`Copyright (C) <year> Max Planck Institute for Human Cognitive and Brain Sciences, Leipzig`

## Coding Style

This paragraph describes the default coding style which is used in the source code files of the ISIS project and derived work. It is only meant to serve as a guideline to create your own style. Generally it's a good idea to respect the default style and only add some minor customizations.

* Coding style should be kept the same across the whole code of an ISIS module. An ISIS module can be:
  * a library component
  * a plugin
  * an interface set

* The original author of the code has the right to define the coding style.
* Modelines for the various editors such as Kate, vim, or (x)emacs are greatly encouraged, although not required.
* Developers are expected to adhere to the coding style that is present within the module. This means:
  * stick to the original coding style when making modifications to existing code
  * use the original coding style also when creating new files inside a module
  * add same Kate/Vi modelines to the new files in the module, even if they aren't interpreted by your editor
* The original author can write a section in the module's Mainpage.dox file describing the coding style. A HACKING file can also be used. Possible contents include:
  * the modeline that should be used in the files
  * an example of the coding style
* Lines should be less than 80 characters wide if possible, maximum acceptable width is 100 characters. (Does not apply to generated files.)

If the author does not have strong personal preferences over the coding style (or wants to stick with the default coding style), he/she is advised to pick following kate modeline:
```c++
// kate: show-indent on; set-indent-mode tab; indent-width 4; tab-width 4; replace-tabs off; auto-insert-doxygen on
```

## Artistic Style

To maintain a standardized format in all source files across the project, ISIS developer are strongly encouraged to use helper tools like the [Artistic Style](http://astyle.sourceforge.net) code formatter. A default configuration can be found in source:trunk/design/astylerc. To format a source file one can use astyle the following way:
`astyle --options=/path/to/isis/trunk/design/astylerc sourcefile.cpp`

Astyle will create a backup copy called sourcefile.cpp.orig and then changes the originial sourcefile.cpp according to the rules in astylerc. For propper results use astyle version >=1.24.

An example of the default coding style, configured in astylerc, is presented below:

```c++
namespace Foospace
{

class Bar: public Base
{
public:
    Bar();
    int foo();
private:
    int m_foo;
};

Bar::Bar()
    : Base()
{
}

int Bar::foo()
{
    switch ( x ) {
    case 1:
        break;
    default:
        break;
    }

    if ( isBar ) {
        bar();
        return m_foo + 1;
    } else
        return 0;
}

}
```

So, keep these rules in mind and happy hacking.. :)
