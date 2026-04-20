# Karpathy's Makemore Biagram follow along
Completed the second lecture of Karpath's Zero to Hero series - making Makemore following the biagram approach.

```python
# read all the words, and store in an array.
words = open('names.txt', 'r').read().splitlines()
```


```python
words[:10]
```




    ['emma',
     'olivia',
     'ava',
     'isabella',
     'sophia',
     'charlotte',
     'mia',
     'amelia',
     'harper',
     'evelyn']




```python
len(words)
```




    32033




```python
min(len(w) for w in words)
```




    2




```python
max(len(w) for w in words)
```




    15




```python
# bigrams - 2 characters at a time
b = {} # count the number of time a pair appears
for w in words: #[:3]:
    chs = ['<S>'] + list(w) + ['<E>']
    for ch1, ch2 in zip(chs, chs[1:]):
        biagram = (ch1, ch2)
        b[biagram] = b.get(biagram, 0) + 1
        #print(ch1, ch2)
#print(b)
```


```python
list(w)
```




    ['e', 'm', 'm', 'a']




```python
sorted(b.items(), key = lambda kv: -kv[1]) # horrible way in python to sort by the value of a dict
```




    [(('n', '<E>'), 6763),
     (('a', '<E>'), 6640),
     (('a', 'n'), 5438),
     (('<S>', 'a'), 4410),
     (('e', '<E>'), 3983),
     (('a', 'r'), 3264),
     (('e', 'l'), 3248),
     (('r', 'i'), 3033),
     (('n', 'a'), 2977),
     (('<S>', 'k'), 2963),
     (('l', 'e'), 2921),
     (('e', 'n'), 2675),
     (('l', 'a'), 2623),
     (('m', 'a'), 2590),
     (('<S>', 'm'), 2538),
     (('a', 'l'), 2528),
     (('i', '<E>'), 2489),
     (('l', 'i'), 2480),
     (('i', 'a'), 2445),
     (('<S>', 'j'), 2422),
     (('o', 'n'), 2411),
     (('h', '<E>'), 2409),
     (('r', 'a'), 2356),
     (('a', 'h'), 2332),
     (('h', 'a'), 2244),
     (('y', 'a'), 2143),
     (('i', 'n'), 2126),
     (('<S>', 's'), 2055),
     (('a', 'y'), 2050),
     (('y', '<E>'), 2007),
     (('e', 'r'), 1958),
     (('n', 'n'), 1906),
     (('y', 'n'), 1826),
     (('k', 'a'), 1731),
     (('n', 'i'), 1725),
     (('r', 'e'), 1697),
     (('<S>', 'd'), 1690),
     (('i', 'e'), 1653),
     (('a', 'i'), 1650),
     (('<S>', 'r'), 1639),
     (('a', 'm'), 1634),
     (('l', 'y'), 1588),
     (('<S>', 'l'), 1572),
     (('<S>', 'c'), 1542),
     (('<S>', 'e'), 1531),
     (('j', 'a'), 1473),
     (('r', '<E>'), 1377),
     (('n', 'e'), 1359),
     (('l', 'l'), 1345),
     (('i', 'l'), 1345),
     (('i', 's'), 1316),
     (('l', '<E>'), 1314),
     (('<S>', 't'), 1308),
     (('<S>', 'b'), 1306),
     (('d', 'a'), 1303),
     (('s', 'h'), 1285),
     (('d', 'e'), 1283),
     (('e', 'e'), 1271),
     (('m', 'i'), 1256),
     (('s', 'a'), 1201),
     (('s', '<E>'), 1169),
     (('<S>', 'n'), 1146),
     (('a', 's'), 1118),
     (('y', 'l'), 1104),
     (('e', 'y'), 1070),
     (('o', 'r'), 1059),
     (('a', 'd'), 1042),
     (('t', 'a'), 1027),
     (('<S>', 'z'), 929),
     (('v', 'i'), 911),
     (('k', 'e'), 895),
     (('s', 'e'), 884),
     (('<S>', 'h'), 874),
     (('r', 'o'), 869),
     (('e', 's'), 861),
     (('z', 'a'), 860),
     (('o', '<E>'), 855),
     (('i', 'r'), 849),
     (('b', 'r'), 842),
     (('a', 'v'), 834),
     (('m', 'e'), 818),
     (('e', 'i'), 818),
     (('c', 'a'), 815),
     (('i', 'y'), 779),
     (('r', 'y'), 773),
     (('e', 'm'), 769),
     (('s', 't'), 765),
     (('h', 'i'), 729),
     (('t', 'e'), 716),
     (('n', 'd'), 704),
     (('l', 'o'), 692),
     (('a', 'e'), 692),
     (('a', 't'), 687),
     (('s', 'i'), 684),
     (('e', 'a'), 679),
     (('d', 'i'), 674),
     (('h', 'e'), 674),
     (('<S>', 'g'), 669),
     (('t', 'o'), 667),
     (('c', 'h'), 664),
     (('b', 'e'), 655),
     (('t', 'h'), 647),
     (('v', 'a'), 642),
     (('o', 'l'), 619),
     (('<S>', 'i'), 591),
     (('i', 'o'), 588),
     (('e', 't'), 580),
     (('v', 'e'), 568),
     (('a', 'k'), 568),
     (('a', 'a'), 556),
     (('c', 'e'), 551),
     (('a', 'b'), 541),
     (('i', 't'), 541),
     (('<S>', 'y'), 535),
     (('t', 'i'), 532),
     (('s', 'o'), 531),
     (('m', '<E>'), 516),
     (('d', '<E>'), 516),
     (('<S>', 'p'), 515),
     (('i', 'c'), 509),
     (('k', 'i'), 509),
     (('o', 's'), 504),
     (('n', 'o'), 496),
     (('t', '<E>'), 483),
     (('j', 'o'), 479),
     (('u', 's'), 474),
     (('a', 'c'), 470),
     (('n', 'y'), 465),
     (('e', 'v'), 463),
     (('s', 's'), 461),
     (('m', 'o'), 452),
     (('i', 'k'), 445),
     (('n', 't'), 443),
     (('i', 'd'), 440),
     (('j', 'e'), 440),
     (('a', 'z'), 435),
     (('i', 'g'), 428),
     (('i', 'm'), 427),
     (('r', 'r'), 425),
     (('d', 'r'), 424),
     (('<S>', 'f'), 417),
     (('u', 'r'), 414),
     (('r', 'l'), 413),
     (('y', 's'), 401),
     (('<S>', 'o'), 394),
     (('e', 'd'), 384),
     (('a', 'u'), 381),
     (('c', 'o'), 380),
     (('k', 'y'), 379),
     (('d', 'o'), 378),
     (('<S>', 'v'), 376),
     (('t', 't'), 374),
     (('z', 'e'), 373),
     (('z', 'i'), 364),
     (('k', '<E>'), 363),
     (('g', 'h'), 360),
     (('t', 'r'), 352),
     (('k', 'o'), 344),
     (('t', 'y'), 341),
     (('g', 'e'), 334),
     (('g', 'a'), 330),
     (('l', 'u'), 324),
     (('b', 'a'), 321),
     (('d', 'y'), 317),
     (('c', 'k'), 316),
     (('<S>', 'w'), 307),
     (('k', 'h'), 307),
     (('u', 'l'), 301),
     (('y', 'e'), 301),
     (('y', 'r'), 291),
     (('m', 'y'), 287),
     (('h', 'o'), 287),
     (('w', 'a'), 280),
     (('s', 'l'), 279),
     (('n', 's'), 278),
     (('i', 'z'), 277),
     (('u', 'n'), 275),
     (('o', 'u'), 275),
     (('n', 'g'), 273),
     (('y', 'd'), 272),
     (('c', 'i'), 271),
     (('y', 'o'), 271),
     (('i', 'v'), 269),
     (('e', 'o'), 269),
     (('o', 'm'), 261),
     (('r', 'u'), 252),
     (('f', 'a'), 242),
     (('b', 'i'), 217),
     (('s', 'y'), 215),
     (('n', 'c'), 213),
     (('h', 'y'), 213),
     (('p', 'a'), 209),
     (('r', 't'), 208),
     (('q', 'u'), 206),
     (('p', 'h'), 204),
     (('h', 'r'), 204),
     (('j', 'u'), 202),
     (('g', 'r'), 201),
     (('p', 'e'), 197),
     (('n', 'l'), 195),
     (('y', 'i'), 192),
     (('g', 'i'), 190),
     (('o', 'd'), 190),
     (('r', 's'), 190),
     (('r', 'd'), 187),
     (('h', 'l'), 185),
     (('s', 'u'), 185),
     (('a', 'x'), 182),
     (('e', 'z'), 181),
     (('e', 'k'), 178),
     (('o', 'v'), 176),
     (('a', 'j'), 175),
     (('o', 'h'), 171),
     (('u', 'e'), 169),
     (('m', 'm'), 168),
     (('a', 'g'), 168),
     (('h', 'u'), 166),
     (('x', '<E>'), 164),
     (('u', 'a'), 163),
     (('r', 'm'), 162),
     (('a', 'w'), 161),
     (('f', 'i'), 160),
     (('z', '<E>'), 160),
     (('u', '<E>'), 155),
     (('u', 'm'), 154),
     (('e', 'c'), 153),
     (('v', 'o'), 153),
     (('e', 'h'), 152),
     (('p', 'r'), 151),
     (('d', 'd'), 149),
     (('o', 'a'), 149),
     (('w', 'e'), 149),
     (('w', 'i'), 148),
     (('y', 'm'), 148),
     (('z', 'y'), 147),
     (('n', 'z'), 145),
     (('y', 'u'), 141),
     (('r', 'n'), 140),
     (('o', 'b'), 140),
     (('k', 'l'), 139),
     (('m', 'u'), 139),
     (('l', 'd'), 138),
     (('h', 'n'), 138),
     (('u', 'd'), 136),
     (('<S>', 'x'), 134),
     (('t', 'l'), 134),
     (('a', 'f'), 134),
     (('o', 'e'), 132),
     (('e', 'x'), 132),
     (('e', 'g'), 125),
     (('f', 'e'), 123),
     (('z', 'l'), 123),
     (('u', 'i'), 121),
     (('v', 'y'), 121),
     (('e', 'b'), 121),
     (('r', 'h'), 121),
     (('j', 'i'), 119),
     (('o', 't'), 118),
     (('d', 'h'), 118),
     (('h', 'm'), 117),
     (('c', 'l'), 116),
     (('o', 'o'), 115),
     (('y', 'c'), 115),
     (('o', 'w'), 114),
     (('o', 'c'), 114),
     (('f', 'r'), 114),
     (('b', '<E>'), 114),
     (('m', 'b'), 112),
     (('z', 'o'), 110),
     (('i', 'b'), 110),
     (('i', 'u'), 109),
     (('k', 'r'), 109),
     (('g', '<E>'), 108),
     (('y', 'v'), 106),
     (('t', 'z'), 105),
     (('b', 'o'), 105),
     (('c', 'y'), 104),
     (('y', 't'), 104),
     (('u', 'b'), 103),
     (('u', 'c'), 103),
     (('x', 'a'), 103),
     (('b', 'l'), 103),
     (('o', 'y'), 103),
     (('x', 'i'), 102),
     (('i', 'f'), 101),
     (('r', 'c'), 99),
     (('c', '<E>'), 97),
     (('m', 'r'), 97),
     (('n', 'u'), 96),
     (('o', 'p'), 95),
     (('i', 'h'), 95),
     (('k', 's'), 95),
     (('l', 's'), 94),
     (('u', 'k'), 93),
     (('<S>', 'q'), 92),
     (('d', 'u'), 92),
     (('s', 'm'), 90),
     (('r', 'k'), 90),
     (('i', 'x'), 89),
     (('v', '<E>'), 88),
     (('y', 'k'), 86),
     (('u', 'w'), 86),
     (('g', 'u'), 85),
     (('b', 'y'), 83),
     (('e', 'p'), 83),
     (('g', 'o'), 83),
     (('s', 'k'), 82),
     (('u', 't'), 82),
     (('a', 'p'), 82),
     (('e', 'f'), 82),
     (('i', 'i'), 82),
     (('r', 'v'), 80),
     (('f', '<E>'), 80),
     (('t', 'u'), 78),
     (('y', 'z'), 78),
     (('<S>', 'u'), 78),
     (('l', 't'), 77),
     (('r', 'g'), 76),
     (('c', 'r'), 76),
     (('i', 'j'), 76),
     (('w', 'y'), 73),
     (('z', 'u'), 73),
     (('l', 'v'), 72),
     (('h', 't'), 71),
     (('j', '<E>'), 71),
     (('x', 't'), 70),
     (('o', 'i'), 69),
     (('e', 'u'), 69),
     (('o', 'k'), 68),
     (('b', 'd'), 65),
     (('a', 'o'), 63),
     (('p', 'i'), 61),
     (('s', 'c'), 60),
     (('d', 'l'), 60),
     (('l', 'm'), 60),
     (('a', 'q'), 60),
     (('f', 'o'), 60),
     (('p', 'o'), 59),
     (('n', 'k'), 58),
     (('w', 'n'), 58),
     (('u', 'h'), 58),
     (('e', 'j'), 55),
     (('n', 'v'), 55),
     (('s', 'r'), 55),
     (('o', 'z'), 54),
     (('i', 'p'), 53),
     (('l', 'b'), 52),
     (('i', 'q'), 52),
     (('w', '<E>'), 51),
     (('m', 'c'), 51),
     (('s', 'p'), 51),
     (('e', 'w'), 50),
     (('k', 'u'), 50),
     (('v', 'r'), 48),
     (('u', 'g'), 47),
     (('o', 'x'), 45),
     (('u', 'z'), 45),
     (('z', 'z'), 45),
     (('j', 'h'), 45),
     (('b', 'u'), 45),
     (('o', 'g'), 44),
     (('n', 'r'), 44),
     (('f', 'f'), 44),
     (('n', 'j'), 44),
     (('z', 'h'), 43),
     (('c', 'c'), 42),
     (('r', 'b'), 41),
     (('x', 'o'), 41),
     (('b', 'h'), 41),
     (('p', 'p'), 39),
     (('x', 'l'), 39),
     (('h', 'v'), 39),
     (('b', 'b'), 38),
     (('m', 'p'), 38),
     (('x', 'x'), 38),
     (('u', 'v'), 37),
     (('x', 'e'), 36),
     (('w', 'o'), 36),
     (('c', 't'), 35),
     (('z', 'm'), 35),
     (('t', 's'), 35),
     (('m', 's'), 35),
     (('c', 'u'), 35),
     (('o', 'f'), 34),
     (('u', 'x'), 34),
     (('k', 'w'), 34),
     (('p', '<E>'), 33),
     (('g', 'l'), 32),
     (('z', 'r'), 32),
     (('d', 'n'), 31),
     (('g', 't'), 31),
     (('g', 'y'), 31),
     (('h', 's'), 31),
     (('x', 's'), 31),
     (('g', 's'), 30),
     (('x', 'y'), 30),
     (('y', 'g'), 30),
     (('d', 'm'), 30),
     (('d', 's'), 29),
     (('h', 'k'), 29),
     (('y', 'x'), 28),
     (('q', '<E>'), 28),
     (('g', 'n'), 27),
     (('y', 'b'), 27),
     (('g', 'w'), 26),
     (('n', 'h'), 26),
     (('k', 'n'), 26),
     (('g', 'g'), 25),
     (('d', 'g'), 25),
     (('l', 'c'), 25),
     (('r', 'j'), 25),
     (('w', 'u'), 25),
     (('l', 'k'), 24),
     (('m', 'd'), 24),
     (('s', 'w'), 24),
     (('s', 'n'), 24),
     (('h', 'd'), 24),
     (('w', 'h'), 23),
     (('y', 'j'), 23),
     (('y', 'y'), 23),
     (('r', 'z'), 23),
     (('d', 'w'), 23),
     (('w', 'r'), 22),
     (('t', 'n'), 22),
     (('l', 'f'), 22),
     (('y', 'h'), 22),
     (('r', 'w'), 21),
     (('s', 'b'), 21),
     (('m', 'n'), 20),
     (('f', 'l'), 20),
     (('w', 's'), 20),
     (('k', 'k'), 20),
     (('h', 'z'), 20),
     (('g', 'd'), 19),
     (('l', 'h'), 19),
     (('n', 'm'), 19),
     (('x', 'z'), 19),
     (('u', 'f'), 19),
     (('f', 't'), 18),
     (('l', 'r'), 18),
     (('p', 't'), 17),
     (('t', 'c'), 17),
     (('k', 't'), 17),
     (('d', 'v'), 17),
     (('u', 'p'), 16),
     (('p', 'l'), 16),
     (('l', 'w'), 16),
     (('p', 's'), 16),
     (('o', 'j'), 16),
     (('r', 'q'), 16),
     (('y', 'p'), 15),
     (('l', 'p'), 15),
     (('t', 'v'), 15),
     (('r', 'p'), 14),
     (('l', 'n'), 14),
     (('e', 'q'), 14),
     (('f', 'y'), 14),
     (('s', 'v'), 14),
     (('u', 'j'), 14),
     (('v', 'l'), 14),
     (('q', 'a'), 13),
     (('u', 'y'), 13),
     (('q', 'i'), 13),
     (('w', 'l'), 13),
     (('p', 'y'), 12),
     (('y', 'f'), 12),
     (('c', 'q'), 11),
     (('j', 'r'), 11),
     (('n', 'w'), 11),
     (('n', 'f'), 11),
     (('t', 'w'), 11),
     (('m', 'z'), 11),
     (('u', 'o'), 10),
     (('f', 'u'), 10),
     (('l', 'z'), 10),
     (('h', 'w'), 10),
     (('u', 'q'), 10),
     (('j', 'y'), 10),
     (('s', 'z'), 10),
     (('s', 'd'), 9),
     (('j', 'l'), 9),
     (('d', 'j'), 9),
     (('k', 'm'), 9),
     (('r', 'f'), 9),
     (('h', 'j'), 9),
     (('v', 'n'), 8),
     (('n', 'b'), 8),
     (('i', 'w'), 8),
     (('h', 'b'), 8),
     (('b', 's'), 8),
     (('w', 't'), 8),
     (('w', 'd'), 8),
     (('v', 'v'), 7),
     (('v', 'u'), 7),
     (('j', 's'), 7),
     (('m', 'j'), 7),
     (('f', 's'), 6),
     (('l', 'g'), 6),
     (('l', 'j'), 6),
     (('j', 'w'), 6),
     (('n', 'x'), 6),
     (('y', 'q'), 6),
     (('w', 'k'), 6),
     (('g', 'm'), 6),
     (('x', 'u'), 5),
     (('m', 'h'), 5),
     (('m', 'l'), 5),
     (('j', 'm'), 5),
     (('c', 's'), 5),
     (('j', 'v'), 5),
     (('n', 'p'), 5),
     (('d', 'f'), 5),
     (('x', 'd'), 5),
     (('z', 'b'), 4),
     (('f', 'n'), 4),
     (('x', 'c'), 4),
     (('m', 't'), 4),
     (('t', 'm'), 4),
     (('z', 'n'), 4),
     (('z', 't'), 4),
     (('p', 'u'), 4),
     (('c', 'z'), 4),
     (('b', 'n'), 4),
     (('z', 's'), 4),
     (('f', 'w'), 4),
     (('d', 't'), 4),
     (('j', 'd'), 4),
     (('j', 'c'), 4),
     (('y', 'w'), 4),
     (('v', 'k'), 3),
     (('x', 'w'), 3),
     (('t', 'j'), 3),
     (('c', 'j'), 3),
     (('q', 'w'), 3),
     (('g', 'b'), 3),
     (('o', 'q'), 3),
     (('r', 'x'), 3),
     (('d', 'c'), 3),
     (('g', 'j'), 3),
     (('x', 'f'), 3),
     (('z', 'w'), 3),
     (('d', 'k'), 3),
     (('u', 'u'), 3),
     (('m', 'v'), 3),
     (('c', 'x'), 3),
     (('l', 'q'), 3),
     (('p', 'b'), 2),
     (('t', 'g'), 2),
     (('q', 's'), 2),
     (('t', 'x'), 2),
     (('f', 'k'), 2),
     (('b', 't'), 2),
     (('j', 'n'), 2),
     (('k', 'c'), 2),
     (('z', 'k'), 2),
     (('s', 'j'), 2),
     (('s', 'f'), 2),
     (('z', 'j'), 2),
     (('n', 'q'), 2),
     (('f', 'z'), 2),
     (('h', 'g'), 2),
     (('w', 'w'), 2),
     (('k', 'j'), 2),
     (('j', 'k'), 2),
     (('w', 'm'), 2),
     (('z', 'c'), 2),
     (('z', 'v'), 2),
     (('w', 'f'), 2),
     (('q', 'm'), 2),
     (('k', 'z'), 2),
     (('j', 'j'), 2),
     (('z', 'p'), 2),
     (('j', 't'), 2),
     (('k', 'b'), 2),
     (('m', 'w'), 2),
     (('h', 'f'), 2),
     (('c', 'g'), 2),
     (('t', 'f'), 2),
     (('h', 'c'), 2),
     (('q', 'o'), 2),
     (('k', 'd'), 2),
     (('k', 'v'), 2),
     (('s', 'g'), 2),
     (('z', 'd'), 2),
     (('q', 'r'), 1),
     (('d', 'z'), 1),
     (('p', 'j'), 1),
     (('q', 'l'), 1),
     (('p', 'f'), 1),
     (('q', 'e'), 1),
     (('b', 'c'), 1),
     (('c', 'd'), 1),
     (('m', 'f'), 1),
     (('p', 'n'), 1),
     (('w', 'b'), 1),
     (('p', 'c'), 1),
     (('h', 'p'), 1),
     (('f', 'h'), 1),
     (('b', 'j'), 1),
     (('f', 'g'), 1),
     (('z', 'g'), 1),
     (('c', 'p'), 1),
     (('p', 'k'), 1),
     (('p', 'm'), 1),
     (('x', 'n'), 1),
     (('s', 'q'), 1),
     (('k', 'f'), 1),
     (('m', 'k'), 1),
     (('x', 'h'), 1),
     (('g', 'f'), 1),
     (('v', 'b'), 1),
     (('j', 'p'), 1),
     (('g', 'z'), 1),
     (('v', 'd'), 1),
     (('d', 'b'), 1),
     (('v', 'h'), 1),
     (('h', 'h'), 1),
     (('g', 'v'), 1),
     (('d', 'q'), 1),
     (('x', 'b'), 1),
     (('w', 'z'), 1),
     (('h', 'q'), 1),
     (('j', 'b'), 1),
     (('x', 'm'), 1),
     (('w', 'g'), 1),
     (('t', 'b'), 1),
     (('z', 'x'), 1)]




