Write a real scraper by copying and pasting code, for programmers or
non-programmers (30 minutes).

## 1. Make a new scraper

We&rsquo;re going to scrape the average number of years children spend
in school in different countries from 
[this page](http://web.archive.org/web/20110514112442/http://unstats.un.org/unsd/demographic/products/socind/education.htm), which was once on a UN site
but has since been replaced with an [Excel spreadsheet](http://unstats.un.org/unsd/demographic/products/socind/education.htm).

Go to the [new ScraperWiki site](https://beta.scraperwiki.com) and register. Create a dataset, choose the "Code in your browser" tool, then choose Ruby as the language. You&rsquo;ll get a web based code editor.

Put in a few lines of code to show it runs, and click the &ldquo;Run&rdquo; button or type Ctrl+Return.

```ruby
p "Hello, coding in the cloud!"
```

(As we go through this tutorial, you can copy and paste each 
block of code onto the end of your growing scraper, and run it each time.)

The code runs on ScraperWiki's servers. You can see any output you printed in the console at the bottom of the editor.

## 2. Download HTML from the web

You can use any normal Ruby library to crawl the web, such as Mechanize. 
There is also a simple built in [ScraperWiki library](https://github.com/scraperwiki/scraperwiki-ruby "ScraperWiki function") which may be easier to use.

```ruby
require scraperwiki
html = Scraperwiki.scrape("http://web.archive.org/web/20110514112442/http://unstats.un.org/unsd/demographic/products/socind/education.htm")
p html[0..499]
```

## 3. Parsing the HTML to get your content

Nokogiri is the best Ruby library for extracting content from HTML.

```ruby
require 'scraperwiki'
require 'nokogiri'

html = ScraperWiki.scrape("http://web.archive.org/web/20110514112442/http://unstats.un.org/unsd/demographic/products/socind/education.htm")
doc = Nokogiri::HTML(html)

doc.search("div[@align='left'] tr[@class='tcont']").each do |row|
    cells = row.search('td/text()')
    data = {'country' => cells[0].text, 'years_in_school' => cells[4].text.to_i}
    p data
end
```

The bits of code like <var>div</var> and <var>td</var> are CSS selectors, just like
those used to style HTML. Here we use them to select all the table rows. And then, for
each of those rows, we select the individual cells, and if there are 12 of them (ie: we
are in the main table body, rather than in one of the header rows), we extract the country
name and schooling statistic.

## 4. Saving to the ScraperWiki datastore

The datastore is a magic SQL store, one where you don't need to make
a schema up front.

Replace <var>p data</var> in the doc.search loop with this save command (unlike Python, code indention is not essential to make the code run properly, but is strongly recommended if you want to edit it again):

```ruby
    ScraperWiki.save_sqlite(['country'], data)
```

The unique keys (just country in this case) identify each piece of data.
When the scraper runs again, existing data with the same values for the
unique keys is replaced.

Go to the "View in a table" tool to see the data loading in (you'll need to keep reloading the page). Notice that the code keeps running in the background, even when you're not in the "Code in your browser" tool. Wait until it has finished.

## 5. Getting the data out again

If you haven't done so yet, edit the title of your scraper.

Now, you can use other tools. For example choose "Download as spreadsheet".

For more complex queries "Query with SQL". Try this query in the SQL query box.

```sql
select * from swdata order by years_in_school desc limit 10
```

It gives you the records for the ten countries where children spend
the most years at school. 

## What next?

If you have a scraper you want to write, and feel ready, then get going.
Otherwise [try the other tutorials](Home).