These are sites we have seen added to the "Other search engines" section of `chrome://settings/searchEngines` at one time or another.  This extension should block all of them!  If you find one that's not listed, please open a new issue or send us a pull request.

The "Broken in master?" column may not be up to date.

## Updating this table

When updating, please copy the full "Query URL" from `chrome://settings/searchEngines/`.  This is for the sake of automated testing, once we get there (see [#7](https://github.com/gregsadetsky/chrome-dont-add-custom-search-engines/issues/7)).

## Sites with reliable search URLs

Since GitHub tables can't include `|` in the text, URLs with pipe characters are listed separately in a bulleted list below the table.

Query URL | Note | Reported by | Report date (d/m/y) | Broken in master?
-- | -- | -- | -- | --
abra-electronics.com | | gregsadetsky | 9/1/2019
https://www.advice.co.th/search?keyword=%s | | Incog5 | #26
aol.com | `location.pathname != '/'` where the forms need to be spoiled | gregsadetsky | 28/4/2018 | Y
bleepingcomputer.com | | cxw42 | 26/03/2018 | 
http://www.brico.be/ | | Procyon-b | 27/09/2019
https://demozoo.org/search/?q=%s&category= | | cxw42 | 9/2/2019
https://devwrench.wordpress.com/?s=%s | Because of OSD XML | cxw42 | 16/6/2018
https://duckduckgo.com/?q=%s | See #18, #20 | Procyon-b | 22/8/2018 
en.cppreference.com | | cxw42 | 26/03/2018 | 
facebook.com | | gregsadetsky | 28/4/2018 | ?
files.scene.org | | cxw42 | 16/6/2018
http://gamedev.stackexchange.com/search?q=%s | | cxw42 | 9/2/2019
www.gcmap.com | | cxw42 | 26/03/2018 | 
https://github.com/search?q=%s&ref=opensearch | | cxw42 | 16/6/2018
https://www.google.com/search?safe=active&tbm=isch&q=%s | Google Images | cxw42 | 9/2/2019
https://www.google.de/search?q=%s | | cxw42 | 9/2/2019
https://www.homepro.co.th/homePro/th/search/?selectedView=listView&text=%s | | Incog5 | #26
kijiji.ca | | gregsadetsky | 26/03/2018 | 
https://dict.leo.org/german-english/%s | | cxw42 | 9/2/2019
www.linguee.com | | gregsadetsky | 9/1/2019
http://matrix.cpantesters.org/?dist=%s | the "Distribution" search | cxw42 | 9/2/2019
https://metacpan.org/search?q=%s | | cxw42 | 9/2/2019
montreal.craigslist.ca | | gregsadetsky | 26/03/2018 | ?
www.nytimes.com | | gregsadetsky | 9/1/2019
https://openclipart.org/search/?query=%s | | cxw42 | 9/2/2019
https://www.passmark.com/search/zoomsearch.php?zoom_query=%s&search.x=0&search.y=0 | videocardbenchmark.net | cxw42 | 9/2/2019
https://perlancar.wordpress.com/?s=%s | | cxw42 | 9/2/2019
http://perldoc.perl.org/search.html?q=%s | | cxw42 | 26/03/2018 | 
http://www.pouet.net/search.php?what=%s | because action="search.php" in the HTML, so it doesn't match the selector | cxw42 | 26/03/2018 | 
http://stackoverflow.com/search?q=%s | | cxw42 | 16/6/2018
startpage.com | | gregsadetsky | 24/9/2018 | ?
translate.google.com | See below | cxw42 | 9/2/2019
yandex.ru | | https://github.com/shadowlmd | 13/7/2018 ([#16](https://github.com/gregsadetsky/chrome-dont-add-custom-search-engines/issues/16)) |
https://www.youtube.com/results?search_query=%s&utm_source=opensearch | | cxw42 | 9/2/2019

* translate.google.com: https://translate.google.com/?source=osdd#auto|auto|%s

## Notes

Also reported by [Lee Hodsdon](https://plus.google.com/107881745055522061969) on 7/1/2018 against v0.0.1 (but not known to be tested with newer versions): yahoo.com, bing.com, ask.com, fleetfarm.com, gasbuddy.com, menards.com, 800notes.com, amazon.zom, bestbuy.com, ebay, and newegg.com.