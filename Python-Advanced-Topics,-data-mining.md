# Library `requests`

The simplest and most straightforward way to mine data from the web is using requests.
Requests is a library that emulates an HTTP client, similar to curl or wget. It can perform the basic HTTP protocol from within the python application, such as
1. GET - requests.get(url, headers, ...)
2. POST - requests.post(url, headers, data={}, auth={})

For more information,
*  [requests download json example](https://reqbin.com/code/python/rituxo3j/python-requests-json-example)
* requests is offered in pypi. [pypi requests home](https://pypi.org/project/requests/)

## Exercise

Write a python class that downloads a gdp json file from the world databank site.
Use the following base class:

```python
class GetGdp:
    url = "https://pkgstore.datahub.io/core/gdp/gdp_json/data/1a2503aa36368933be8f9a96e1dc16de/gdp_json.json"

    def __init__(self):
        pass

    def get_gdp_json(self):
        """
        get the json file from the databank server
        :return: json file containing the global gdp table
        """
        headers = {'Accept': 'application/json'}
        response = requests.get(self.url, headers=headers)
        if response.status_code == 200:
            return response.json()
        else:
            print(f"could not get json file from url")
            return response.status_code

    def use_gdp(self, json: dict) -> str:
        """
        parse the json dict and render the data as a table form. You may use HTML <table> tags.
        """
        table = ''
        for country in json:
             pass
             # add your magic here
        return table

    def show_gdp_table(self, table: str):
        """pop up the table in your favorite browser"""
        with open('/tmp/gdp.html', 'w') as f:
             f.write(table)
        webbrowser.open_with_tab('/tmp/gdp.html')
```

## Exercise:

Use the site [datahub](https://pkgstore.datahub.io/) to 
1. obtain a copy of the file jdp_json.json, which contains a json for a list of countries and regions according to gdp and year.
2. adapt the example above and use it to get the json, parse it and retrieve useful information out of it
3. render the data in the table as an html table of 4 columns:
   - Country Name
   - Country Code
   - Value(gdp $ value)
   - year
4. display the result on the default browser.

# Beautiful Soup - Searching inside a DOM
If the data you are seeking is displayed on a page instead of being a downloadable csv file, you can still mine it using the library Beautiful Soup.
Beautiful Soup parses the page you have downloaded and retrieves useful text data from the page.

For example:

```python
from bs4 import BeautifulSoup
import requests

class GDP:
    def __init__(self)
        self.url = 'https://countryeconomy/gdp'

    def get_stuff(self):
        r = requests.get(self.url)
        soup = BeautifulSoup(r.content, 'html5lib')
        table = soup.find(attrs={'id':"tbA"})
        for row in table.find_all('td'):
            print(row.text)
```

## Exercise

Correct the class GDP so that
1. It will tabulate the columns of each row
2. Make a csv file with the contents you got from bs4. The csv file should containb the columns 
   - Country
   - Date
   - Annual GDP
   - GDP Growth 
