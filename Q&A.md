# Q&A CONCERNING GOOGLE TRASH


***

## Is Google Trash an official Google tool?
**No**. Google Trash is an independant, free-to-use and open-source project by Team Geek, which is not affiliated with Google.

## Which API is Google Trash using?
Google Trash uses **Google Translate's API**. It is the reason why Google Trash works, today. If Google decides to take down the API, Google Trash will be down, too.

## I get an "Error!" while translating. Why is this happening?
**Multiple reasons may give you an error while translating**. This includes:
* Google Translate's API giving out an Error 400 or 500. According to multiple cases, it happens if you are, or Google Trash is translating a long and non-latin language. To fix that, check out [No Dangerous Languages](INPUTS#no-dangerous-languages).
* You are using specific browsers. If it does not work in a browser, try another one.
* If you have a firewall, be sure **translate.googleapis.com** isn't blocked. If you have a VPN or anti-tracker, try to **disable it**.
* Check your DNS, DNS cache and flush it using **ipconfig /flushdns** in a CMD.