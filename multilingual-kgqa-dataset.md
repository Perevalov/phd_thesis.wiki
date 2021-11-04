Main findings while transforming SPARQL from DBpedia to Wikidata:
* no data available in Wikidata
* ambiguous answer e.g. Who owns Aldi? (founder or subsidiary)
* sometimes complex structure of Wikidata ontology (e.g. medical industry)
* strange queries e.g. When is the movie Worst Case Scenario going to be in cinemas in the Netherlands? -- the country was matched by string for some reason. Also not enough information can be given.
* very strange translations: Quale società sussidiaria di TUI Travel serve sia Dortmund che Dublino? (but in the english Glasgow and Dublin)
* Question: "Who is the youngest player in the Premier League?" retrieves an answer for "Who WAS"
* Very complex queries with retrieving units (meter/feet) id 174 train, id 186 train
* Id 182 train, the question is about "producer" but the "director" in the query
* Id 185 train, the question is about breeds of the german shepherd (subclasses of the breed) but the query is about instances of such breed
* Ambiguity: "Who is the heaviest player of the Chicago Bulls?" in the history or now?
* Id 212 train, the question is about developers but founders are used
* Id 216 train, dbpedia meters wikidata feets
* Id 305 train test2 at the end??
* How often did Jane Fonda marry? -- how often or how many times?
* Id 301 train: "What is the largest city in Australia?" -- by population or area
* Id 338 train: "does breaking bad has more episodes" but in query vice a versa
* Id 363 units of height?
* Id 76 train sparql count
* Check Id 157 test
* Sopranos duplicate
* Holydays around the world duplicate
* Population density duplicate
* Utah timezone duplicate
* GMT games duplicate