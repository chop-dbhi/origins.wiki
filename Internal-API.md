*This is strictly for documentation purposes, but is **not** public API.*

The package `origins.graph.core` exports a six functions that represent the core API of the higher level [[data model]]. The return value of functions include:

- `time` - Epoch time in milliseconds when the operation completed
- `data` - The node or edge data
- `prov` - The provenance committed as a result of the operation
- `perf` - A map of elapsed times in milliseconds for specific parts of the operation such as query preparation, query execution, and provenance generation. The `total` time is also included.

```python
>>> from origins.graph import core
>>> joe = core.add_node({'name': 'Joe'})
>>> joe
{
    'data': {
        'name': 'Joe', 
        'uuid': '9a54550a-c02e-4083-931a-a46c7d10b9e6', 
        'neo4j': 1117, 
        'properties': {}, 
        'time': 1409174037563, 
        'id': '9a54550a-c02e-4083-931a-a46c7d10b9e6'
    }, 
    'prov': {
        'wasGeneratedBy': {
            'wgb': {
                'origins:neo4j': 1118
            }
        }, 
        'entity': {
            'entity': {
                'origins:neo4j': 1117
            }
        }
    }, 
    'perf': {
        'total': 24.800439015962183, 
        'prov': 11.573767988011241, 
        'exec': 12.981126026716083, 
        'prep': 0.24554500123485923
    }, 
    'time': 1409174037563
}

>>> graphs = core.add_node({'name': 'graphs'})
>>> joe_graphs = core.add_edge(joe, graphs, {'type': 'likes'})
>>> joe_graphs
{
    'data': {
        'uuid': '201c87b0-1abb-4d61-a298-b44b5143eeea', 
        'properties': {}, 
        'start': 1117, 
        'type': 'likes', 
        'neo4j': 1121, 
        'time': 1409174037658, 
        'end': 1119, 
        'id': '201c87b0-1abb-4d61-a298-b44b5143eeea'
    }, 
    'prov': {
        'wasGeneratedBy': {
            'wgb': {
                'origins:neo4j': 1122
            }
        }, 
        'entity': {
            'entity': {
                'origins:neo4j': 1121
            }
        }
    }, 
    'perf': {
        'total': 20.75624099234119, 
        'prov': 11.61936903372407, 
        'exec': 8.882317983079702, 
        'prep': 0.2545539755374193
    }, 
    'time': 1409174037658
}

>>> joe_graphs = core.update_edge(joe_graphs, {'type': 'loves'})
{
    'data': {
        'uuid': 'dbf98420-0f56-44ed-88d0-68a7cff5640f', 
        'properties': {}, 
        'start': 1117, 
        'type': 'loves', 
        'neo4j': 1123, 
        'time': 1409174037721, 
        'end': 1119, 
        'id': '201c87b0-1abb-4d61-a298-b44b5143eeea'
    }, 
    'prov': {
        'wasGeneratedBy': {
            'wgb': {
                'origins:neo4j': 1124
            }
        }, 
        'entity': {
            'entity': {
                'origins:neo4j': 1123
            }, 
            'previous': {
                'origins:neo4j': 1121
            }
        }, 
        'wasDerivedFrom': {
            'wdf': {
                'origins:neo4j': 1125
            }
        }, 
        'wasInvalidatedBy': {
            'wib': {
                'origins:neo4j': 1126
            }
        }
    }, 
    'perf': {
        'total': 58.63621801836416, 
        'prov': 14.229114982299507, 
        'prep': 0.04214700311422348, 
        'add_edge': {
            'total': 27.20003906870261, 
            'prov': 13.50456802174449, 
            'exec': 13.304563995916396, 
            'prep': 0.3909070510417223
        }, 
        'get': 17.164916964247823
    }, 
    'time': 1409174037721
}
```

The result graph would looks like this:

![graph1](https://cloud.githubusercontent.com/assets/515142/4067633/2855a6ec-2e30-11e4-913b-c660a14023f3.png)