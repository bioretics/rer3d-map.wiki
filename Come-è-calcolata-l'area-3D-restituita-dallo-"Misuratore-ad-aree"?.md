I passaggi, in sintesi, del calcolo dell'area 3D, sono:
1. scomposizione del poligono in triangoli usando l'algoritmo di triangolazione riportato in  [http://www.geometrictools.com/Documentation/TriangulationByEarClipping.pdf](http://www.geometrictools.com/Documentation/TriangulationByEarClipping.pdf)
2. calcolo dell'area dei triangoli con la formula di Erone
3. somma delle aree dei triangoli

In uno spazio 3D i triangoli ottenuti hanno il vantaggio di trovarsi sempre su un piano, qualsiasi siano le coordinate.

L'area ottenuta è maggiore (o uguale) di quella che si ottiene considerando il poligono come una figura 2D o proiettata perché si tiene conto delle diverse quote dei vertici del poligono.

Gli unici dati necessari al calcolo sono le coordinate `(x,y,z)` dei punti che definiscono i poligoni.