```python
# easier to store this information in a 2D array
# row is the first char, column is the second char
# hence, the value will show how ofter the second follows the first
import torch
```


```python
a = torch.zeros((3, 5), dtype=torch.int32)
a
```




    tensor([[0, 0, 0, 0, 0],
            [0, 0, 0, 0, 0],
            [0, 0, 0, 0, 0]], dtype=torch.int32)




```python
a.dtype
```




    torch.int32




```python
a[1, 3] = 1
a
```




    tensor([[0, 0, 0, 0, 0],
            [0, 0, 0, 1, 0],
            [0, 0, 0, 0, 0]], dtype=torch.int32)




```python
# for our use case, we have 26 alphabets + 2 special markers for start and end, hence 28 x 28 size
N = torch.zeros((28, 28), dtype=torch.int32)
```


```python
# creating a lookup table
chars = sorted(list(set(''.join(words))))
stoi = {s:i for i,s in enumerate(chars)} # s to i
stoi['<S>'] = 26
stoi['<E>'] = 27
stoi
```




    {'a': 0,
     'b': 1,
     'c': 2,
     'd': 3,
     'e': 4,
     'f': 5,
     'g': 6,
     'h': 7,
     'i': 8,
     'j': 9,
     'k': 10,
     'l': 11,
     'm': 12,
     'n': 13,
     'o': 14,
     'p': 15,
     'q': 16,
     'r': 17,
     's': 18,
     't': 19,
     'u': 20,
     'v': 21,
     'w': 22,
     'x': 23,
     'y': 24,
     'z': 25,
     '<S>': 26,
     '<E>': 27}




