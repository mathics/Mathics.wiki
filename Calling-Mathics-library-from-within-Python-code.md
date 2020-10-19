Mathics is also a Python library implementing a parser and a interpreter for WL. 

For single line code, one stright forward way to interpret, evaluate a WL expression, and obtaint a simple (text) formatted output  is by means of a system call

```
python=
import subprocess

expression = "Integrate[Sin[x]/x,x]"
cmd = ["mathics", "--no-completion", "-q", "--colors", "NOCOLOR"]
result = subprocess.run(cmd.append(f"\"{expression}\"" )], stdout=subprocess.PIPE).stdout
result = result.splint("\n")[-1]
result = result[result.find("=")+1:]
``` 
This code runs the Mathics interpreter as a subprocess, sending a the expression as an input parameter, and extracts from the output the result. 

On the other hand, we can do this best calling directly to the library:

```
python=
from mathics.core.expression import Expression
from mathics.core.definitions import Definitions
from mathics.core.evaluation import Evaluation
from mathics.core.parser import parse, SingleLineFeeder

# Build definitions and evaluation objects
definitions = Definitions(add_builtin=True)
self.evaluation = Evaluation(definitions, catch_interrupt=False)

expression = "Integrate[Sin[x]/x,x]"
expr = parse(definitions, SingleLineFeeder(expression))
result = expr.evaluate(evaluation)

```







