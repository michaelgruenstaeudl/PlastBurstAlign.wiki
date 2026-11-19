Use the package directly in Python, supplying a `UserParameters` instance to configure a run:

```python
from plastburstalign import PlastBurstAlign, UserParameters

params = UserParameters(
    in_dir="Input_dataset",
    out_dir="Output_CDS",
    select_mode="cds",
    alignment_tool="mafft",
)
PlastBurstAlign(params).execute()
```

For a default run, instantiate `PlastBurstAlign` without parameters:

```python
from plastburstalign import PlastBurstAlign

PlastBurstAlign().execute()
```

Individual package components are also available. For example, configure the alignment tools directly:

```python
from plastburstalign import MAFFT, MUSCLE, ClustalOmega

mafft = MAFFT({"alignment_tool_config": {"threads": 4}})
muscle = MUSCLE()
clustal = ClustalOmega()
```