```python
for w in words:
    chs = ['<S>'] + list(w) + ['<E>']
    for ch1, ch2 in zip(chs, chs[1:]):
        ix1 = stoi[ch1]
        ix2 = stoi[ch2]
        N[ix1, ix2] += 1
```


```python
import matplotlib.pyplot as plt
plt.imshow(N)
```


    ---------------------------------------------------------------------------

    NameError                                 Traceback (most recent call last)

    Cell In[3], line 2
          1 import matplotlib.pyplot as plt
    ----> 2 plt.imshow(N)


    NameError: name 'N' is not defined



```python
# for even better visualization
itos = {i:s for s,i in stoi.items()}
itos
```




    {0: 'a',
     1: 'b',
     2: 'c',
     3: 'd',
     4: 'e',
     5: 'f',
     6: 'g',
     7: 'h',
     8: 'i',
     9: 'j',
     10: 'k',
     11: 'l',
     12: 'm',
     13: 'n',
     14: 'o',
     15: 'p',
     16: 'q',
     17: 'r',
     18: 's',
     19: 't',
     20: 'u',
     21: 'v',
     22: 'w',
     23: 'x',
     24: 'y',
     25: 'z',
     26: '<S>',
     27: '<E>'}




```python
plt.figure(figsize=(16,16))
plt.imshow(N, cmap='Blues')
for i in range(28):
    for j in range(28):
        chstr = itos[i] + itos[j]
        plt.text(j, i, chstr, ha="center", va="bottom", color='gray')
        plt.text(j, i, N[i, j].item(), ha="center", va="top", color='gray')
plt.axis('off');
```


    
![png](output_17_0.png)
    



