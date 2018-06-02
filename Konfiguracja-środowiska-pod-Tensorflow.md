## **Ubuntu 18.04**

Tensorflow działa w dwóch wersjach - cpu i gpu. Poniżej omawiana będzie tylko wersja gpu, ponieważ opcja procesorowa jest nieefektywna.

Do prawidłowego działania tensorflow potrzebuje karty graficznej z aktualnymi sterownikami. Nie sprawdziłem jak odbywa się współpraca z kartami innymi niż Nvidia, tak więc wpis dotyczy tylko tych kart.
Następnie należy pobrać Cuda Toolkit. Jest już wersja 9.2 jednak ja polecam wersję 9.0, bo spotkałem się z opinią, że z nowszymi są jakieś problemy. Cuda można pobrać pod tym linkiem:

https://developer.nvidia.com/cuda-toolkit

Dostępna jest wersja jedynie pod Ubuntu 17.04, ale spokojnie można ją instalować pod 18.04. Następnie:
* **chmod +x cuda_9.0.176_384.81_linux.run**
* **./cuda_9.0.176_384.81_linux.run --override**

Przed instalacją instalator spyta czy zainstalować nowe sterowniki do grafiki i lepiej zaznaczyć nie.  

Kolejnym etapem jest pobranie biblioteki CUDNN. Musi być ona kompatybilna z CUDA, czyli w naszym wypadku z wersją 9.0. Najlepiej będzie wybrać wersję **cuDNN 7.0.5 for Linux**. Po rozpakowaniu pliku należy skopiować pliki do folderu CUDA:
* sudo cp -P cuda/lib64/libcudnn* /usr/local/cuda-9.0/lib64/
* **sudo cp  cuda/include/cudnn.h /usr/local/cuda-9.0/include/**
* **sudo chmod a+r /usr/local/cuda-9.0/include/cudnn.h /usr/local/cuda/lib64/libcudnn***

Instalacja libcupti:
* **sudo apt-get install libcupti-dev**

Dodanie zmiennych środowiskowych w pliku ~/.bashrc:
* **export PATH=/usr/local/cuda-9.0/bin${PATH:+:${PATH}}**
* **export LD_LIBRARY_PATH=/usr/local/cuda/lib64:${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}**


Należy zrobić restart terminala i wykonac plecenie:
* **pip3 install --upgrade tensorflow-gpu**

Po zainstalowaniu tensorflow można szybko sprawdzić, czy wszystko przebiegło bez problemów odpalając pythona i wpisując:
* **import tensorflow**

Jeśli nie wyskoczył błąd tzn. że wszystko przebiegło pomyślnie. 

Następnie można sklonować repo z modelem:
* **git clone https://github.com/tensorflow/models.git**
* **sudo apt-get install protobuf-compiler**

Wejść do folderu models/research
* **protoc object_detection/protos/*.proto --python_out=.**
* **export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim** (dodałem to też do ~/.bashrc)
* **sudo python3 setup.py install**

Dalsza część postępowania jest opisana w Tworzeniu modelu na wiki.

