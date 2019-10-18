## Parsing multiple instances of the same class:
It is also possible to create multiple instances of a class from the command line arguments.
To do this, use `add_arguments(parser, multiple=True)` when registering the arguments, and use the `from_args_multiple` function to create the instances.

For example, suppose you had a class `BlockConfig` for each block in a ML model.

```python
@dataclass()
class BlockConfig(ParseableFromCommandLine):
    num_layers: int
    kernel_size: int = 3
    num_filters: int = 64

parser = argparse.ArgumentParser()

BlockConfig.add_arguments(parser, multiple=True)

args = parser.parse_args("--num_layers 15 20 25 --kernel_size 5".split())

# get the settings for all three blocks.
block_configs = BlockConfig.from_args_multiple(args, 3)
print(block_configs)
## >>> prints:
# [
#     BlockConfig(num_layers=15, kernel_size=5, num_filters=64),
#     BlockConfig(num_layers=20, kernel_size=5, num_filters=64),
#     BlockConfig(num_layers=25, kernel_size=5, num_filters=64)
# ]
```
As can be seen in the example above, a value can be specified either for each instance, or a single value for all instances, or none, in which case the default value is used.