```python
# we are wasting space here, not very efficient. 
# nothing is after <E> and nothing is really before <S>
# and hence 1 row and 1 column is all 0s
# we will start by having only 1 special token, instead of 2
```


```python
N = torch.zeros((27, 27), dtype=torch.int32)
```


```python
chars = sorted(list(set(''.join(words))))
stoi = {s:i+1 for i,s in enumerate(chars)} # s to i
stoi['.'] = 0 # special chars feel better at the top.
itos = {i:s for s,i in stoi.items()}
stoi
```




    {'a': 1,
     'b': 2,
     'c': 3,
     'd': 4,
     'e': 5,
     'f': 6,
     'g': 7,
     'h': 8,
     'i': 9,
     'j': 10,
     'k': 11,
     'l': 12,
     'm': 13,
     'n': 14,
     'o': 15,
     'p': 16,
     'q': 17,
     'r': 18,
     's': 19,
     't': 20,
     'u': 21,
     'v': 22,
     'w': 23,
     'x': 24,
     'y': 25,
     'z': 26,
     '.': 0}




```python
for w in words:
    chs = ['.'] + list(w) + ['.']
    for ch1, ch2 in zip(chs, chs[1:]):
        ix1 = stoi[ch1]
        ix2 = stoi[ch2]
        N[ix1, ix2] += 1
```


