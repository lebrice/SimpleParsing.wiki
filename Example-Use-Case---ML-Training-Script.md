## Use-Case Example: ML Scripts <a name="ml-example"></a>
Let's look at a great use-case for `simple-parsing`: ugly ML code:
### Before:
```python
import argparse

parser = argparse.ArgumentParser()

# hyperparameters
parser.add_argument("--batch_size", type=int, default=32)
parser.add_argument("--learning_rate", type=float, default=0.05)
parser.add_argument("--momentum", type=float, default=0.01)
# (... other hyperparameters here)

# args for training config
parser.add_argument("--data_dir", type=str, default="/data")
parser.add_argument("--log_dir", type=str, default="/logs")
parser.add_argument("--checkpoint_dir", type=str, default="checkpoints")

# configure some other options:
parser.add_argument("--eval_dir", type=str, default="/eval_data")

# other args:
parser.add_argument(...)
parser.add_argument(...)
# (...)
parser.add_argument(...)
parser.add_argument(...)

args = parser.parse_args()

batch_size = args.batch_size
learning_rate = args.learning_rate
momentum = args.momentum
# (...) dereference all the variables here, without any typing
data_dir = args.data_dir
log_dir = args.log_dir
checkpoint_dir = args.checkpoint_dir
eval_dir = args.eval_dir

# What if we needed to change the name of an argument? 
# What if we wanted to add a new hyperparameter?
```
### After:
```python
import simple_parsing

# create a parser, 
parser = simple_parsing.ArgumentParser()

@dataclass()
class MyModelHyperParameters():
    """Hyperparameters of MyModel"""
    # Batch size (per-GPU)
    batch_size: int = 32
    # Learning rate of the Adam optimizer.
    learning_rate: float = 0.05
    # Momentum of the optimizer.
    momentum: float = 0.01

@dataclass()
class TrainingConfig():
    """Training configuration settings"""
    data_dir: str = "/data"
    log_dir: str = "/logs"
    checkpoint_dir: str = "checkpoints"

@dataclass()
class EvalConfig():
    eval_dir: str = "/eval_data"

# automatically add arguments for all the fields of the classes above:
parser.add_arguments(MyModelHyperParameters, "hparams")
parser.add_arguments(TrainingConfig, "train_config")
parser.add_arguments(EvalConfig, "eval_config")

# NOTE: `ArgumentParser` is just a subclass of `argparse.ArgumentParser`, so we can add all the other arguments as usual:
# other args 
parser.add_argument(...)
parser.add_argument(...)
# (...)
parser.add_argument(...)
parser.add_argument(...)

args = parser.parse_args()

# Retrieve the objects from the parsed args!
hparams = args.hparams
train_config = args.train_config
eval_config = args.eval_config
```

