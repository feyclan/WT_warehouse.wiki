## How to document using Docstrings

Docstrings are used to add documentation to your code. They should be kept concise enough to be easy to maintain but still be elaborate enough for new users to understand their purpose and how to use the documented object. At a bare minimum, a docstring should be a quick summary of whatever is it you’re describing and should be contained within a single line: Use it as follows:
```
def say_hello(name):
    print(f"Hello {name}, is it me you're looking for?")

say_hello.__doc__ = "A simple function that says hello... Richie style" #explain what your function does
```
Alternatively, you can add the description immediately underneath the function between triple double quotes:
```
def say_hello(name):
    """A simple function that says hello... Richie style"""
    print(f"Hello {name}, is it me you're looking for?")
```

You can then find the documentation using the help function:
```
>>> help(say_hello)
Help on function say_hello in module __main__:

say_hello(name)
    A simple function that says hello... Richie style
```
### How to document classes

Class docstrings should contain the following information:

* A brief summary of its purpose and behavior
* Any public methods, along with a brief description
* Any class properties (attributes)
* Anything related to the [interface](https://realpython.com/python-interface/) for subclassers, if the class is intended to be subclassed

For example:
```
class Animal:
    """
    A class used to represent an Animal

    ...

    Attributes
    ----------
    says_str : str
        a formatted string to print out what the animal says
    name : str
        the name of the animal
    sound : str
        the sound that the animal makes
    num_legs : int
        the number of legs the animal has (default 4)

    Methods
    -------
    says(sound=None)
        Prints the animals name and what sound it makes
    """
```

Class method docstrings should contain the following:

* A brief description of what the method is and what it’s used for
* Any arguments (both required and optional) that are passed including keyword arguments
* Label any arguments that are considered optional or have a default value
* Any side effects that occur when executing the method
* Any exceptions that are raised
* Any restrictions on when the method can be called

For example:

```
    def __init__(self, name, sound, num_legs=4):
        """
        Parameters
        ----------
        name : str
            The name of the animal
        sound : str
            The sound the animal makes
        num_legs : int, optional
            The number of legs the animal (default is 4)
        """

        self.name = name
        self.sound = sound
        self.num_legs = num_legs
```

### How to document scripts
Docstrings for scripts are placed at the top of the file and should be documented well enough for users to be able to have a sufficient understanding of how to use the script. It should be usable for its “usage” message, when the user incorrectly passes in a parameter or uses the -h option.