```python
plt.figure(figsize=(16,16))
plt.imshow(N, cmap='Blues')
for i in range(27):
    for j in range(27):
        chstr = itos[i] + itos[j]
        plt.text(j, i, chstr, ha="center", va="bottom", color='gray')
        plt.text(j, i, N[i, j].item(), ha="center", va="top", color='gray')
plt.axis('off');
```


    
![png](output_22_0.png)
    



```python
N[0]
```




    tensor([   0, 4410, 1306, 1542, 1690, 1531,  417,  669,  874,  591, 2422, 2963,
            1572, 2538, 1146,  394,  515,   92, 1639, 2055, 1308,   78,  376,  307,
             134,  535,  929], dtype=torch.int32)




```python
# need to calculate probabilities
p = N[0].float()
# creating probablity distribution
p = p / p.sum()
p
```




    tensor([0.0000, 0.1377, 0.0408, 0.0481, 0.0528, 0.0478, 0.0130, 0.0209, 0.0273,
            0.0184, 0.0756, 0.0925, 0.0491, 0.0792, 0.0358, 0.0123, 0.0161, 0.0029,
            0.0512, 0.0642, 0.0408, 0.0024, 0.0117, 0.0096, 0.0042, 0.0167, 0.0290])




```python
g = torch.Generator().manual_seed(2147483647)
p = torch.rand(3, generator=g)
p = p / p.sum()
p
```




    tensor([0.6064, 0.3033, 0.0903])




