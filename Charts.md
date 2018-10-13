Installation/implementation:

The key to mastering how to implement chartjs in this project lies in following this amazing tutorial: https://www.joshmorony.com/adding-responsive-charts-graphs-to-ionic-2-applications/

He tells you what to install, where to import everything, and how to generate a chart. The main thing that I was missing from my first attempts to integrate chartjs was viewChild, and it's ABSOLUTELY necessary to get the chart to display correctly. Just follow the tutorial and you should be fine.

That's just the chart. You'll notice it has snazzy looking labels surrounding it. To create these, you have to import one other thing: chartjs-plugin-datalabels. This builds off of the chart's data structure for customizable labels (I'll get into that later). Just include import 'chartjs-plugin-datalabels' to whatever page you want it on. Instructions for installation are found here:
https://chartjs-plugin-datalabels.netlify.com/installation.


The project's chart:

The type of chart we use in the app via chartjs is a "polar area" chart.

The data in the chart is stored in arrays, and data is displayed clockwise starting at 12:00.

As an example, if the data is this array - data: [10, 0, 5, 2, 2, 5, 8, 1] - you'll see in the chart that the first pie piece goes up to ten at 12:00, the next piece going clockwise goes to 0, the next piece going clockwise goes to 5, and so on and so forth.

For most of the chart's properties, I will comment my code to explain what is going on. It looks complicated, but really about half of the code in the chart's configuration is for the labels on the outside of the chart, housed within the 'plugins' key. Everything above that is code for the chart itself.

At the end of ionViewDidLoad where I've put the chart's code is some code that looks like this:

this.chart.config.options.scale.ticks.beginAtZero = true;
this.chart.config.options.scale.ticks.min = 0;
this.chart.config.options.scale.ticks.max = 10;
this.chart.config.options.scale.ticks.stepSize = 1;
this.chart.update();

This code is here to modify the scale of the chart and without it, the scale does not work properly. We want the scale to always be from 0 to 10, with each tick mark going up by one. "beginAtZero" makes sure the scale starts at 0. "min" sets the minimum value of the scale. "max" sets the maximum value of the scale. And stepSize makes sure the ticks go up by one as opposed to, say, 2.

You might be wondering why we didn't just include a "scale" property under the "options" property in the code that creates the chart. Well, we tried. And for some reason, it throws an error that says "scale" is not actually a property of "options". So this is our workaround.
