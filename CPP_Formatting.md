## Overview

Generally, we try to stick to the google C++ guide which can be found here:
   * https://google.github.io/styleguide/cppguide.html

### Some Beamer Specific things:

   * All C++ variables are named with lower case, and underscores between words (e.g., variable_name)
   * For **private** member variables, add an extra underscore at the end of the variable (e.g., private_variable_name_)
   * We generally like to access member variables using functions (e.g., GetVariableA(){return A_}). However, you may want to be able to access the member variables for your specific application. For example, point clouds may contain many variables that you often need to access, so in this case you can use public member variables (similar to PCL). For public member variables, do not use an underscore at the end of the variable
   * Functions should be named using uppercase letters for each word (e.g., PerformAction())
   * Header dependencies should be included in the header (.h/.hpp) file of an object only, not in the source (.cpp) file. The source file should only have the include specific to its own header.