```python
torch.multinomial(p, num_samples=20, replacement=True, generator=g)
```




    tensor([ 0, 14, 22,  4,  5, 18,  0, 18, 14, 20,  0, 19, 14, 12,  0, 13, 26, 13,
            14, 12])




```python
# need to calculate probabilities
p = N[0].float()
# creating probablity distribution
p = p / p.sum()
g = torch.Generator().manual_seed(2147483647)
ix = torch.multinomial(p, num_samples=1, replacement=True, generator=g).item()
print(ix)
print(itos[ix])
```

    3
    c



```python
P = (N+1).float() # 1 is added here to ensure there is no 0 in our probability matrix P. called model smoothing.
# P = P / P.sum(1, keepdim=True) is slower than inplace division - 
P /= P.sum(1, keepdim=True) # can we do this division?
# is it possible to take a 27x27 array and divide it by 27x1
# 27, 27
# 27,  1
# answered by - brodcasting semantics in torch https://docs.pytorch.org/docs/stable/notes/broadcasting.html
# this broadcasting rule is extremely important cause fo how p.sum behaves with keepdim being True vs False
# very common source of bug
P[0]
```




    tensor([3.1192e-05, 1.3759e-01, 4.0767e-02, 4.8129e-02, 5.2745e-02, 4.7785e-02,
            1.3038e-02, 2.0898e-02, 2.7293e-02, 1.8465e-02, 7.5577e-02, 9.2452e-02,
            4.9064e-02, 7.9195e-02, 3.5777e-02, 1.2321e-02, 1.6095e-02, 2.9008e-03,
            5.1154e-02, 6.4130e-02, 4.0830e-02, 2.4641e-03, 1.1759e-02, 9.6070e-03,
            4.2109e-03, 1.6719e-02, 2.9008e-02])




