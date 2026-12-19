# CTFd Custom Python Evaluator Template

CTFd requires an enterprise liscence to use the built-in python evaluator.
So for the QCTF 2022 competition, I wrote plugin a instead.

## Install

Clone this repository into the CTFd/plugins folder.

Modify the following classmethod with your own evaluator, such as casting to other types, applying cryptography, etc.

```python
@classmethod
def evaluatorScript(cls, submission):
  evaluated = submission
  return evaluated
```


## License

My changes are under the [MIT License](LICENSE). This plugin is adapted from the `dynamic_challenges` plugin in [CTFd](https://github.com/CTFd/CTFd), and those portions remain under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
