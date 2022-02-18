# Introduction

Welcome to the yfiles-jupyter-graphs documentation!

# Main Widget

## class GraphWidget

Inherits from [ipywidgets.DOMWidget](https://github.com/jupyter-widgets/ipywidgets/blob/master/python/ipywidgets/ipywidgets/widgets/domwidget.py)

**The main widget class.**

To be used in jupyter-notebook or jupyter-lab.

#### Example

```
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: w
Out[3]: ...
```

See notebooks for more examples.

#### Notes

Nodes and edges properties should be constructed recursively with basic python types otherwise {de-}serializers will fail.

#### References

[ipywidget docs](https://ipywidgets.readthedocs.io/en/stable/index.html)\
[ipywidgets styling docs](https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.html)\
[ipywidgets layout class](https://github.com/jupyter-widgets/ipywidgets/blob/master/python/ipywidgets/ipywidgets/widgets/widget_layout.py)\
[ipywidgets docs custom serialization](https://ipywidgets.readthedocs.io/en/stable/examples/Widget%20Low%20Level.html#Custom-serialization-and-de-serialization-on-the-JavaScript-side)

### def **\_\_init\_\_**(widget_layout = None, overview_enabled = None, context_start_with = ''):

&nbsp; GraphWidget constructor.

#### Parameters

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| widget_layout | ipywidgets.Layout, optional | Can be used to specify general widget appearance through css attributes. See references for details and a complete list of available keywords. |
| overview_enabled | bool, optional | Enable graph overview component. Default behaviour depends on cell width. |
| context_start_with | str, optional | Specify context tab name to start with that tab opened. Default behaviour is open with *About* dialog. Use *None* to start with closed sidebar. Available are *Neighborhood*, *Data*, *Search* and *About*. |


# Graph Importers

## class GraphToolsGraphImporter

Class for importing graphs from the [graph tool](https://graph-tool.skewed.de/) package.

Notes
- Graph properties are ignored.
- Nodes and edges are identified by index.
- Node and edge properties are extracted from corresponding property maps.
- Default values for unset properties are used, due to the way graph tool properties work.

## class IGraphGraphImporter

Class for importing graphs from the [igraph](https://igraph.org/python/) package.

Notes
- Nodes and edges are identified by index attribute.
- Node and edge properties are provided through attributes method.
- Edges are determined by source and target attribute.

## class NetworkxGraphImporter

Class for importing graphs from the [networkx](https://networkx.org/) package.

Notes
- Graph attributes are ignored.
- Node identifiers are saved under property key *label* (or *yf_label* if key *label* already exists).
- Node identifiers have to be unique.
- Subgraphs (graph as node, see [here](https://networkx.org/documentation/stable/tutorial.html#using-the-graph-constructors)) are not supported.

## class PyGraphvizGraphImporter

Class for importing graphs from the [pygraphviz](https://pygraphviz.github.io/) package.

Notes
- Graph attributes are ignored.
- Node names are saved under property key *label* (or *yf_label* if key *label* already exists).
- Node names have to be unique.
- Unspecified default node/edge attributes are empty (and shown as null in data viewer).
- Subgraphs are dissolved.