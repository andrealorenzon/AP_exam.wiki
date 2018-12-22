Doxygen is being used. The file readme.md is redirected to the index.html page built by Doxygen.

Document the code with comments:

    /**
     * ... text ...
     */

If you write a file or class, include this header: 

    /**
     * @file doxygen_c.h
     * @author My Self
     * @date 9 Sep 2012
     * @brief brief description here.
     *
     * Here typically goes a more extensive explanation of what the header
     * defines. Doxygens tags are words preceeded by either a backslash @\
     * or by an at symbol @@.
     * @see http://www.stack.nl/~dimitri/doxygen/docblocks.html
     * @see http://www.stack.nl/~dimitri/doxygen/commands.html
     */

For additional syntax: http://www.doxygen.nl/manual/docblocks.html