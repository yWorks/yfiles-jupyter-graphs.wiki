# Introduction

Welcome to the yfiles-jupyter-graphs documentation!

# Main Widget

## class GraphWidget

Inherits from [ipywidgets.DOMWidget](https://github.com/jupyter-widgets/ipywidgets/blob/master/python/ipywidgets/ipywidgets/widgets/domwidget.py)

**The main widget class.**

To be used in jupyter-notebook or jupyter-lab.

#### Example

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: w
Out[3]: ...
```

See notebooks for more examples.

#### Notes

Nodes and edges properties should be constructed recursively with basic python types otherwise {de-}serializers will fail.

#### References

[ipywidgets docs](https://ipywidgets.readthedocs.io/en/stable/index.html)\
[ipywidgets styling docs](https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.html)\
[ipywidgets layout class](https://github.com/jupyter-widgets/ipywidgets/blob/master/python/ipywidgets/ipywidgets/widgets/widget_layout.py)\
[ipywidgets docs custom serialization](https://ipywidgets.readthedocs.io/en/stable/examples/Widget%20Low%20Level.html#Custom-serialization-and-de-serialization-on-the-JavaScript-side)

#### Properties

<details><summary><a id="nodes_property"><code>nodes: typing.List[typing.Dict]
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data structure.
</summary>
<p>

> **`def get_nodes()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the nodes traitlets property.
> <p>
>
> **Notes**
>
> This function acts as an alias for using GraphWidget.nodes property e.g. `w.nodes == w.get_nodes()`.\
> This is motivated by the problems of providing docstrings for traitlets.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `nodes` | `typing.List[typing.Dict]` | Each node has the keys `id: int` and `properties: typing.Dict`. It might include keys that are not set directly, see (default) node mappings for details. |
> </p>
&nbsp;

> **`def set_nodes(nodes)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the nodes traitlets property.
> <p>
> 
> **All node specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `nodes` | `typing.List[typing.Dict]` | Each node should have the keys `id: int` and `properties: typing.Dict`. Properties should be constructed recursively with basic python types, otherwise {de-}serializers will fail. |
> 
> **Example**
> 
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: w.set_nodes([
>             {'id': 0, 'properties': {'label': 'Hello World'}},
>             {'id': 1, 'properties': {'label': 'This is a second node.'}}
>         ])
> ```
> 
> **Notes**
> 
> This function acts as an alias for using GraphWidget.nodes property e.g. `w.nodes = [{...}]` has the same effect as using `w.set_nodes([{...}])`.\
> This is motivated by the problems of providing docstrings for traitlets.
> </p>
</p>
</details>

<details><summary><a id="edges_property"><code>edges: typing.List[typing.Dict]
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data structure.
</summary>
<p>

> **`def get_edges()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the edges traitlets property.
> <p>
> 
> **Notes**
> 
> This function acts as an alias for using GraphWidget.edges property e.g. `w.edges == w.get_edges()` is true.\
> This is motivated by the problems of providing docstrings for traitlets.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edges` | `typing.List[typing.Dict]` | Each edge has the keys `id: int`, `start: int`, `end: int` and `properties: typing.Dict`. It might include keys that are not set directly, see (default) edge mappings for details. |
> </p>
&nbsp;

> **`def set_edges(edges)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the edges traitlets property.
> <p>
> 
> **All edges specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edges` | `typing.List[typing.Dict]` | Each edge should have the keys `id: int`, `start: int`, `end:int` and `properties: typing.Dict`. Ids for start and end should be among used node ids, otherwise the edge does not appear. Properties should be constructed recursively with basic python types, otherwise {de-}serializers will fail. |
> 
> **Example**
> 
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: w.set_edges([
>             {'id': 0, 'start': 0, 'end': 1, 'properties': {'label': 'edge between first and second node'}}
>         ])
> ```
> **Notes**
> 
> This function acts as an alias for using GraphWidget.edges property e.g. `w.edges = [{...}]` has the same effect as using `w.set_edges([{...}])`.\
> This is motivated by the problems of providing docstrings for traitlets.
> </p>
</p>
</details>

<details><summary><a id="directed_property"><code>directed: bool</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Graph wide flag for edge type.
</summary>
<p>

> **`def get_directed()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the directed traitlets property.
> <p>
> 
> **Notes**
> 
> This function acts as an alias for using GraphWidget.directed property e.g. `w.directed == w.get_directed()` is true.\
> This is motivated by the problems of providing docstrings for traitlets.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `directed` | `bool` | Whether the graph is interpreted as directed. |
> </p>
&nbsp;

> **`def set_directed(directed)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the directed traitlets property.
> <p>
> 
> **All edges specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `directed` | `bool` | Whether the graph is interpreted as directed. |
> 
> **Notes**
> 
> This function acts as an alias for using GraphWidget.directed property e.g. `w.directed = x` has the same effect as using `w.set_directed(x)`.\
> This is motivated by the problems of providing docstrings for traitlets.
> </p>
</p>
</details>


<details><summary><a id="graph_layout_property"><code>graph_layout: typing.Dict</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Choose an algorithm for positioning nodes and/or edges.
</summary>
<p>

> **`def get_graph_layout()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the graph layout traitlet property.
> <p>
> 
> **Notes**
> 
> This function acts as an alias for using GraphWidget.graph_layout property\
> e.g. `w.graph_layout == w.get_graph_layout()` is true.\
> This is motivated by the problems of providing docstrings for traitlets.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `graph_layout` | `typing.Dict` | Returned dict has keys algorithm: str and options: dict, however options are empty because the algorithms use default settings from yFiles library. |
> </p>
&nbsp;

> **`def set_graph_layout(algorithm)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Choose graph layout.
> <p>
> 
> Currently the algorithms use default settings from yFiles library.
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `algorithm` | `str` | Specify graph layout (or edge router) algorithm. Available algorithms are: ["circular", "hierarchic", "organic", "orthogonal", "radial", "tree", "orthogonal_edge_router", "organic_edge_router"] |
> | `**kwargs` | `typing.Dict` (optional) | Extra arguments to algorithm configuration, currently ignored. |
> 
> **Notes**
> 
> This function acts as an alias for using GraphWidget.graph_layout property\
> e.g. `w.graph_layout = 'organic'` has the same effect as using `w.set_graph_layout('organic')`.\
> Setting `w.graph_layout = {'algorithm': 'organic', 'options': {}}` works as well,\
> which corresponds to using value given through the associated getter.\
> In case you want to use the edge routers\
> you should set a custom node position mapping as well.
> 
> See [yFiles docs](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary) for more details about the algorithms.
> </p>
</p>
</details>

<details><summary><a id="neighborhood_property"><code>neighborhood: typing.Dict</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Control neighborhood view component.
</summary>
<p>

> **`def get_neighborhood()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the neighborhood traitlets property.
> <p>
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `neighborhood` | `typing.Dict` | Returned dict has keys max_distance: int and selected_nodes: list, a list of node ids. |
> </p>
&nbsp;

> **`def set_neighborhood(max_distance, selected_nodes)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Specify the neighborhood view in the widget.
> <p>
> 
> The number of hops and focused nodes can be chosen.
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `max_distance` | `int` | Set the maximum distance between selected and included nodes. If there are multiple paths to one (or multiple) selected nodes, the smallest path length is considered for this threshold. |
> | `selected_nodes` | `typing.List` (optional) | Choose a list of node ids that are highlighted in both main and neighborhood component. They act as starting points for neighborhood calculation. |
> 
> **Notes**
>
> This function acts as an alias for using GraphWidget.neighborhood property.\
> You can assign values by `w.neighborhood = {'max_distance': 2, 'selected_nodes':[2]}`\
> or `w.set_neighborhood(2, [2])`, both are equivalent.\
> The short form `w.neighborhood = 3` sets only the max_distance variable\
> and resets the selected nodes.
> </p>
</p>
</details>

<details><summary><a id="sidebar_property"><code>sidebar: typing.Dict</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Control sidebar component.
</summary>
<p>

> **`def get_sidebar()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the sidebar traitlets property.
> <p>
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `sidebar` | `typing.Dict` | Returned dict has keys enabled: bool and start_with: str, whereat first one indicates open or closed sidebar and second one indicates start panel on widget show. |
> </p>
&nbsp;

> **`def set_sidebar(enabled, start_with)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Specify the appearance of the sidebar in the widget.
> <p>
> 
> Can be used to collapse sidebar or start with any panel.
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `enabled` | `bool` | Whether to open or collapse sidebar at widget startup. |
> | `start_with` | `str` | The start panel identifier. Available are 'Neighborhood', 'Data', 'Search' and 'About' (the default). |
> 
> **Notes**
>
> This function acts as an alias for using GraphWidget.sidebar property.\
> You can assign values by `w.sidebar = {'enabled': True, 'start_with': 'Search'}`\
> or `w.set_sidebar(True, 'Search')`, both are equivalent.\
> The short form `w.sidebar = True` sets only the enabled variable\
> and resets the start_with back to the default.
> </p>
</p>
</details>

<details><summary><a id="overview_property"><code>overview: bool</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Control overview component.
</summary>
<p>

> **`def get_overview()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the overview traitlets property.
> <p>
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `overview` | `bool` | Indicates open or closed overview state. A value of None means that a specific behaviour based on widget layout is followed. |
> </p>
&nbsp;

> **`def set_overview(enabled)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Specify the appearance of the overview component in the widget.
> <p>
> 
> Can be used to force open overview in case of a small widget layout or\
> force collapsed overview in case of large widget layout.
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `enabled` | `bool` | Whether to open or collapse overview at widget startup. |
> </p>
</p>
</details>

<details><summary><a id="node_label_mapping_property"><code>node_label_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of node label on a per node basis.
</summary>
<p>

> **`def get_node_label_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the node label mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_node_label_mapping`](#default_node_label_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_label_mapping` | `callable` | A function that produces node labels. |
> </p>
&nbsp;

> **`def set_node_label_mapping(node_label_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the node label mapping property.
> <p>
> 
> **All nodes specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_label_mapping` | `callable` | A function that produces node labels. It should have the same signature as `default_node_label_mapping` e.g. take in an index and node dictionary and return a string.|
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_node_label_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_node_label_mapping(custom_node_label_mapping)
> ```
> </p>
&nbsp;

> **`def del_node_label_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the name property.
> <p>
> 
> Remove a custom node label mapping.
> 
> **All remaining nodes specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="edge_label_mapping_property"><code>edge_label_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of edge label on a per edge basis.
</summary>
<p>

> **`def get_edge_label_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the edge label mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_edge_label_mapping`](#default_edge_label_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_label_mapping` | `callable` |  A function that produces edge labels.|
> </p>
&nbsp;

> **`def set_edge_label_mapping(edge_label_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the edge label mapping property.
> <p>
> 
> **All edges specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_label_mapping` | `callable` | A function that produces edge labels. It should have the same signature as `default_edge_label_mapping` e.g. take in an index and edge dictionary and return a string. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_edge_label_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_edge_label_mapping(custom_edge_label_mapping)
> ```
> </p>
&nbsp;

> **`def del_edge_label_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the edge label mapping property.
> <p>
> 
> Remove a custom edge label mapping.
> 
> **All remaining edges specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="node_property_mapping_property"><code>node_property_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of node properties on a per node basis.
</summary>
<p>

> **`def get_node_property_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the node property mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_node_property_mapping`](#default_node_property_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_property_mapping` | `callable` | A function that produces node properties. |
> </p>
&nbsp;

> **`def set_node_property_mapping(node_property_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the node property mapping property.
> <p>
> 
> **All nodes specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_property_mapping` | `callable` | A function that produces node properties. It should have the same signature as `default_node_property_mapping` e.g. take in an index and node dictionary and return a dictionary. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_node_property_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_node_property_mapping(custom_node_property_mapping)
> ```
> </p>
&nbsp;

> **`def del_node_property_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the node property mapping property.
> <p>
> 
> Remove a custom node property mapping.
> 
> **All remaining nodes specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="edge_property_mapping_property"><code>edge_property_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of edge properties on a per edge basis.
</summary>
<p>

> **`def get_edge_property_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the edge property mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_edge_property_mapping`](#default_edge_property_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_property_mapping` | `callable` | A function that produces edge properties. |
> </p>
&nbsp;

> **`def set_edge_property_mapping(edge_property_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the edge property mapping property.
> <p>
> 
> **All edges specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_property_mapping` | `callable` | A function that produces edge properties. It should have the same signature as `default_edge_property_mapping` e.g. take in an index and edge dictionary and return a dictionary. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_edge_property_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_edge_property_mapping(custom_edge_property_mapping)
> ```
> </p>
&nbsp;

> **`def del_edge_property_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the edge property mapping property.
> <p>
> 
> Remove a custom edge property mapping.
> 
> **All remaining edges specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="node_color_mapping_property"><code>node_color_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of node color on a per node basis.
</summary>
<p>

> **`def get_node_color_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the node color mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_node_color_mapping`](#default_node_color_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_color_mapping` | `callable` | A function that produces node colors. |
> </p>
&nbsp;

> **`def set_node_color_mapping(node_color_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the node color mapping property.
> <p>
> 
> **All nodes specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_color_mapping` | `callable` | A function that produces node colors. It should have the same signature as `default_node_color_mapping` e.g. take in an index and node dictionary and return a string. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_node_color_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_node_color_mapping(custom_node_color_mapping)
> ```
> </p>
&nbsp;

> **`def del_node_color_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the node color mapping property.
> <p>
> 
> Remove a custom node color mapping.
> 
> **All remaining nodes specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="edge_color_mapping_property"><code>edge_color_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of edge color on a per edge basis.
</summary>
<p>

> **`def get_edge_color_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the edge color mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_edge_color_mapping`](#default_edge_color_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_color_mapping` | `callable` | A function that produces edge colors. |
> </p>
&nbsp;

> **`def set_edge_color_mapping(edge_color_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the edge color mapping property.
> <p>
> 
> **All edges specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_color_mapping` | `callable` | A function that produces edge colors. It should have the same signature as `default_edge_color_mapping` e.g. take in an index and edge dictionary and return a string. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_edge_color_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_edge_color_mapping(custom_edge_color_mapping)
> ```
> </p>
&nbsp;

> **`def del_edge_color_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the edge color mapping property.
> <p>
> 
> Remove a custom edge color mapping.
> 
> **All remaining edges specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="node_scale_factor_mapping_property"><code>node_scale_factor_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of node scale factor on a per node basis.
</summary>
<p>

> **`def get_node_scale_factor_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the node scale factor mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_node_scale_factor_mapping`](#default_node_scale_factor_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_scale_factor_mapping` | `callable` | A function that produces node scale factor. |
> </p>
&nbsp;

> **`def set_node_scale_factor_mapping(node_scale_factor_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the node scale factor mapping property.
> <p>
> 
> **All nodes specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_scale_factor_mapping` | `callable` | A function that produces node scale factors. It should have the same signature as `default_node_scale_factor_mapping` e.g. take in an index and node dictionary and return a positive float. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_node_scale_factor_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_node_scale_factor_mapping(custom_node_scale_factor_mapping)
> ```
> </p>
&nbsp;

> **`def del_node_scale_factor_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the node scale factor mapping property.
> <p>
> 
> Remove a custom node scale factor mapping.
> 
> **All remaining nodes specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="edge_thickness_factor_mapping_property"><code>edge_thickness_factor_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of edge thickness factor on a per edge basis.
</summary>
<p>

> **`def get_edge_thickness_factor_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the edge thickness factor mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_edge_thickness_factor_mapping`](#default_edge_thickness_factor_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_thickness_factor_mapping` | `callable` | A function that produces edge thickness factors. |
> </p>
&nbsp;

> **`def set_edge_thickness_factor_mapping(edge_thickness_factor_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the edge thickness factor mapping property.
> <p>
> 
> **All edges specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `edge_thickness_factor_mapping` | `callable` | A function that produces edge thickness factors. It should have the same signature as `default_edge_thickness_factor_mapping` e.g. take in an index and edge dictionary and return a positive float. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_edge_thickness_factor_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_edge_thickness_factor_mapping(custom_edge_thickness_factor_mapping)
> ```
> </p>
&nbsp;

> **`def del_edge_thickness_factor_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the edge thickness factor mapping property.
> <p>
> 
> Remove a custom edge thickness factor mapping.
> 
> **All remaining edges specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="node_type_mapping_property"><code>node_type_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of node type on a per node basis.
</summary>
<p>

> **`def get_node_type_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the node type mapping property.
> <p>
>
> **Notes**
>
> If no mapping is explicitly set, [`default_node_type_mapping`](#default_node_type_mapping) is returned.
>
> **Returns**
>
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_type_mapping` | `callable` | A function that produces node types. |
> </p>
&nbsp;

> **`def set_node_type_mapping(node_type_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the node type mapping property.
> <p>
>
> **All nodes specific mappings will be applied.**
>
> **Parameters**
>
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_type_mapping` | `callable` | A function that produces node types. It should have the same signature as `default_node_type_mapping` e.g. take in an index and node dictionary and return a bool/int/float or str value. |
>
> **Notes**
>
> Node types give more information for some layout algorithms.
>
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_node_type_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_node_type_mapping(custom_node_type_mapping)
> ```
>
> **References**
>
> [Layout with Custom Node Types](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#node_types)
>
> </p>
&nbsp;

> **`def del_node_type_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the node type mapping property.
> <p>
>
> Remove a custom node type mapping.
>
> **All remaining nodes specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="node_position_mapping_property"><code>node_position_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change of node position on a per node basis.
</summary>
<p>

> **`def get_node_position_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the node position mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_node_position_mapping`](#default_node_position_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_position_mapping` | `callable` | A function that produces node positions. |
> </p>
&nbsp;

> **`def set_node_position_mapping(node_position_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the node position mapping property.
> <p>
> 
> **All nodes specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `node_position_mapping` | `callable` | A function that produces node positions. It should have the same signature as `default_node_position_mapping` e.g. take in an index and node dictionary and return a float 2-tuple. |
> 
> **Notes**
> 
> Only edge router algorithms consider node positions,\
> all other algorithms calculate node positions themselves.
>
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_node_position_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_node_position_mapping(custom_node_position_mapping)
> ```
> </p>
&nbsp;

> **`def del_node_position_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the node position mapping property.
> <p>
> 
> Remove a custom node position mapping.
> 
> **All remaining nodes specific mappings will be applied.**
> </p>
</p>
</details>

<details><summary><a id="directed_mapping_property"><code>directed_mapping: callable</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Data dependent change if an edge is directed or not.
</summary>
<p>

> **`def get_directed_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Getter for the directed mapping property.
> <p>
> 
> **Notes**
> 
> If no mapping is explicitly set, [`default_directed_mapping`](#default_directed_mapping) is returned.
> 
> **Returns**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `directed_mapping` | `callable` | A function that produces edge directions. |
> </p>
&nbsp;

> **`def set_directed_mapping(directed_mapping)`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Setter for the directed mapping property.
> <p>
> 
> **All edges specific mappings will be applied.**
> 
> **Parameters**
> 
> | Name | Type | Description |
> | ----------- | ----------- | ----------- |
> | `directed_mapping` | `callable` | A function that produces edge directions. It should have the same signature as `default_directed_mapping` e.g. take in an index and edge dictionary and return a boolean value. |
> 
> **Example**
> ```Python
> In [1]: from yfiles_jupyter_graphs import GraphWidget
> In [2]: w = GraphWidget()
> In [3]: def custom_directed_mapping(index: int, node: dict):
>          ...
> In [4]: w.set_directed_mapping(custom_directed_mapping)
> ```
> </p>
&nbsp;

> **`def del_directed_mapping()`**<br>
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Deleter for the directed mapping property.
> <p>
> 
> Remove a custom directed mapping.
> 
> **All remaining edges specific mappings will be applied.**
> </p>
</p>
</details>

#### Methods

<details><summary><code>
def __init__(widget_layout = None, overview_enabled = None, context_start_with = '')
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; GraphWidget constructor.
</summary>
<p>

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `widget_layout` | `ipywidgets.Layout` (optional) | Can be used to specify general widget appearance through css attributes. See [references](#References) for a link to their documentation and available keywords. |
| `overview_enabled` | `bool` (optional) | Enable graph overview component. Default behaviour depends on cell width. |
| `context_start_with` | `str` (optional) | Specify context tab name to start with that tab opened. Default behaviour is open with *About* dialog. Use `None` to start with closed sidebar. Available are *Neighborhood*, *Data*, *Search* and *About*. |
</p>
</details>

<details><summary><a id="import_graph_method"><code>
def import_graph(graph)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Import a graph object defined in an external module.
</summary>
<p>

Sets the [`nodes`](#nodes_property), [`edges`](#edges_property) and [`directed`](#directed_property) traitlets properties \
with information extracted from the graph object. \
Afterwards all node and edge mappings are applied.\
See [graph importers](#graph_importers) for object specific transformation details.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `graph` | `networkx.{Multi}{Di}Graph \| graph_tool.Graph \| igraph.Graph \| pygraphviz.AGraph` | The graph data structure. |

**Example**
```Python
In [1]: from networkx import florentine_families_graph
In [2]: from yfiles_jupyter_graphs import GraphWidget
In [3]: w = GraphWidget()
In [4]: w.import_graph(florentine_families_graph())
```

**Notes**

Some graph data structures have special attributes for labels, some don't.\
Same goes for other graph properties.\
This method and the underlying transformations should be seen as best effort\
to provide an easy way to input data into the widget.\
For more granular control use nodes and edges properties directly.
</p>
</details>

<details><summary><code>
def circular_layout()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "circular".
</summary>
<p>

See [yFiles circular layout guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-circular)
for more details about this specific algorithm.
</p>
</details>

<details><summary><code>
def hierarchic_layout()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "hierarchic".
</summary>
<p>

See [yFiles hierarchic layout guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-hierarchical)
for more details about this specific algorithm.
</p>
</details>

<details><summary><code>
def organic_layout()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "organic".
</summary>
<p>

See [yFiles organic layout guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-organic)
for more details about this specific algorithm.
</p>
</details>

<details><summary><code>
def orthogonal_layout()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "orthogonal".
</summary>
<p>

See [yFiles orthogonal layout guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-orthogonal)
for more details about this specific algorithm.
</p>
</details>

<details><summary><code>
def radial_layout()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "radial".
</summary>
<p>

See [yFiles radial layout guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-radial)
for more details about this specific algorithm.
</p>
</details>

<details><summary><code>
def tree_layout()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "tree".
</summary>
<p>

See [yFiles tree layout guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-tree)
for more details about this specific algorithm.
</p>
</details>

<details><summary><code>
def orthogonal_edge_router()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "orthogonal_edge_router".
</summary>
<p>

See [yFiles orthogonal edge router guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-polyline_router)
for more details about this specific algorithm.
</p>
</details>

<details><summary><code>
def organic_edge_router()
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Alias for GraphWidget.<a href="#graph_layout_property">graph_layout</a> = "organic_edge_router".
</summary>
<p>

See [yFiles organic edge router guide](https://docs.yworks.com/yfileshtml/#/dguide/layout-summary#layout_styles-organic_router)
for more details about this specific algorithm.
</p>
</details>

<details>
<summary><a id="default_element_label_mapping"><code>
def default_element_label_mapping(index, element)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default property mapping for graph elements.
</summary>
<p>

The default label mapping for graph elements.

Element (dict) should have key properties which itself should be a dict.\
Then one of the following values (in descending priority) is used as label:
- properties["label"]
- properties["yf_label"]
- index

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in corresponding nodes or edges list. |
| `element` | `typing.Dict` | Can be both node or edge. |

**Notes**

This is the default value for the {[node](#node_label_mapping_property)|[edge](#edge_label_mapping_property)}_label_mapping property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_element_label_mapping(index: int, element: typing.Dict):
         ...
In [4]: w.set_{node|edge}_label_mapping(custom_element_label_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `label` | `str` | The node or edge label. |
</p>
</details>

<details>
<summary><a id="default_node_label_mapping"><code>
def default_node_label_mapping(index, node)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default label mapping for nodes.
</summary>
<p>

**See [`default_element_label_mapping`](#default_element_label_mapping).**
</p>
</details>

<details>
<summary><a id="default_edge_label_mapping"><code>
def default_edge_label_mapping(index, edge)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default label mapping for edges.
</summary>
<p>

**See [`default_element_label_mapping`](#default_element_label_mapping).**
</p>
</details>

<details>
<summary><a id="default_element_property_mapping"><code>
def default_element_property_mapping(index, element)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default property mapping for graph elements.
</summary>
<p>

Simply selects the properties value of element dictionary.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in corresponding nodes or edges list. |
| `element` | `typing.Dict` | Can be both node or edge. |

**Notes**

This is the default value for the {[node](#node_property_mapping_property)|[edge](#edge_property_mapping_property)}_property_mapping property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_element_property_mapping(index: int, element: typing.Dict):
         ...
In [4]: w.set_{node|edge}_property_mapping(custom_element_property_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `properties` | `typing.Dict` | The node or edge properties. |
</p>
</details>

<details>
<summary><a id="default_node_property_mapping"><code>
def default_node_property_mapping(index, node)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default property mapping for nodes.
</summary>
<p>

**See [`default_element_property_mapping`](#default_element_property_mapping).**

</p>
</details>

<details>
<summary><a id="default_edge_property_mapping"><code>
def default_edge_property_mapping(index, edge)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default property mapping for edges.
</summary>
<p>

**See [`default_element_property_mapping`](#default_element_property_mapping).**

</p>
</details>

<details>
<summary><a id="default_node_color_mapping"><code>
def default_node_color_mapping(index, node)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default color mapping for nodes.
</summary>
<p>

Provides constant value of '#17bebb' for all nodes.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in nodes list. |
| `node` | `typing.Dict` | |

**Notes**

This is the default value for the [`node_color_mapping`](#node_color_mapping_property) property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_node_color_mapping(index: int, node: typing.Dict):
          ...
In [4]: w.set_node_color_mapping(custom_node_color_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `color` | `str` | CSS color value. |

**References**

[css color value](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)

[yFiles docs Fill api](https://docs.yworks.com/yfileshtml/#/api/Fill)

</p>
</details>

<details>
<summary><a id="default_edge_color_mapping"><code>
def default_edge_color_mapping(index, edge)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default color mapping for edges.
</summary>
<p>

Provides constant value of '#094c4b' for all edges.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in edges list. |
| `edge` | `typing.Dict` | |

**Notes**

This is the default value for the [`edge_color_mapping`](#edge_color_mapping_property) property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_edge_color_mapping(index: int, edge: typing.Dict):
         ...
In [4]: w.set_edge_color_mapping(custom_edge_color_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `color` | `str` | CSS color value. |

**References**

[css color value](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)

[yFiles docs Fill api](https://docs.yworks.com/yfileshtml/#/api/Fill)

</p>
</details>

<details>
<summary><a id="default_node_scale_factor_mapping"><code>
def default_node_scale_factor_mapping(index, node)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default scale factor mapping for nodes.
</summary>
<p>

Provides constant value of 1.0 for all nodes.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in nodes list. |
| `node` | `typing.Dict` | |

**Notes**

This is the default value for the [`node_scale_factor_mapping`](#node_scale_factor_mapping_property) property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_node_scale_factor_mapping(index: int, node: typing.Dict):
         ...
In [4]: w.set_node_scale_factor_mapping(custom_node_scale_factor_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `node_scale_factor` | `float` | Positive scale factor. |
</p>
</details>

<details>
<summary><a id="default_edge_thickness_factor_mapping"><code>
def default_edge_thickness_factor_mapping(index, edge)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default thickness factor mapping for edges.
</summary>
<p>

Provides constant value of 1.0 for all edges.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in edges list. |
| `edge` | `typing.Dict` | |

**Notes**

This is the default value for the [`edge_thickness_factor_mapping`](#edge_thickness_factor_mapping_property) property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_edge_thickness_factor_mapping(index: int, edge: typing.Dict):
         ...
In [4]: w.set_edge_thickness_factor_mapping(custom_edge_thickness_factor_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `edge_thickness_factor` | `float` | Positive thickness factor. |
</p>
</details>

<details>
<summary><a id="default_node_type_mapping"><code>
def default_node_type_mapping(index, node)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default type mapping for nodes.
</summary>
<p>

Provides constant value of `None` for all nodes.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in nodes list. |
| `node` | `typing.Dict` | |

**Notes**

This is the default value for the [`node_type_mapping`](#node_type_mapping_property) property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_node_type_mapping(index: int, node: typing.Dict):
         ...
In [4]: w.set_node_type_mapping(custom_node_type_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `node_type` | `None` | Node Type. |

</p>
</details>

<details>
<summary><a id="default_node_position_mapping"><code>
def default_node_position_mapping(index, node)
</code></a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default position mapping for nodes.
</summary>
<p>

Provides constant value of [0.0, 0.0] for all nodes.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in nodes list. |
| `node` | `typing.Dict` | |

**Notes**

This is the default value for the [`node_position_mapping`](#node_position_mapping_property) property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_node_position_mapping(index: int, node: typing.Dict):
         ...
In [4]: w.set_node_position_mapping(custom_node_position_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `node_position` | `float 2-tuple` | Position in euclidian plane. |

</p>
</details>

<details>
<summary><code>
def default_directed_mapping(index, edge)
</code><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; The default directed mapping for edges.
</summary>
<p>

Uses the graph wide directed attribute for all edges.

**Parameters**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `index` | `int` | Position in edges list. |
| `edge` | `typing.Dict` | |

**Notes**

This is the default value for the [`directed_mapping`](#directed_mapping_property) property.\
Can be 'overwritten' by setting the property with a function of the same signature.

**Example**

```Python
In [1]: from yfiles_jupyter_graphs import GraphWidget
In [2]: w = GraphWidget()
In [3]: def custom_directed_mapping(index: int, edge: typing.Dict):
         ...
In [4]: w.set_directed_mapping(custom_directed_mapping)
```

**Returns**

| Name | Type | Description |
| ----------- | ----------- | ----------- |
| `directed` | `bool` | Whether the edge is directed or not. |
</p>
</details>

# <a id="graph_importers">Graph Importers</a>

Used by the [`GraphWidget.import_graph`](#import_graph_method) method.\
Included here mainly for understanding features rather than showing how to use them directly.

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