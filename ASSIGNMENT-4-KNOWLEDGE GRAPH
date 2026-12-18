import importlib.util, subprocess, sys
for package in ['rdflib', 'networkx', 'matplotlib']:
    if importlib.util.find_spec(package) is None:
        subprocess.check_call([sys.executable, '-m', 'pip', 'install', package])

""" RDFLib: construct an RDF graph

"""

from rdflib import Graph, Namespace, RDF, RDFS, OWL, Literal
EX = Namespace('https://example.org/tourism/')
g = Graph()
g.bind('tour', EX)
for cls in [EX.City, EX.Country, EX.Attraction, EX.Food]:
    g.add((cls, RDF.type, OWL.Class))
for prop, domain, range_ in [(EX.locatedIn, EX.City, EX.Country), (EX.hasAttraction, EX.City, EX.Attraction), (EX.famousFor, EX.City, EX.Food)]:
    g.add((prop, RDF.type, OWL.ObjectProperty))
    g.add((prop, RDFS.domain, domain))
    g.add((prop, RDFS.range, range_))
for entity, cls in [(EX.Hyderabad, EX.City), (EX.India, EX.Country), (EX.Charminar, EX.Attraction), (EX.GolcondaFort, EX.Attraction), (EX.Biryani, EX.Food)]:
    g.add((entity, RDF.type, cls))
    g.add((entity, RDFS.label, Literal(str(entity).split('/')[-1])))
facts = [(EX.Hyderabad, EX.locatedIn, EX.India), (EX.Hyderabad, EX.hasAttraction, EX.Charminar), (EX.Hyderabad, EX.hasAttraction, EX.GolcondaFort), (EX.Hyderabad, EX.famousFor, EX.Biryani)]
for triple in facts: g.add(triple)
print('Total triples:', len(g))
print(g.serialize(format='turtle'))
g.serialize(destination='tourism.ttl', format='turtle')

""" SPARQL: retrieve tourist attractions"""

query = """PREFIX tour: <https://example.org/tourism/>
SELECT ?place WHERE { tour:Hyderabad tour:hasAttraction ?place } ORDER BY ?place"""
places = [str(row.place).split('/')[-1] for row in g.query(query)]
print('Tourist attractions:', places)

import networkx as nx
import matplotlib.pyplot as plt
G = nx.DiGraph()
for s,p,o in facts:
    G.add_edge(str(s).split('/')[-1], str(o).split('/')[-1], relation=str(p).split('/')[-1])
pos = {'Hyderabad':(0,0), 'India':(0,1), 'Charminar':(-1,0), 'GolcondaFort':(1,0), 'Biryani':(0,-1)}
plt.figure(figsize=(10,6))
nx.draw_networkx(G,pos,node_size=3500,arrows=True,arrowsize=20,font_size=10)
nx.draw_networkx_edge_labels(G,pos,edge_labels=nx.get_edge_attributes(G,'relation'),font_size=10)
plt.axis('off'); plt.tight_layout(); plt.show()
print('Nodes:', G.number_of_nodes(), 'Edges:', G.number_of_edges())

"""test  cases and correctness"""

assert (EX.Hyderabad, EX.locatedIn, EX.India) in g
print('PASS: Location fact')
assert places == ['Charminar', 'GolcondaFort']
print('PASS: SPARQL query')
assert G.number_of_nodes() == 5 and G.number_of_edges() == 4
print('PASS: Graph structure')
loaded = Graph().parse('tourism.ttl', format='turtle')
assert set(loaded) == set(g)
print('PASS: RDF export and import')
