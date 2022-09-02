https://gogo.mn/r/101115   MNS 5217:2003

```
0  1   2  3  4  5  6  7  8  9  10  11  12  13  14  15  16  17  18  19  20  21  22  23  24  25  26  27  28    29  30  31  32  33  34

А  Э   И  О  У  Ө  Ү  Н  М  Л  В   П   Ф   К   Х   Г   С   Ш   Т   Д   Ц   Ч   З   Ж   Й   Р   Б   Е    Ё     Щ   Ъ   Ы   Ь   Ю   Я

A  E   I  O  U  Ö  Ü  N  M  L  V   P   F   K  Kh   G   S   Sh  T   D  Ts   Ch  Z   J   I   R   B   Ye  Yo    Sh   I   Y   I  Yu  Ya

а  э   и  о  у  ө  ү  н  м  л  в   п   ф   к   х   г   с   ш   т   д   ц   ч   з   ж   й   р   б   е    ё     щ   ъ   ы   ь   ю   я

a  e   i  o  u  ö  ü  n  m  l  v   p   f   k  kh   g   s   sh  t   d  ts   ch  z   j   i   r   b   ye  yo    sh   i   y   i  yu  ya

1 33  10 16 22 17 23 15 14 13  3  18  24  12  25   4  20   28 21   5  26   27  9   8  11   19  2   6    7    29  30  31  32  34  35
```




reference:

v0 version

![image](https://user-images.githubusercontent.com/12607834/188209811-d842605e-eeef-4355-ae6a-e7b6692912b0.png)



```python
from tabulate import tabulate
from collections import OrderedDict

# russian
rs = [
    u"А", u"A", u"а", u"a",
    u"Б", u"B", u"б", u"b",
    u"В", u"V", u"в", u"v",
    u"Г", u"G", u"г", u"g",
    u"Д", u"D", u"д", u"d",
    u"Е", u"E", u"е", u"e",
    u"Ё", u"YO", u"ё", u"yo",
    u"Ж", u"ZH", u"ж", u"zh",
    u"З", u"Z", u"з", u"z",
    u"И", u"I", u"и", u"i",
    u"Й", u"J", u"й", u"j",
    u"К", u"K", u"к", u"k",
    u"Л", u"L", u"л", u"l",
    u"М", u"M", u"м", u"m",
    u"Н", u"N", u"н", u"n",
    u"О", u"O", u"о", u"o",
    u"П", u"P", u"п", u"p",
    u"Р", u"R", u"р", u"r",
    u"С", u"S", u"с", u"s",
    u"Т", u"T", u"т", u"t",
    u"У", u"U", u"у", u"u",
    u"Ф", u"F", u"ф", u"f",
    u"Х", u"H", u"х", u"h",
    u"Ц", u"C", u"ц", u"c",
    u"Ч", u"CH", u"ч", u"ch",
    u"Ш", u"SH", u"ш", u"sh",
    u"Щ", u"SZ", u"щ", u"sz",
    u"Ъ", u"#", u"ъ", u"#",
    u"Ы", u"Y", u"ы", u"y",
    u"Ь", u"'", u"ь", u"'",
    u"Э", u"EH", u"э", u"eh",
    u"Ю", u"JU", u"ю", u"ju",
    u"Я", u"JA", u"я", u"ja",
]

rc_rl_dict = OrderedDict([(rs[i*2], rs[i*2+1]) for i in range(len(rs) // 2)])
rc_upper_rc_lower_dict = OrderedDict([(rs[i*4], rs[i*4 + 2]) for i in range(len(rs) // 4)])


# existing upper letter list
u_cyr_str = "А 	Э 	И 	О 	У 	Ө 	Ү 	Н 	М 	Л 	В 	П 	Ф 	К 	Х 	Г 	С 	Ш 	Т 	Д 	Ц 	Ч 	З 	Ж 	Й 	Р 	Х"
u_lat_str = "A 	E 	I 	O 	U 	Ö 	Ü 	N 	M 	L 	B 	P 	F 	K 	X 	G 	S 	Sh 	T 	D 	C 	Ch 	Z 	J 	Y 	R 	H"

m_cyr_upper_letters = u_cyr_str.split()
m_lat_upper_letters = u_lat_str.split()

print(m_cyr_upper_letters)
print(m_lat_upper_letters)
print(f"{len(m_cyr_upper_letters)}  {len(m_lat_upper_letters)}")

# infer lower letter list
m_cyr_lower_letters_0 = [rc_upper_rc_lower_dict.get(l, "Ø") for l in m_cyr_upper_letters]
m_lat_lower_letters_0 = [rc_rl_dict.get(rc_upper_rc_lower_dict.get(l, "Ø"), "Ø") for l in m_cyr_upper_letters]

print(m_cyr_lower_letters_0)
print(m_lat_lower_letters_0)

s = tabulate([list(range(len(m_cyr_upper_letters))),
              m_cyr_upper_letters, m_lat_upper_letters, m_cyr_lower_letters_0, m_lat_lower_letters_0])
print(s)

```


