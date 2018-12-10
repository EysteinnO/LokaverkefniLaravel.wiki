Laravel lokaverkefni

Höfundur: Eysteinn Orri Sigurðsson

Ég reyndi að gera allt of mikið á allt of litlum tíma.
Hugmyndin var að gera svona ferðablogg fyrir túrista á íslandi þar sem það væri hægt að vera með user sem gæti gert sér account, gert blog post bundið við user, hagnýt API gögn um bensínstöðvar, veður(sá api er niðri), flug og carpooling.

Það sem er komið
Javascript:
Síða sem birtir API gögn í töflu. Dynamic fall sem virkar við hvaða API sem er og hendir í töflu með engri vinnu. Taflan er búin til í fallinu.
Javascript calendar sem tekur inn gögn úr database miðað við timestampið á færslunni í DB. - ókláruð virkni þarna

PHP og Database aðgerðir:
CRUD aðgerðir. Hægt að búa til blog post sem er birtur á síðu, hægt að edita, deleta osfv - allt tengt við database.
Í Project controller er notast við route model binding sem einfaldar þessar aðgerðir gríðarlega, en hins vegar þá eltir Laravel nöfnin á föllunum, ef fallið heitir bara create og tekur inn modelið sem geymir database gögnin þá veit það að um er að ræða fall sem sér um að inserta í database. Sama gildir með update, destroy og edit.

Layout file notaður til þess að minnka html.

CSRF(cross site forgery) validation notað fyrir form, en ekkert client né server validation sem ég komst í að gera.

Það sem vantar:
User síða sem er lokuð af,
Betri database pælingar,
Meiri tíma í að sníða síðuna
Klára calendar dæmið
Client og server side form validation - þetta kann ég en hreinlega hafði ekki tíma fyrir. Það er bara lítið server side validation.

