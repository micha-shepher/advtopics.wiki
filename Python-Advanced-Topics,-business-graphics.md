# Business Graphics

In this chapter we include some business graphics to our GDP model.
Business graphics allows us to visualize the data better.

For this purpose we make use of the package Apache-echarts. Echarts is a package implemented in Java Script which allows sophisticated business graphics such as bar charts, line charts, pie charts, geo maps etc.

## link to library
use the following link to learn more about the package.
[echarts](https://echarts.apache.org/en/index.html)

## Exercise echarts
Use the link to run some of the examples.

## Python binding to the echarts library
Python has a nice bindings library to run any echarts graph.
The package is written in python and allows incorporation in all popular frameworks, such as django and flask.

use the following link: [python bindings to echarts](https://pyecharts.org/#/en-us/web_django)

## Exercise pyecharts library
1. install pyecharts library
   - $ pip install pyecharts
2. run the pyecharts quick start tutorial
3. run the pyecharts django tutorial.

## Relevant examples
The following examples were run on the GDP model using the GDP database obtained in the earlier chapters.

### Table chart

Fill the headers and the table rows and the chart is created. See example:
```python
def pop_gdp(request, year=2010):
    """
    Tabulate the richest countries for population, GDP and GDP per capita. Then sort
    table according to GDP per capita.

    Countries that do not have both GDP and population in the database for a specific year
    are not included.
    :param request:
    :param year:
    :return:
    """
    table = Table()

    headers = ["Country", "Population(millions)", "GDP (millions)", "GDP per capita"]
    rows = []
    pop_ind = Indicator.objects.get(desc='Population')
    gdp_ind = Indicator.objects.get(desc='GDP')
    population = Gdp.objects.filter(indicator=pop_ind, year=year)
    gdp = Gdp.objects.filter(indicator=gdp_ind, year=year, value__gte=300000000000).order_by('-value')

    for g in gdp:
        try:
            pop = population.filter(country=g.country).first().value
            row = [g.country.name, f'{pop / 1000000:.2f}',
                   f'$ {round(g.value / 1000000, 2):,}', round(g.value / pop, 2)]
            rows.append(row)
        except AttributeError:
            print(f'{g.country} does not have a population for year {g.year}')

    table.add(headers=headers, rows=sorted(rows, key=itemgetter(3), reverse=True))
    table.set_global_opts(
        title_opts=ComponentTitleOpts(title=f"Population GDP table {year}",
                                      subtitle=f"country population and GDP ({year})")
    )
    return HttpResponse(table.render_embed())

```

![table](https://user-images.githubusercontent.com/8578853/214331235-260be130-e826-4276-90fc-6c9c60998292.png)

### Exercise table
1. change the table to display only gdp per capita for a single country, but more years.
For example: http://localhost:8000/gdptable/hungary/2002/2006 
should display the gdp per capita of hungary for the years 2002-2006.

## Bar chart


![barchart](https://user-images.githubusercontent.com/8578853/214331494-fb17208e-ec1e-4c4e-a610-ef0fdc0e00ce.png)

```python

def index(request):
    c = (
        Bar()
        .add_xaxis(["ondergoed", "fleece", "cotton", "short pants", "bikini"])
        .add_yaxis("Mega store", [5, 20, 36, 10, 75, 90])
        .add_yaxis("Mini store", [15, 25, 16, 55, 48, 8])
        .set_global_opts(title_opts=opts.TitleOpts(title="Bar-title", subtitle="I like icecream"))
    )
    return HttpResponse(c.render_embed())


```

### Exercise barchart
1. Create a barchart for the 10 most populated countries in the world.
   - Obtain the data from the GDP database like that:
       - population = Gdp.objects.filter(indicator__desc='Population').order_by('value')[:10]
   - Put the country name on the X axis
   - Put the population values on the Y axis
2. Create a barchart for the 10 most populated countries 
   - One variable is the GDP
   - Second variable is the GDP per capita
   - display both bar graphs next to each other. Scale the Y scale logically, so that both graphs would be equally tall.

![scatter](https://user-images.githubusercontent.com/8578853/214331560-9156cbe4-2367-4ce3-97c8-9936f7c6212f.png)



