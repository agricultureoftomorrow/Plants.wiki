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
- odtworzyć wiersz poleceń w folderze **object-detection** i uruchomić skrypt: **python xml_to_csv.py** (jeżeli wszystko zakończy 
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


