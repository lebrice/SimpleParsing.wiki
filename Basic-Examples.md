
## Basic Example: Parsing arguments
Suppose you have the following script "example.py"
```python
from dataclasses import dataclass
from simple_parsing import ArgumentParser

parser = ArgumentParser()

@dataclass()
class Options(ParseableFromCommandLine):
    """ A class which groups related parameters. """
    foo: int # Some required parameter named foo.
    bar: int = 10 # Some parameter named bar
    log_dir: str = "/logs"
    """the logging directory to use. (This is an attribute docstring)"""

@dataclass()
class OtherOptions(ParseableFromCommandLine):
    """Some other options, cleanly separated from the `Options` class
    """
    #This parameter is very different.
    different_param: float = 0.05 # TODO: tune this parameter

parser.add_arguments(Options, "options")
parser.add_arguments(OtherOptions, "other_options")

args = parser.parse_args()

options = args.options
other_options = args.other_options

# Do whatever you want using the Options object here!
# (...)
print(options)
print(other_options)

```