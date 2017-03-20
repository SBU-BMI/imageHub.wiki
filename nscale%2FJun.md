# From GitHub repository [SBU-BMI/nscale](https://github.com/SBU-BMI/nscale):

## Pages 4 and 5 of [DESCRIPTION\_OF\_OPERATIONS\_nscale_library.doc](https://github.com/SBU-BMI/nscale/blob/master/DESCRIPTION_OF_OPERATIONS_nscale_library.doc):


The feature extraction phase calculates informative, quantitative descriptors from individual segmented objects...

Namely, the 74 features we calculate for each of the segmented object are:

#### (Features calculated based on nucleus and grayscale channel as input)

```
1)Area
2)Perimeter
3)Eccentricity
4)Circularity
5)MajorAxis
6)MinorAxis
7)ExtentRatio
8)MeanPixelIntensity
9)MaxPixelIntensity
10)MinPixelIntensity
11)StdPixelIntensity
12)EntropyPixelIntensity
13)EnergyPixelIntensity
14)SkewnessPixelIntensity
15)KurtosisPixelIntensity
16)MeanGradient
17)StdGradient
18)EntropyGradient
19)EnergyGradient
20)SkewnessGradient
21)KurtosisGradient
22)CannyArea
23)MeanCanny
```

#### (Features calculated for cytoplasm, using grayscale channel as input)  

```
24)MeanPixelIntensity
25)MedianPixelIntensity-MeanPixelIntensity
26)MaxPixelIntensity
27)MinPixelIntensity
28)StdPixelIntensity
29)EntropyPixelIntensity
30)EnergyPixelIntensity
31)SkewnessPixelIntensity
32)KurtosisPixelIntensity
33)MeanGradient
34)StdGradient
35)EntropyGradient
36)EnergyGradient
37)SkewnessGradient
38)KurtosisGradient
39)CannyArea
40)MeanCanny
```

#### (Features calculated for cytoplasm, using Eosin channel as input)

```
41)MeanPixelIntensity
42)MedianPixelIntensity-MeanPixelIntensity
43)MaxPixelIntensity
44)MinPixelIntensity
45)StdPixelIntensity
46)EntropyPixelIntensity
47)EnergyPixelIntensity
48)SkewnessPixelIntensity
49)KurtosisPixelIntensity
50)MeanGradient
51)StdGradient
52)EntropyGradient
53)EnergyGradient
54)SkewnessGradient
55)KurtosisGradient
56)CannyArea
57)MeanCanny
```

#### (Features calculated for cytoplasm, using Hematoxylin channel as input)

```
58)MeanPixelIntensity
59)MedianPixelIntensity-MeanPixelIntensity
60)MaxPixelIntensity
61)MinPixelIntensity
62)StdPixelIntensity
63)EntropyPixelIntensity
64)EnergyPixelIntensity
65)SkewnessPixelIntensity
66)KurtosisPixelIntensity
67)MeanGradient
68)StdGradient
69)EntropyGradient
70)EnergyGradient
71)SkewnessGradient
72)KurtosisGradient
73)CannyArea
74)MeanCanny
```