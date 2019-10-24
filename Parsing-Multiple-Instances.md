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

parser = simple_parsing.ArgumentParser()

num_layers = 3
for i in range(num_layers):
    parser.add_arguments(BlockConfig, dest=f"block_{i}")

args = parser.parse_args("--num_layers 15 20 25 --kernel_size 5".split())

# get the settings for all three blocks.
block_0 = args.block_0
block_1 = args.block_1
block_2 = args.block_2
print([block_0, block_1, block_2], sep="\n")
## 
# BlockConfig(num_layers=15, kernel_size=5, num_filters=64)
# BlockConfig(num_layers=20, kernel_size=5, num_filters=64)
# BlockConfig(num_layers=25, kernel_size=5, num_filters=64)
```
As can be seen in the example above, a value can be specified either for each instance, or a single value for all instances, or none, in which case the default value is used.


## Parsing Multiple Instances With List Attributes:
Suppose you have the following dataclass with a List attribute:
```python
@dataclass()
class CNNStack(ParseableFromCommandLine):
    name: str = "stack"
    num_layers: int = 3
    kernel_sizes: List[int] = field(default_factory=lambda: [7, 5, 5])
    num_filters: List[int] = field(default_factory=lambda: [32,64,64])
```
Parsing a single instance of this class can be done like so, using the usual command-line list syntax:
```python
parser = argparse.ArgumentParser()

CNNStack.add_arguments(parser)

args = parser.parse_args()

cnn_stack = CNNStack.from_args(args)
print(cnn_stack)
```
```console
$ python examples/list_example.py --name stack_1 --num_filters 16 32 32
CNNStack(name='stack_1', num_layers=3, kernel_sizes=[7, 5, 5], num_filters=[16, 32, 32])
```

In order to parse more than one of these instances, however, you simply have to use quotes to divide up each individual list:
```console
$ python examples/list_example.py --name stack_1 stack_2 --num_filters '16 32 32' '32 64 64' --kernel_sizes 5
[
    CNNStack(name='stack_1', num_layers=3, kernel_sizes=[5], num_filters=[16, 32, 32]),
    CNNStack(name='stack_2', num_layers=3, kernel_sizes=[5], num_filters=[32, 64, 64])
]
```






