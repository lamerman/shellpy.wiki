## Preface - Why do we need shell python?

For many people bash/sh seem to be pretty complicated. An example would be regular expressions, working with json/yaml/xml, named arguments to script parsing and so on. There are many things that are much easier in python to understand and work with.

## Introduction

Shell python has no differences from python except for one. Grave accent symbol (`) does not mean eval, but execution of shell commands. So

    `ls -l`

will execute `ls -l` in shell. You can also skip one ` in the end of line

    `ls -l

and it will also be a correct syntax. It is also possible to write multiline expressions

    `
    echo test > test.txt
    cat test.txt
    `

and long lines:

    `echo This is \
      a very long \
      line

Every shellpy exression returns a Result

    result = `ls -l

It can be either Result or InteractiveResult. Let's start with a simple Result. First you can check returncode of a command

    result = `ls -l
    print result.returncode

You can also get text from stdout or stderr

    result = `ls -l
    result_text = result.stdout
    result_error = result.stderr

You can iterate over lines of result stdout

    result = `ls -l
    for line in result:
        print line.upper()

and so on. 

It also has syntactic sugar for some operations like checking result for zero

    result = `ls -l
    if result:
        print 'Return code for ls -l was 0'

Or getting stdout

    result = `ls -l
    print result

You can find here more details about Result or InteractiveResult.

# Hello World

I assume you already installed shell python as described in readme. Let's create a file `helloworld.spy` with the following content

    p`echo Hello World!

And execute it

    shellpy helloworld.spy

You should see the output `Hello World!`. As you can see shellpy files have extension `.spy` and have to be executed with `shellpy` script from the installation. You've just wrote your first shell python script!

## Integration with python and code reuse

As it was said before shellpython does not differ a lot from ordinary python. You can import python modules and use them as usual

    import os.path
    
    `mkdir /tmp/mydir
    os.path.exists('/tmp/mydir') # True

And you can do the same with shellpython modules. Suppose you have shellpy module `common` as in examples directory. So this is how it looks

    ls common/
    common.spy  __init__.spy

So you have directory `common` and two files inside: `__init__.spy` and `common.spy`. Looks like a python module right? Exactly. The only difference is file extension. For `__init__.spy` and other files it must be `.spy`. Let's look inside `common.spy`

    def common_func():
        return `echo 5

A simple function that returns Result of `echo 5` execution. How is it used how in code? As same as in python

    from common.common import common_func
    
    print('Result of imported function is ' + str(common_func()))

Note that the `common` directory must be in pythonpath to be imported.

### How does import work?

It uses import hooks described in [PEP 0302 -- New Import Hooks](https://www.python.org/dev/peps/pep-0302/). So, whenever importer finds a shellpy module or a file with .spy extension and with the name that you import, it will try to first preprocess it from shellpy to python and then import it using standard python import. Once preprocessed, the file is cached in your system temp directory and the second time it will be just imported directly.