## Thingworx Signal generator

### Why use it?

In many apps you have to generate data that does not look completely random. This project helps you generate that data.

### How to use it?

* If you want to generate a chart, then use the `getNoise` service  `SignalGenerator` thing. This service returns a infotable with your data. This are the required parameters:
    * `scale`: how "contiguous" you want the signal to be
    * `amplitude`: how big is the dynamic part of the signal
    * `additiveGradient`: Gain, or by how much you want each point to grow
    * `offset`: offset the signal from 0 (smallest data point)
    * `intervalStart` and `intervalEnd`: the generated signal will sit between this two dates
    * `sampleTime`: in ms, how often should the signal change
* If you want to update a property value based, using a timer, you can create a thing that inherits  `SignalGeneratorTemplate`, and call `getNextValue`. The same parameters as above apply.

### Demo

Take a look at `SignalGeneratorDemo`.

![demo](https://i.imgur.com/WF8zlT9.png)

### How it works

It uses a [Perlin Noise 1D](https://en.wikipedia.org/wiki/Perlin_noise) generator.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
