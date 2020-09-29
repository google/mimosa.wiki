# Sensitivity
MIMOSA host features built-in tactile interface for touch force sensing. It is quite sensitive - our low key tests have shown that we can reliably detect weight pressure of less than 10g (even though FSR datasheet specifies minimum loading force of approximately 0.2N which translates to 20g)! It is great compared to most mechanical switches available.

Here is a quick test performed to establish that 10g of force can be reliably detected on the entire active surface of the sensor. First, a proper weight was chosen:
![tactile tomato weight](https://github.com/google/mimosa/blob/master/img/tactile_tomato_weight.jpg)

Then, the sensor was loaded with the weight that happened to be ~9.8g: 
![tactile tomato engagement](https://github.com/google/mimosa/blob/master/img/tactile_tomato_engagement.jpg)

Tried several locations, including center (most sensitive as experiments show) and corner edges (least sensitive) - the signal is there:
![tactile tomato plot](https://github.com/google/mimosa/blob/master/img/tactile_tomato_plot.jpg)

It should be noted, smaller weight of ~5g has not shown any signal, as shown on the plot above.

# Range
From quick tests, with ~16kOhm resistor in the TIA feedback circuit the range is sufficient to detect firm presses. It is also not that hard to saturate the sensor, but we will leave this outside of this documentation as normal use-cases are being prioritized first.