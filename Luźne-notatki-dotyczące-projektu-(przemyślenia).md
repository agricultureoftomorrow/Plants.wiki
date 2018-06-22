Wstępne notatki.
* ustalić cele i kamienie milowe projektu - **zrobione**
* rozdzielić prace (może mógłbym np zająć się rozpoznawaniem bibliotek do pobierania obrazu, jak to wykorzystać, rasbery???, python???, małe kamery, sterowniki do kamery ???) - **omówione - ustalenia rozpisane w projects**
* może warto skontaktować się z kimś z UTP z wydziału rolnictwa w sprawie chwastów (może byliby zainteresowani tematem) - **omówione, nie warto**
* oprysk punktowy, co z chwastami jeszcze nierozwiniętymi, skuteczność oprysku - **omówione - opryski stosuje się w pewnych okresach jak dany chwast jest już rozwinięty**
* nie znam się na opryskach może można by zbudować jakiś ręczny model z dyszą do oprysku żeby zobaczyć jak to działa (pracować nad tym równolegle z pracami programistycznymi) - **omówione - za dyszy weźmie się Krzychu;**

***

22.04.2018
* Co z opryskami na pasożyty?
* Czy nie powinniśmy z kamery pobierać obrazu RAW?

***

26.04.2018

*jeszcze temat odległy ale poniżej krótki artykuł nt. hydrauliki oraz sterowania zaworami i dyszami opryskującymi 

http://www.farmer.pl/technika-rolnicza/serwis-czesci-osprzet/opryskiwacze-bez-tajemnic,971.html

*do przemyślenia kwestia czy urządzenie ma działać na istniejącym sprzęcie czy na nowych gratach bo sterowanie zaworami może wpływać znacząco na budowę takiego opryskiwacza 
***
11.05.2018

* patryk miziuła - koleś od sztycznej inteligencji
* biblioteka pytorch
***
16.05.2018
* wykorzystanie GoPro do robienia zdjęć
* na jakim poziomie oznaczać obiekt na zdjęciu
***

19.05.2018
* rozpoznanie chorób warzyw, zbóż - określanie za pomocą obrazu z kamery lub z wykorzystaniem czujników kolorów
* rozpoznanie szkodników - jeśli szkodnik znajduje się w oku kamery to rozpoznanie nie powinno stanowić problemu, jeśli jednak zasłonięty jest np. liściem, to wówczas powstaje problem. Można wykorzystać termowizje o ile znacząca będzie różnica temperatur między robakiem a rośliną (wówczas rozdzielczość termowizora musiałaby być duża), można rozpoznawać  skutki działania szkodnika czyli np. ubytki w strukturze rośliny i na tej podstawie określać czy szkodnik tam się znajduje czy też nie. Innym typem szkodnika są te, które żerują w glebie np. przy ziemniakach i rozpoznaje się je poprzez pobór fragmentów gleby - jeśli pojazd pobrałby próbkę gleby, dostarczałoby się ją pod oko kamery i wówczas mogłoby następować wyszukiwanie szkodnika.
***

13.06.2018
* Wydaje mi się, że w momencie, w którym uda się uzyskać zadowalający stopień wytrenowania modelu, trzeba będzie wybrać jedną roślinę/ warzywo i przygotować dla niej model, który zawierać będzie zdrową roślinę/ warzywo, chwasty, które mogą przy niej występować, szkodniki oraz choroby. Na początek trzeba wybrać coś łatwego, dużego jak np. kukurydza, buraki itp.
* Należy zastanowić się nad kamerą - jakiej jakości obraz powinien być dostarczony, aby rozpoznanie było jak najlepsze, jaki zakres widoczności powinna mieć taka kamera - chwast można rozpoznać z większej odległości aniżeli np. szkodnika lub zmiany chorobowe.
* Trzeba by się zastanowić nad tym czy jakość zdjęć użytych to treningu modelu ma duży wpływ na późniejsze działanie. Przy moich możliwościach sprzętowych, zdjęcia muszą być jak najmniejsze, ponieważ w przeciwnym wypadku nie starczy pamięci ram podczas treningu. Jednak gdyby dysponować odpowiednio wydajną jednostką, to wówczas taki proces uczenia byłby możliwy. Większa szczegółowość zdjęcia mogłaby pozwolić na łatwiejsze wykrywanie obiektów.
*** 

16.06.2018
* Pomysłem do rozważenia jest detekcja nie obrazu bezpośrednio ze streamu (online) tylko plików video. Przykładowo dron przelatuje nad uprawami i nagrywa film. Film ten jest później obrabiany przez SI, gdzie klasyfikuje poszczególne elementy uprawy wraz nieprawidłowościami. Musiałoby to być sparowane z dokładną geolokalizacją. Pomysł do rozważenia, ponieważ nie zawsze użytkownik będzie miał czas online oglądać video online z drona. Raczej interesowałby go efekt, czyli analiza jego upraw. Gdyby zastosować tą koncepcję wówczas nie przeszkadzałby delay występujący przy typie modelu faster_rcnn.
***

17.06.2018
* Trzeba spróbować wykorzystać trenowanie modelu przy pomocy chmury (google, amazon itp.). Ciężko będzie na ta chwilę zbudować silną jednostkę obliczeniową do głębokiego uczenia. Być może lepszym rozwiązaniem będzie płacić za uczenie dostawcy usług. Trzeba koniecznie rozpoznać temat, ponieważ przyspieszy to prace.
***

22.06.2018
* Należy rozeznać temat dobrego przygotowania zdjęć do uczenia - np. w przypadku chwastów - czy dokonać podziału przy tworzeniu klas z zależności od fazy rozwoju chwasta? Być może należałoby stworzyć kilka klas dla jednej odmiany - po wykiełkowaniu, ukształtowany, kwiat. Podobnie zresztą zrobić jeśli implementowałoby się rozpoznawanie odmian zbóż.  