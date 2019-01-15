Cel pomiarowy:
Dokonać analizy NetworkAnalyzer
W celu oceny jakości kodu
W odniesieniu do przejrzystości kodu
Z perspektywy programisty
W kontekście użytkowania go przez innych członków zespołu

....

Najlepszą do tego metryką będzie NBD (Nested Block Depth), która sprawdzi zagłębienia w kodzie:

Prosty:   1 poziom

Normalny:   2 poziomy

Zaawansowany:   3 poziomy

Trudny:   4 poziomy

....

Maksymalny poziom NBD w klasach:

Klasa Connections: 1

Klasa Data: 3

Klasa Network: 1

Klasa Node: 1 

Klasa NodeType: 1

Klasa Result: 1

Klasa TemporaryPath:  2

Klasa BFS: 3

Klasa DFS: 2

Klasa Greedy: 3

Klasa NetworkAnalyzer: 1

Klasa NetworkOperations:  4

Klasa PathFinder: 1

....

Wnioski: Zdecydowana większość klas nie przekracza poziomu 2 NBD, więc uznawane są za przystępne. Poziom trzeci osiągnęły główne algorytmy takie jak BFS, Greedy oraz Data z której korzysta większość naszych funkcji. Z racji na złożoność tych algorytmów ciężko jest napisać prostszy kod. Popracować zapewne można byłoby nad klasą NetworkOperations, której poziom został zdefiniowany jako trudny dla innego programisty, próbującego zanalizować ten kod.

