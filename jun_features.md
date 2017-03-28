_Text in italics = layman&#39;s terms, based on Friday&#39;s discussion; not MathWorks or Wikipedia._



From: MathWorks Documentation — [regionprops](https://www.mathworks.com/help/images/ref/regionprops.html?requestedDomain=www.mathworks.com)

**Shape Measurements**

**&#39;Area&#39;**  Returns a scalar that specifies the actual number of pixels in the region. (This value might differ slightly from the value returned by bwarea, which weights different patterns of pixels differently.)

_Area is essentially the total number of foreground pixels that make up that object._

**&#39;Eccentricity&#39;**  Returns a scalar that specifies the eccentricity of the ellipse that has the same second-moments as the region. The eccentricity is the ratio of the distance between the foci of the ellipse and its major axis length. The value is between 0 and 1. (0 and 1 are degenerate cases. An ellipse whose eccentricity is 0 is actually a circle, while an ellipse whose eccentricity is 1 is a line segment.)

_Eccentricity is mathematically defined, here: (_ [_Wikipedia, Eccentricity_](https://en.wikipedia.org/wiki/Eccentricity_(mathematics))_)._

_There are multiple orders of eccentricity.  But this code only uses the first order, which is defined as square root of 1 minus b square over a square.  Where a and b are the long and short (major and minor) axis of an ellipse, that&#39;s &quot;fit to&quot; an object._

_Formula, according to Wikipedia:_

 ![](data:image/*;base64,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)

**&#39;Extent&#39;**  Returns a scalar that specifies the ratio of pixels in the region to pixels in the total bounding box. Computed as the Area divided by the area of the bounding box.

_Extent is defined as the ratio of the area of an object, to the area of a bounding box, containing that object._

**&#39;MajorAxisLength&#39;**  Returns a scalar that specifies the length (in pixels) of the major axis of the ellipse that has the same normalized second central moments as the region.

**&#39;MinorAxisLength&#39;**  Returns a scalar that specifies the length (in pixels) of the minor axis of the ellipse that has the same normalized second central moments as the region.

**&#39;Perimeter&#39;**

Returns a scalar that specifies the distance around the boundary of the region. regionprops computes the perimeter by calculating the distance between each adjoining pair of pixels around the border of the region. If the image contains discontiguous regions, regionprops returns unexpected results. This figure illustrates the pixels included in the perimeter calculation for this object.

_Perimeter is the total number of pixels on the perimeter._

**Pixel Value Measurements**

**&#39;MaxIntensity&#39;**  Returns a scalar that specifies the value of the pixel with the greatest intensity in the region.

**&#39;MeanIntensity&#39;**  Returns a scalar that specifies the mean of all the intensity values in the region.

_In other words, what would be the mean or average pixel intensity (how &quot;bright&quot; it is) of pixels within that object._

**&#39;MinIntensity&#39;**  Returns a scalar that specifies the value of the pixel with the lowest intensity in the region.

**&#39;StdIntensity&#39;** _= the standard deviation of pixel intensities; of all pixels of a foreground object.  Just calculate sigma_ _σ (standard deviation)__:_

fStdIntensity = **std** (pixOfInterest);



From: MATLAB Answers™ - [circularity](https://www.mathworks.com/matlabcentral/answers/85363-which-one-is-best-for-calculating-circularity)

**&#39;Circularity&#39;** _is defined as 4 times pi times area, over perimeter squared._

Circularity = (4 \* pi \* Area) ./ (Perimeter .^ 2);



From: MathWorks Documentation — [entropy](https://www.mathworks.com/help/images/ref/entropy.html)

**Entropy**

**&#39;Entropy&#39;** = a statistical measure of randomness that can be used to characterize the texture of the input image. Entropy is defined as

 -sum(p.\*log2(p))

where p contains the histogram counts returned from imhist.

_We are calculating the entropy of pixel intensities, of pixels within the object._



From: MathWorks Documentation — [energy](https://www.mathworks.com/help/images/ref/graycoprops.html)

**&#39;Energy&#39;** = Returns the sum of squared elements in the GLCM (gray-level co-occurrence matrix).

Range = [0 1]

Energy is 1 for a constant image.

The property Energy is also known as uniformity, uniformity of energy, and angular second moment.

 ![](data:image/*;base64,iVBORw0KGgoAAAANSUhEUgAAAD8AAAAnCAIAAAA3uAd+AAACc0lEQVR42u2YfXHCQBDFzwIWsIAFLGAhFmKhFrCABSxgAQuxQH+T19le93IfkBmSttk/OqFsbt++/TzC4zdL2NBv6P8q+vv9/jHKMAzT6G+3W2iQ6/X6fuh93/OA6d1u5xz45h7nBPF8PqenXC4XXn4/eqCfTic9pwB+ZA56oEeJUKQH4dWC3PNQ4h7hu/1+jwOHwyFNMv7DEe2G0bcwErpJRlKCMJFyxFFASpPCVy02cBEHuq6bwxn24hOIqigsCKbhDvSgxFuXFHKpxL0RoAKgEubk61OBcgJcA8pRihsulfLeBNrkQEu4RZtSUyZ5INCpQjVcpgaD4s56yWTTC7mDMI82oUwLwME6Ho8o96OgjwFsW57wEQX+X40VOu6t16dVewHIsJxUg5MnsUJLFclzow/Ts2YtUct1z1ggyboBKPno0APLVWGOrLhRzkKP9xxXtSqSLLsAis+8ZWQ7WAWmbCrNzZxcf52cwUaS5vEwitkWLO0qhcYfBzCu2lfQK/ot3QaOAcdf9HHYkFnHVC4ZFNxz7egLRwhxh+WtcrfIou9Gyb3gehapAuK42cXJIATuq/RwAhLnCcQ3duqQNpBJbiyj4phUczqd+TZ6bLGFchulrus/hx6nJzccM8a3lgNYVVa0lEdubCnlXl7+QszTOlf8OnqbTVVZ482wpcAn83i7127oLYVyQ04Xnw39ljkpet2J0umjEVuYwWvhPneZYhVp3NsWQ8/MipdsN9Kru/7C6GGXktVIcgVavZguj15XUjjWxSxeBnMxWRF6XYviJVs/chCQpxbJhTsmoJXlUA70mb+rLdnv2+8K27T6T+g/AftSmW71eP9xAAAAAElFTkSuQmCC)

From: MATLAB Answers™ - [energy](https://www.mathworks.com/matlabcentral/answers/114626-how-to-find-energy-of-the-image)

totalEnergy = sum(imageArray(:));

**&#39;Energy&#39;** _= Basically, the intensity distribution of all pixels within the object:_

fEnergy = sum(prob.^2);



From: MathWorks Documentation — [skewness](https://www.mathworks.com/help/stats/skewness.html)

**Skewness**

**&#39;Skewness&#39;** = a measure of the asymmetry of the data around the sample mean. If skewness is negative, the data are spread out more to the left of the mean than to the right. If skewness is positive, the data are spread out more to the right. The skewness of the normal distribution (or any perfectly symmetric distribution) is zero.

\* The skewness of a distribution is defined as

 ![](data:image/*;base64,/9j/4AAQSkZJRgABAgAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCABHAI0DASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD3+iiigAooooAKKKKACiiqlrei7uLlI0PlwOI/Mzwz4ywHsOBn1yO1AFuiiigAooooAKKrR3Qa+ltHQo6qHQ5yJFPBI9weCPp61mz+fb+KbJx5htriOSM4nYjfgMMxkYAAUjI5yfegDbooooAKKKKACiimsyopZiFVRkk8ACgB1FQQXVvdhmt54plU4YxuGwcZwcfWp6ACuF8QvbT+O7Z59Na+h0nTpLiVYo0c7nOFBDEZ4ViB713Vc9a6FqNnq+q6jFqVq0t+yHElmx8tUXaq8SDI79uSaANDTtPtdMtppbe0S2M5E80UQAAfYoIAA/2fz571S8MmdfBenTRqs1xLarPtZ9oZ3G85OD3Y881qWFvPbWUcVzcm5nGS8pXbuJJJwMnA5wBk4FZWlWtxBp0WkRXCw/Ym8mXKEs8PPllDkbSVxzg4IYdqALOh6vLrdlBfLaeTazQq6lpMtv8A4l246A8ZzzjpjBNqXVdPglaKa/tY5F4ZHmUEfUE1X0TSW0a0ktFnEluJXeBBHt8pGYttzk5xuxnjgDj1sS6Xp88rSTWNtJI3VniUk/UkUAWIpY541kikWSNuVZGBB+hFYVz4qt7ay127aBjBpT+UWDD99JtU7R6csF+tbgWK1t8RxqkUakhUXAA9gK4+08LS6n4bVZrvyxeXKanseA5WRmWQq43fMOq44wPcUAbGpSOms+HpypR5ZpIHTOSA0LuR7jMa1qxWdtBLJLDbRRySEs7ogBYnqSe9Z8kBu9dsvnLrpyM8j46yOu0D67SxPplfWtigAooooAKKKKACs7WvIk02S0uY5nt7wG2kMKliispBJwOB79s1o0UAY3hlLxNDh/tBMXZLLK5Ta0u07FcjsSiqcVQ1nRdbvNTkmsr3yoGC7V+2yx445+VRgV1FFAFDR7a6s9MigvJfNnXO5vNaTOSSPmbk8VBNb6+07mHU9NSIsdivp8jMBngEiYZOO+B9BWtRQBj/AGbxJ/0FdK/8Fkn/AMfpPsviPOf7V0rP/YMk/wDj9bNFAGP9m8Sf9BXSv/BZJ/8AH6Q2/iMDJ1bSf/BZJ/8AH6u3uo29i8EcrEzXD7IYU5aQ4ycD0A5JOAO5qlb6+LrWLjTF068We3AaUuYgqgglT9/JBxjgdfTBoArWs2uXkk0cWr6b5kJG9ZNImQjPQ4aYZHXmrX2bxJ/0FdK/8Fkn/wAfpdLs5otSvrwxzwQ3SxsYJ5Q7CQbgxGGYAY2DAP8AD0HfXoAxha+Ix/zFdJ5/6hkn/wAfp8Nvr6zoZtT014gw3qmnyKxGeQCZjg474P0Na1FABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFAGFqOk3cnibT9YtjFILeGSB4ZXK8Pg7lIB54wQe3eptM0mS31S/1W6dGu7zYmyMkpFGgIVQSATySScDr04rXooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKAP/9k=)

where µ is the mean of x, σ is the standard deviation of x, and E(t) represents the expected value of the quantity t. skewness computes a sample version of this population value.

_The &#39;usual&#39; definition is given here_\*_, which is the third order.  Which is to the power of 3._

_It&#39;s a measure of symmetry of data distribution, of all positive pixel intensities within the object._



From: MathWorks Documentation — [kurtosis](https://www.mathworks.com/help/stats/kurtosis.html)

**Kurtosis**

**&#39;Kurtosis&#39;** = a measure of how outlier-prone a distribution is. The kurtosis of the normal distribution is 3. Distributions that are more outlier-prone than the normal distribution have kurtosis greater than 3; distributions that are less outlier-prone have kurtosis less than 3.

The kurtosis of a distribution is defined as

 ![](data:image/*;base64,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iigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAyNf8R6b4bsludQmK722xRIu55G9FHf+VVY7rxRfWpngsdPsCwzHFeSPI+O24KAFPsCcV5z4cvP+E2+L81/OxktLFHlto25VVUhV47HLbvrXs9AHlcnj/wAYweI5NBk0TTX1BfuoJjGJB1BQuwzkc46+3Brq9Gg13W45z4s0zT4rUhRFY7VmBIOS7Ekj0AArzz4meZN8UNIisQftYjgUFeu/zGI/pXtlAHE+MvBVjeeE72DRNB09dRbZ5Jigjibh1Jw3GPlz3rptI0u00qxjhtbK3tSyqZVhjVNzYwScDk+9aFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAeIaDbzfDPx9INWjdNLulaCO6C5TaWBVifUYAI6jOeleoXHjLQIoQ8OpQXkjD93b2bCaWQ9gFXJ/Ot1lDKVYAg9QRTYYIYFKwxJGvoigD9KAOC8MeFL678UXPi/wAQxeTeSMfstpuDeSuNoLH128Y/Hr09BoooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooA//Z)

where μ is the mean of x, σ is the standard deviation of x, and E(t) represents the expected value of the quantity t. kurtosis computes a sample version of this population value.



**&#39;kurtosis&#39;** _= If you change the &quot;power&quot; in the skewness calculation from 3 to 4, that becomes the kurtosis.  It&#39;s a measure of how much &quot;long tail distribution&quot; it is._



**Gradient Magnitude**

From: Wikipedia — [Image Gradient](https://en.wikipedia.org/wiki/Image_gradient)

An image gradient is a directional change in the intensity or color in an image. Image gradients may be used to extract information from images.

Gradient images are created from the original image (generally by convolving with a filter, one of the simplest being the [Sobel filter](https://en.wikipedia.org/wiki/Sobel_operator)) for this purpose. Each pixel of a gradient image measures the change in intensity of that same point in the original image, in a given direction. To get the full range of direction, gradient images in the x and y directions are computed.

One of the most common uses is in edge detection. After gradient images have been computed, pixels with large gradient values become possible edge pixels. The pixels with the largest gradient values in the direction of the gradient become edge pixels, and edges may be traced in the direction perpendicular to the gradient direction. One example of an edge detection algorithm that uses gradients is the [Canny edge detector](https://en.wikipedia.org/wiki/Canny_edge_detector).

Image gradients can also be used for robust feature and texture matching. Different lighting or camera properties can cause two images of the same scene to have drastically different pixel values. This can cause matching algorithms to fail to match very similar or identical features. One way to solve this is to compute texture or feature signatures based on gradient images computed from the original images. These gradients are less susceptible to lighting and camera changes, so matching errors are reduced.

_We calculate Gradient Magnitude of all pixels within the object; such as the:_

- _average gradient magnitude of all positive pixels in the object_
- _standard deviation   &quot; &quot;   &quot;   &quot;     &quot;       &quot;    &quot;   &quot;    &quot;_
- _entropy              &quot; &quot;   &quot;   &quot;     &quot;       &quot;    &quot;   &quot;    &quot;_
- _energy               &quot; &quot;   &quot;   &quot;     &quot;       &quot;    &quot;   &quot;    &quot;_
- _skewness             &quot; &quot;   &quot;   &quot;     &quot;       &quot;    &quot;   &quot;    &quot;_
- _kurtosis             &quot; &quot;   &quot;   &quot;     &quot;       &quot;    &quot;   &quot;    &quot;_



**Canny**

_We detect strong edges within an object (or &quot;cell&quot;), and define them as edge pixels._

_When we talk about &quot;edge&quot;, these are not physical cell edges.  Rather, they are a measure of variations within the cell, where we identify those locations with a rapid change of intensity._

_&quot;Canny&quot; is an edge detector; it detects the locations where you have rapid change.  So we likewise name this measurement, for example…_

**MeanCanny** _= the mean or the average number of strong edge pixels within the object._

_We divide the number to the number of edge points by the total number of pixels within the object_.

**SumCanny** _= total number of positive edge locations, detected by canny detector._