```python
# trying to do the entire loop, first char, then second and so on
g = torch.Generator().manual_seed(2147483647)

for i in range(5):
    out = []
    ix = 0
    while True:
        p = P[ix]
        # p = N[ix].float()
        # p = p / p.sum()
        ix = torch.multinomial(p, num_samples=1, replacement=True, generator=g).item()
        #print(itos[ix])
        out.append(itos[ix])
        if ix == 0:
            break
    print(''.join(out))
```

    cexze.
    momasurailezitynn.
    konimittain.
    llayn.
    ka.



```python
# loss computation like we did in micrograd
# log(a*b*c) = log(a) + log(b) + log(c)
log_likelihood = 0.0
n = 0

for w in ["andrejq"]: # for a random word
# for w in words:
    chs = ['.'] + list(w) + ['.']
    for ch1, ch2 in zip(chs, chs[1:]):
        ix1 = stoi[ch1]
        ix2 = stoi[ch2]
        prob = P[ix1, ix2]
        logprob = torch.log(prob) # for convenience
        log_likelihood += logprob
        n += 1
        print(f'{ch1}{ch2}: {prob:.4f} {logprob:.4f}')

print(log_likelihood)
neg_log_likelihood = -log_likelihood
print(neg_log_likelihood) # more efficient as it gets to 0
# another convenient thing people like to do is to make it an avg instead of sum
print(neg_log_likelihood/n) # this is the quality of the model. the lower it is, the better off we are.
```

    .a: 0.1376 -1.9835
    an: 0.1604 -1.8302
    nd: 0.0384 -3.2594
    dr: 0.0770 -2.5646
    re: 0.1334 -2.0143
    ej: 0.0027 -5.9004
    jq: 0.0003 -7.9817
    q.: 0.0970 -2.3331
    tensor(-27.8672)
    tensor(27.8672)
    tensor(3.4834)



