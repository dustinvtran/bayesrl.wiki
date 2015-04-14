We follow the paradigm set forth in [Sutton and Barto](http://webdocs.cs.ualberta.ca/~sutton/book/the-book.html), Figure 3.1.
![](http://a.pomf.se/gdduaq.png)
It suggests that RL agents need only output a suggested action after previous history and a given state and reward.  Overall by following the paradigm for the software design, we make the learning process explicit and intuitive.

## Agent

We implement a base class `Agent` which is a collection of objects and functions to be used for all other agents. Agents differ primarily in their `interact()` function, which determines the next action to perform given a state and reward from the environment.

The model-based algorithms R-MAX and Thompson sampling inherit from `ModelBasedAgent`, which is a class that itself inherits from `Agent`; `ModelBasedAgent` adds subroutines specific to model-based approaches such as value iteration.

In order to reduce the most redundant code, we also could have used an additional class that inherits from `Agent` for TD method agents; this would be used by both `SARSAAgent` and `QLearningAgent`, as they differ only in their `value_table` assignment. However, the efficiency gain in such an abstraction is not worth the loss of readability in my opinion.

## Environment
(also called `Task` in parts of the code)

An `Environment` object is initialized at some state, with an arbitrarily defined state and action space. Actions are performed on an `Environment` object under the subroutine `perform_action()`, and the output is a new state and its reward.

## Trial and Plot
As for trials, we implement a class `Trial` which contains all information for running multiple trials, i.e., independent collections of episodes to learn and act upon. We also add a `Plot` class which is a wrapper containing all `Trial` objects; this is convenient for generating plots on collections of trials coming from possibly many different agents.