# General
Based on [Thecks post](http://sacredduty.net/2012/09/14/avoidance-diminishing-returns-in-mop-followup/) at sacredduty.net and [Whitetooths original work](http://elitistjerks.com/f15/t29453-combat_ratings_level_85_cataclysm/) on diminishing returns, the data used by chardev to ascertain the level dependent base stats was examined again, to determine the level dependent values for parry per strength and dodge per agility. Furthermore some of the missing values for the parameters c and k were deduced.

## The Formula

Formula 1:

![d=u+\frac{b}{q}+\left(\frac{1}{c}+\frac{k}{\frac{t-b}{q}+r}\right)^{-1}](http://latex.codecogs.com/gif.latex?d=u+\\frac{b}{q}+\\left(\\frac{1}{c}+\\frac{k}{\\frac{t-b}{q}+r}\\right\)^{-1})
```none
d ... diminished chance (dodge/parry)
u ... undiminished chance: base chance + spell effects
b ... base value of the stat (agility/strength)
q ... stat required for 1%
c ... hard cap (t -> inf => d -> c)
k ... scaling factor
t ... value of stat (total agility/strength)
r ... chance from rating
```

If `r=0` and `t=b` the formula can be calculated using the following formula.

Formula 2:

![d=u+\frac{b}{q}](http://latex.codecogs.com/gif.latex?d=u+\\frac{b}{q})

### q
The parameter q is the conversion factor from stat (agility or strength) to chance (dodge or parry). The parameter depends on the characters level and the avoidance stat (dodge/parry).

The easiest way to calculate `q` is to use a naked and unspecced character of the desired level. The simplified formula can be transposed to

![q=\frac{b}{d-u}](http://latex.codecogs.com/gif.latex?q=\\frac{b}{d-u}),

yielding the amount of the stat, required for 1% of the avoidance stat.

As this calculation requires the character to be naked and unspecced it is not applicable in all circumstances. However it yields an initial q that is later on used to calculate k and c. Once k and c are available, q may be calculated for any character by properly solving formula 1 for q.

### k
The scaling factor k can be determined by rearranging the formula for `c` for a character 1 and replacing the `c` in the formula for a character B. This yields the equation below.

![k=\frac{D_2-D_1}{A_1-A_2}(A_1*A_2)](http://latex.codecogs.com/gif.latex?k=\\frac{D_2-D_1}{A_1-A_2}(A_1*A_2\))

with   

![A_n=\frac{t_n-b_n}{q}](http://latex.codecogs.com/gif.latex?A_n=\\frac{t_n-b_n}{q})

![D_n=\frac{1}{d_n-u_n-\frac{b_n}{q}}](http://latex.codecogs.com/gif.latex?D_n=\\frac{1}{d_n-u_n-\\frac{b_n}{q}})

### c

After calculating q and k, c can be calculated by putting all values for one character into the formula.

# Values used by chardev
See `DIMINISHING_CD`, `DIMINISHING_CP` and `DIMINISHING_K`: [website\public\js\common\Globals.js](https://github.com/chardev/chardev10/blob/master/website/public/js/common/Globals.js)
## Scaling Factor

```none
    Warrior      0.9560
    Paladin      0.8860
    Hunter       0.9880
    Rogue        0.9880 
    Priest       0.9560        values btw 0.9673 and 0.9676
    Deathknight  0.9560
    Shaman       0.9880
    Mage         0.9830        values btw 0.9669 and 0.9676
    Warlock      0.9830
    Monk         1.4220
    Druid        1.2220
```

The values for priests, mages and warlocks were not adjusted as the data was inconclusive, the old pre-MoP values are used. The same holds true for the dodge cap.

## Dodge Cap
```none
    Warrior      90.6425 
    Paladin      66.5674 
    Hunter       145.560408
    Rogue        145.560408
    Priest       66.5674       no conclusive result
    Deathknight  90.6425       same as warrior
    Shaman       145.560408 
    Mage         150.375940    no conclusive result
    Warlock      150.375940    no conclusive result
    Monk         501.25
    Druid        150.375940
```

## Parry Cap
```none
    Warrior      237.186 
    Paladin      237.186
    Hunter       n/a
    Rogue        145.560408
    Priest       n/a
    Deathknight  237.186
    Shaman       145.560408 
    Mage         n/a
    Warlock      n/a
    Monk         n/a
    Druid        n/a
```

## Parry per Strength

### Warrior / Paladin / Deathknight
```none
10	0.194192
11	0.187000
12	0.187000
13	0.180321
14	0.180321
15	0.168300
16	0.168300
17	0.162871
18	0.157781
19	0.157781
20	0.140250
21	0.140250
22	0.136459
23	0.132868
24	0.132868
25	0.126225
26	0.126225
27	0.123146
28	0.120213
29	0.120214
30	0.109761
31	0.107426
32	0.107426
33	0.105188
34	0.103041
35	0.100980
36	0.099000
37	0.097096
38	0.097096
39	0.095264
40	0.088579
41	0.087052
42	0.087052
43	0.085576
44	0.084150
45	0.081435
46	0.080143
47	0.080143
48	0.078891
49	0.077677
50	0.073081
51	0.072129
52	0.071051
53	0.070084
54	0.070047
55	0.068230
56	0.067257
57	0.066400
58	0.065508
59	0.064664
60	0.061495
61	0.059691
62	0.058929
63	0.056911
64	0.055821
65	0.054698
66	0.053754
67	0.052888
68	0.051482
69	0.050669
70	0.049898
71	0.046399
72	0.043136
73	0.040091
74	0.037265
75	0.034674
76	0.032183
77	0.029918
78	0.027816
79	0.025848
80	0.024015
81	0.016866
82	0.011848
83	0.008322
84	0.005844
85	0.004103
86	0.003131
87	0.002381
88	0.001813
89	0.001381
90	0.001051
```