Um ein Sammlungs Repository in EFEs zu integrieren muss das Repository in nach /webapps/ROOT/WEB-INF/Content/xml/tei/epidoc/[sammlung] geklont werden.

Im github unter settings > webhooks einen neuen webhook anlegen.
payload url = pfad zum EFES Webhook endpoint angeben. z.b Sigidoc.cceh.uni-koeln/gitpull
content Type = applicaton/json

![Bildschirmfoto 2024-03-13 um 14 31 16](https://github.com/JBigalke/efeswebhook/assets/8956270/cd5f3107-f823-4628-9598-d38c9d6f0181)