```python
# alternate approach
# biagram via neural network framework
# outcome will be super close to what we have above
# gradient based optimization to tune the weights so that the NN is correctly predicting the prob for next character
```


```python
# create the training set of all the biagrams (x,y)
xs, ys = [], []

for w in words[:1]:
    chs = ['.'] + list(w) + ['.']
    for ch1, ch2 in zip(chs, chs[1:]):
        ix1 = stoi[ch1]
        ix2 = stoi[ch2]
        print(ch1, ch2)
        xs.append(ix1)
        ys.append(ix2)

xs = torch.tensor(xs)
ys = torch.tensor(ys)
```

    . e
    e m
    m m
    m a
    a .



```python
xs
```




    tensor([ 0,  5, 13, 13,  1])




```python
ys
```




    tensor([ 5, 13, 13,  1,  0])




```python
# now thinking about how we can plug this in a NN, we can't throw these integers to a NN
# we encode integers - one hot encoding
# for example for the integer 13 - we create a vector with all elements as 0 but the 13th which we make to a 1
# then we can feed this entire vector to the NN
import torch.nn.functional as F
xenc = F.one_hot(xs, num_classes=27).float()
xenc
```




    tensor([[1., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.,
             0., 0., 0., 0., 0., 0., 0., 0., 0.],
            [0., 0., 0., 0., 0., 1., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.,
             0., 0., 0., 0., 0., 0., 0., 0., 0.],
            [0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 1., 0., 0., 0., 0.,
             0., 0., 0., 0., 0., 0., 0., 0., 0.],
            [0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 1., 0., 0., 0., 0.,
             0., 0., 0., 0., 0., 0., 0., 0., 0.],
            [0., 1., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0., 0.,
             0., 0., 0., 0., 0., 0., 0., 0., 0.]])




```python
xenc.shape
```




    torch.Size([5, 27])




```python
plt.imshow(xenc)
```




    <matplotlib.image.AxesImage at 0x10ee69160>




    
![png](output_37_1.png)
    



```python
xenc.dtype
```




    torch.float32




```python
#putting everything together
```


```python
# create the training set of all the biagrams (x,y)
xs, ys = [], []

for w in words:
    chs = ['.'] + list(w) + ['.']
    for ch1, ch2 in zip(chs, chs[1:]):
        ix1 = stoi[ch1]
        ix2 = stoi[ch2]
        xs.append(ix1)
        ys.append(ix2)

xs = torch.tensor(xs)
ys = torch.tensor(ys)
num = xs.nelement()
print('number of examples: ', num)
```

    number of examples:  228146



```python
#construct our first neuron
g = torch.Generator().manual_seed(2147483647)
W = torch.randn((27,27), generator=g, requires_grad=True) # randomly generate 27 neuron's weights. each neuron receives 27 inputs
```


```python
for k in range(100):
    # forward pass
    xenc = F.one_hot(xs, num_classes=27).float() # one hot encoding input to the NN
    # (5, 27) @ (27, 27) -> (5, 27)
    # matrix multiplication for all the inputs and all the neurons of this first layer, in parallel.
    logits = xenc @ W # log-counts, also called as logits. Predict log-counts
    # exp gives us an equivalent of counts that we see above. or log counts and exp of those log counts.
    counts = logits.exp() # equivalent of the N array
    probs = counts / counts.sum(1, keepdims=True)
    #the last 2 lines are also called together as the softmax
    # loss is negative average log likelihood
    loss = -probs[torch.arange(num), ys].log().mean()
    # print(loss.item())
    
    # backward pass
    W.grad = None
    loss.backward()
    
    #update
    W.data += -100 * W.grad
```


```python
# sample from the NN
g = torch.Generator().manual_seed(2147483647)

for i in range(5):
    out = []
    ix = 0
    while True:
        xenc = F.one_hot(torch.tensor([ix]), num_classes=27).float()
        logits = xenc @ W
        counts = logits.exp()
        p = counts / counts.sum(1, keepdims=True)

        ix = torch.multinomial(p, num_samples=1, replacement=True, generator=g).item()
        out.append(itos[ix])
        if ix == 0:
            break
    print(''.join(out))
```

    cexze.
    momanurailezitynnelllimittain.
    llayn.
    kanar.
    staiyaubrtthrigotai.



```python

```
