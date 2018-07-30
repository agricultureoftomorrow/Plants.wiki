**Poniższe informacje dotyczą biblioteki tensorflow**

**Windows**

Tensorflow działa w dwóch wersjach- CPU i GPU. Najłatwiej instalować przez pip
 - pip install --upgrade tensorflow
 - pip install --upgrade tensorflow-gpu (WAŻNE - wersja GPU potrzebuje dodatkowych instalacji i nie obsługuje wszystkich 
   kart)
Alternatywnie można zainstalować Anakondę ( info: https://www.anaconda.com) i poprzez nią instalować wszystkie potrzebne biblioteki itp. Zalecam, aby to robić, ale - **WAŻNE** - od początku używać anakondy (wersja musi być zgodna z wersją pythona) i tylko poprzez nią instalować biblioteki potrzebne do projektu. 
Więcej info o instalacji można znaleźć na stronie https://www.tensorflow.org/install/install_windows .
Link do używanego przeze mnie repo https://github.com/tensorflow/models.

Tworzenie modelu oparte jest na przygotowaniu dostatecznej liczby obiektów treningowych i ich odpowiednim opisaniu. W praktyce polega to na zaznaczeniu na zdjęciu szukanego obiektu (np. burak) i przypisaniu mu nazwy. Do tej czynności zalecany jest program labelImg https://tzutalin.github.io/labelImg/
Ilość zdjęć jest dowolna ale im ich więcej tym model będzie dokładniejszy - 500 do 1000 na obiekt!
Po obróbce obiektów, zdjęcia należy podzielić na 2 części - do folderu **train** wrzucić 80% zdjęć, a do folderu **test**  20%.
Kolejne kroki:
- utworzyć pusty folder **data**
- utworzyć pusty folder **training**
- utworzyć folder **images** i skopiować do niego foldery **train** i **test**
- foldery **data, training, images** skopiować do skopiowanego repo https://github.com/tensorflow/models do models- 
  master/models/research/object-detection
- odtworzyć wiersz poleceń w folderze **object-detection** i uruchomić skrypt: **python xml_to_csv.py** (plik **python xml_to_csv.py** i **generate_tfrecord.py** znajduje się na tym repozytorium https://github.com/datitran/raccoon_dataset) (jeżeli wszystko zakończy 
  się powodzeniem powinien pojawić się komunikat success i w folderze **data** powstaną dwa pliki csv)
- otworzyć plik **generate_tfrecord.py**
- w metodzie **class_text_to_int(row_label)** dokonać modyfikacji: instrukcje warunkowe dopasować do swojego modelu 
  **row_label=='etykieta obiektu'**
- zapisać plik i w wierszu poleceń folderu object_detection wpisać: 
     - **python generate_tfrecord.py --csv_input=data/train_labels.csv  --output_path=data/train.record**
     - **python generate_tfrecord.py --csv_input=data/test_labels.csv  --output_path=data/test.record**
- w folderze **data** powinny pojawić się dwa pliki .record
- należy pobrać z repo 
  https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md model detekcji 
  obiektu (kilka do wyboru) oraz z repo: 
  http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz
- pierwszy plik umieścić w folderze **object-detection/training** a drugi w folderze **object-detection**
- otworzyć pierwszy pobrany plik detekcji: 
     - przy zmiennej num_class wpisać liczbę obiektów, które będą trenowane
     - w polu fine_tune_checkpoint: "ssd_mobilenet_v1_coco_11_06_2017/model.ckpt"
     - dla zmiennej batch_size wpisać ilość zdjęć które maja wchodzić na jeden krok treningowy (im więcej tym wolniejszy 
       czas jednego kroku)
- uruchomić skrypt uczenia - w wierszu poleceń folderu **object-detection** wpisać:** python3 train.py --logtostderr -- **
  **train_dir=training/ --pipeline_config_path=training/ssd_mobilenet_v1_pets.config** (ssd_mobilenet_v1_pets.config to 
  pobrany przykładowy model detekcji)
Czas uczenia zależy od karty graficznej. W czasie uczenia obserwuje się ilość utraconych danych loss w czasie kroku treningowego. Początkowo wartość ta może być duża np. 20, a oczekiwana to poniżej 0,1. W czasie uczenia w folderze **training** powstają pliki checkpointowe.
Po zakończeniu procesu uczenia w wierszu poleceń należy wpisać: **python export_inference_graph.py --input_type image_tensor --pipeline_config_path training/ssd_mobilenet_v1_pets.config --trained_checkpoint_prefix training/model.ckpt-{ostatni numer} --output_directory {nazwa folderu dla modelu}**

Wnioski z uczenia modelu:
- dużo zdjęć dla pojedynczego obiektu
- zdjęcia nie mogą być zamazane lub przedstawiać obiekt w dużej odległości
- zdjęcia na różnych tłach
- wykorzystywać zdjęcia z google images jak i robione przez siebie 

**Info 04.06.2018**
* Jest kilka modeli do wyboru jeśli chodzi o tensorflow object detection - https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md
Różnią się one szybkością określania obiektu oraz precyzyjnością działania. Przekłada się to na sam proces uczenia - inny przebieg będzie miał trening z użyciem ssd_mobilenet a inny z faster_rcnn. 
* do tej pory pracowałem głównie z modelem ssd_mobielenet_v1_coco i plikiem konfiguracyjnym od niego ssd_mobilenet_v1_pets.config. Sam proces startu uczenia można określić jako bezproblemowy, jednak efekty treningu są dyskusyjne - total loss mieścił się między 0,5 a 0,9. Czasem był również powyżej 1. W niektórych materiałach pisano, że musi być on poniżej 0,1, jednak w wyniku researchu określiłem, że wszystko zależy własnie od modelu i pliku .config. Dla faster_rcnn powinno się zejść poniżej 0,1, zaś dla ssd_mobilenet wystarczy ok 1.
* model faster_rcnn_inception_v2_coco sprawia problem przy próbie uruchomienia treningu. Rzucany jest błąd, którego nie udało się mi naprawić, mimo postępowania wg instrukcji użytkowników. Postaram się wypróbować inne modele z serii faster_rcnn i zobaczę, czy błąd również występuje.
* Większość info dla object detection dotyczy jednego obiektu. Z reaserchu wywnioskowałem, że jeśli w wyuczonym modelu jest tylko jedna klasa, to inne znalezione obiekty również będą klasyfikowane jako ten obiekt. Aby odróżniać obiekty musi być więcej klas.
* W weekend zrobiłem model dla rozróżnienia kart korzystając z jednego z tutoriali. Jedynie zmieniłem model i plik .config, ponieważ faster_rcnn_inception_v2_coco nie chciał współpracować. Zrobiłem ok 60k kroków treningowych. W najbliższym czasie przetestuje ten model 

**Info 05.06.2018**
* Przetestowałem stworzony przez weekend model oparty na ssd_mobilenet_v1_coco i pliku conf ssd_mobilenet_v1_pets.config. W modelu zapisanych było 8 klas (karty do gry). Rozpoznało 7. Zdjęcia do trenowania modelu robione były z bliskiej odległości i z bliskiej odległości rozpoznawane były karty podczas testu. Zauważyłem, że znaczenie może mieć również to, aby przedmioty do rozpoznania ustawiane były w różnych pozycjach podczas robienia zdjęć.
* Odpaliłem trening modelu przy pomocy ssdlite_mobilenet. W pliku config ustawiłem batch_size na 24 czyli 24 zdjęcia wchodzą na jeden krok treningowy. Czas kroku wówczas rośnie. Poprzednio batch_size wynosił 8. Dziś przetestuje model.

**Info 06.06.2018**
* Przetestowałem model oparty na ssdlite_mobilenet. Efekt gorszy aniżeli w przypadku ssd_mobilenet. Kroków treningowych było ok 15k przy batch_size 24, co można porównać do 60k przy batch_size 8 jaki zastosowałem przy ssd_mobilenet (przynajmniej ja to tak interpretuje)
* w najbliższy weekend włączę trenowanie modelu na ssd_mobilenet_v2_coco ale z batch_size 24 i przeprowadze ok 100k kroków treningowych (jeszcze zastanowię się czy puścić karty czy jednak coś innego, np owoce/warzywa). Proces uczenia trwałby ok 23 godzin.

**Info 10.06.2018**
* Zdjęcia użyte w procesie uczenia sieci nie mogą być zbyt duże (właściwie to powinny być jak najmniejsze) ponieważ zwiększa to zdecydowanie zużycie pamięci. W czasie jednej z prób użyto zdjęć o wielkości ok 200 kb. Po około 6k kroków treningowych zużyto 12 g ramu i proces został przerwany
* Przeprowadzono test z treningiem modelu kart. Proces uczenia trwał ok 14h, 182k kroków treningowych, batch size = 8. Widać postęp przy rozpoznawaniu obiektów. Nie rozpoznaje jedynie karty Damy - może to mieć związek z pomyłką przy przypisaniu etykiety do zdjęcia.
* Występuje problem przy próbie zastosowania innego modelu aniżeli ssd. Na tą chwilę prawdopodobną przyczyną jest błąd pythona3.

**Info 12.06.2018**
* Udało się uruchomić trening modelu na faster_rcnn! Uruchomić można go za pomocą pythona 2. Python 3 wyrzuca błędy. Batch size ustawiony jest na 1! Przy ustawieniu 8 wyrzuca błąd (sprawdzę później czy da się wstawić inną wartość). Od początku widać, że ilość gubionych danych jest zdecydowanie mniejsza.

**Info 13.06.2018**
* Test modelu pozytywny. Trening trwał 4,5h w czasie których wykonano ok 80k kroków treningowych. Rozpoznaniu obiektów wydaje się być precyzyjniejsze. Problem występował z marchwią - zdjęć w bazie było najmniej i wszystkie pochodziły z mojego wykonania (nie pobierane z sieci). Problem może zostać rozwiązany poprzez dodanie nowych zdjęć i dłuższy trening.
* Problematyczne jest opóźnienie, które występuje podczas detekcji na tym modelu. Widać wyraźne spowolnienie - nie chodzi tylko o wykrycie obiektów, ale też opóźnienia w samym obrazie. Należałoby przeprowadzić porównanie na modelu wygenerowanym przy pomocy ssd_mobilenet i faster_rcnn dla tych samych zdjęć i sprawdzić delay (porównałem tylko z modelem ssd dla kart i tam widać, że problem delayu nie występuje). 

  **Update**

    Opóźnienie spowodowane jest najprawdopodobniej brakiem wystarczającej mocy przy obróbce materiału (stream, plik 
    video). Testy wykonywałem na laptopie (obecność kamerki). Z informacji wynika, że model ssd_mobilenet jest 
    przeznaczony dla układów wolnych, natomiast faster_rcnn, dla dysponujacych odpowiednią mocą obliczeniową

  **Update 2**

    Po zainstalowaniu wszystkich niezbędnych bibliotek uruchomiłem testowy filmik na stacjonarnym PC i wyraźnie widać, iż 
    opóźnienie jest mniejsze aniżeli na laptopie. Hipoteza z powyższego update-a została potwierdzona - object detection 
    wymaga sporej mocy z gpu to obrabiania plików video, gdzie model był tworzony na bazie faster_rcnn.