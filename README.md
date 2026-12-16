# Web Scraping With R

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[<img src="https://img.shields.io/static/v1?label=&message=R&color=brightgreen" />](https://github.com/topics/r) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping)

- [What is web scraping with R?](#what-is-web-scraping-with-r)
- [Installing requirements](#installing-requirements)
- [Web scraping with rvest](#web-scraping-with-rvest)
- [Web scraping with RSelenium](#web-scraping-with-rselenium)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)


This tutorial covers the basics of web scraping with R. We’ll begin with the scraping of static pages and shift the focus to the techniques that can be used for scraping data from dynamic websites that use JavaScript to render the content.

For a detailed explanation, see [this blog post](https://oxylabs.io/blog/web-scraping-r?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877). 

## What is web scraping with R?

Web scraping with R means fetching a page and turning it into one of R's own data structures —
usually a data frame — so the extraction and the analysis happen in the same language. For anyone
whose statistics or visualisation already lives in R, that removes a handoff step entirely.

Two packages do the work. **rvest** reads a static page and selects nodes with CSS selectors or
XPath; it is short, fast, and covers most pages. **RSelenium** drives a real browser, which is what
you need when the content is drawn by JavaScript after load. This guide builds a scraper with each
one, exports the result to CSV, and covers downloading images along the way.

## Installing requirements

For macOS, run the following:

```shell
brew install r
brew install --cask r-studio

```

For Windows, run the following:

```batch
choco install r.project
choco install r.studio
```

### Installing required libraries

```R
install.packages("rvest")
install.packages("dplyr")
```

## Web scraping with rvest

```R
library(rvest)
link = "https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes"
page = read_html(link)

```

### Parsing HTML Content

```R
page %>% html_elements(css="")
page %>% html_elements(xpath="")
```



![](https://oxylabs.io/oxylabs-web/ZpBiAh5LeNNTxEdE_MjU5MmFmMTQtZWU3YS00MzI3LWI0MjItN2M1NzRlZGM3OTg0_wiki_markup.png)

For above page, use the following:

```R
htmlElement <- page %>% html_element("table.sortable")
```

### Saving data to a data frame

```R
df <- html_table(htmlEl, header = FALSE)
names(df) <- df[2,]
df = df[-1:-2,]
```

### Exporting data frame to a CSV file

```R
write.csv(df, "iso_codes.csv")
```

### Downloading Images

```R
page <- read_html(url)
image_element <- page %>% html_element(".thumbborder")
image_url <- image_element %>% html_attr("src")
download.file(image_url, destfile = basename("paris.jpg"))
```

### Scrape Dynamic Pages with Rvest

Find the API endpoint and use that as following:
```R
page<-read_html(GET(api_url, timeout(10)))
jsontext <- page %>% html_element("p")  %>% html_text()
```
For a complete example, see [dynamic_rvest.R](src/dynamic_rvest.R).

## Web scraping with RSelenium

```R
install.package("RSelenium")
library(RSelenium)

```

### Starting Selenium

#### Method 1

```R
# Method 1
rD <- rsDriver(browser="chrome", port=9515L, verbose=FALSE)
remDr <- rD[["client"]]

```

#### Method 2

```shell
docker run -d -p 4445:4444 selenium/standalone-firefox
```

```R
remDr <- remoteDriver(
  remoteServerAddr = "localhost",
  port = 4445L,
  browserName = "firefox"
)
remDr$open()
```

### Working with elements in Selenium

```R
remDr$navigate("https://books.toscrape.com/catalogue/category/books/science-fiction_16")
```

![](https://oxylabs.io/oxylabs-web/ZpBiAx5LeNNTxEdF_MWNjZTBmODQtMzU4Yy00Mzk4LWE2OGYtZDQxYzAyZjczMDQ3_book_title.png)

```R
titleElements <- remDr$findElements(using = "xpath", "//article//img")
titles <- sapply(titleElements, function(x){x$getElementAttribute("alt")[[1]]})

pricesElements <- remDr$findElements(using = "xpath", "//*[@class='price_color']")
prices <-  sapply(pricesElements, function(x){x$getElementText()[[1]]})

stockElements <- remDr$findElements(using = "xpath", "//*[@class='instock availability']")
stocks <-  sapply(stockElements, function(x){x$getElementText()[[1]]})

```

### Creating a data frame

```R
df <- data.frame(titles, prices, stocks)
```

#### Save CSV

```R
write.csv(df, "books.csv")
```

If you wish to find out more about web scraping with R, see our [blog post](https://oxylabs.io/blog/web-scraping-r?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Fetching a page | `read_html()` from rvest retrieving and parsing a document |
| Selecting elements | CSS selectors and XPath pulling out the nodes you want |
| Building a data frame | Extracted vectors assembled into a frame, column by column |
| Exporting to CSV | `write.csv()` writing the frame out for analysis |
| Downloading images | Saving image files found on the page to disk |
| Dynamic pages | RSelenium driving a real browser where rvest alone returns nothing |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### rvest or RSelenium — which do I need?

Start with rvest. It fetches the HTML the server sent and is far quicker to write and run. Move to RSelenium only when the values you want are missing from that HTML, which means the page builds them in the browser.

### How do I find the right selector?

Open the page in a browser, inspect the element and read its classes and structure, then test the selector with `html_elements()` before building the rest around it. The [Parsing HTML Content](#parsing-html-content) section walks through one.

### Why does my scrape return empty vectors?

Most often the selector matched nothing because the content is rendered client-side. Print the document rvest actually received and look for your text in it — if it is absent there, no selector will find it.

### How do I save the results?

Assemble the extracted vectors into a data frame and write it out with `write.csv()`. Both steps are shown under [Saving data to a data frame](#saving-data-to-a-data-frame).

### Do I need proxies for scraping in R?

For a handful of pages, no. At volume, requests from one address get throttled — route them through [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877) or [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877), or let [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877) handle fetching and rendering and return finished HTML to parse in R.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877)
- [Web scraping with R](https://oxylabs.io/blog/web-scraping-r?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877) — the full write-up
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-r&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
