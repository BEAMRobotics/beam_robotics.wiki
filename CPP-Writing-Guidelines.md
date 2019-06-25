## Overview

Generally, we try to stick to the google C++ guide which can be found here:
   * https://google.github.io/styleguide/cppguide.html

### Some Beamer Specific things:

   * All C++ variables are named with lower case, and underscores between words (e.g., variable_name)
   * For **private** member variables, add an extra underscore at the end of the variable (e.g., private_variable_name_)
   * We generally like to access member variables using functions (e.g., GetVariableA(){return A_}). However, you may want to be able to access the member variables for your specific application. For example, point clouds may contain many variables that you often need to access, so in this case you can use public member variables (similar to PCL). For public member variables, do not use an underscore at the end of the variable
   * Functions should be named using uppercase letters for each word (e.g., PerformAction())
   * Header dependencies should be included in the header file (.h/.hpp) of an object only if that header needs those specific includes. This is usually only variable types that are used for function inputs/outputs and member variables. If includes are only needed for implementation, include those only in the source file (.cpp). Order your includes by most high level to low level to avoid hidden dependencies. 
