### Görüntü İşleme Takım Görev Takvimi

| Hafta | Görev | Issue |
| ---- | ---- | ---- |
| 15.01 - 22.01 | Eski görevler(görev1 ve görev2) tamamlanacak<br>Görevleri tamamlayanlar için ikinci haftanın bonusuna bakılabilir | [#3](https://github.com/BogaziciRoboticsAI/robotics-ai-work-management/issues/3) |
| 22.01 - 29.01 | OpenCV ile gelişmiş nesne tespiti: Verilen datasetteki şekilleri opencv<br>
kullanarak tespit etme ve konumlarını yazdırma<br><br>Bonus görev: Dataset oluşturma -> Yapay zeka algoritmalarında train <br>edilmek üzere herhangi bir nesnenin datasetini oluşturma   |  |
| 29.01 - 05.02 | Yolo colab üzerinde train ve test edilmesi: Colab üzerinde hesap açılıp <br>yolo ve dataset indirilecek. Yolo farklı hyperparametreler ile train <br>edilmeye çalışılacak.  |  |
| 05.02 - 12.02 | Yolo ve opencv birlikte kullanarak nesne tespiti |  |

#### Görev 3 detaylı açıklaması
[dataset.zip](https://github.com/BogaziciRoboticsAI/robotics-ai-wiki/files/14029043/dataset.zip)

- Datasetteki nesnelerin ilk olarak canny ve contour algoritmaları ile bulunması gerekmektedir. 
- Ancak görüntülerdeki nesneler bulunması nispeten zor ve nesneler dışında başka bulunan alanlar olacağı için tespit edilen görüntülerin filtrelenmesi gerekmektedir. 
- Örnek filtreleme olarak aspect ratio kontrolü yapılabilir. Bu tarz farklı filtreler ile bulunan görüntünün nesne olup olmadığı kontrol edilebilir. 


#### Bonus görev detaylı açıklama
[arkaplan.zip](https://github.com/BogaziciRoboticsAI/robotics-ai-wiki/files/14029138/arkaplan.zip)
[nesneler.zip](https://github.com/BogaziciRoboticsAI/robotics-ai-wiki/files/14029214/nesneler.zip)

- Nesne bir arkaplan üzerine farklı konumlarda, farklı açılarda ve farklı renklerde eklenerek görüntüler oluşturulacak. 
- Bunun yapılabilmesi için ilk önce arkaplandan bir kesit alınmalı, bu kesit üzerine nesne yerleştirilmeli ve daha sonrasında bu kesit arkaplana tekrar yerleştirilmelidir.
- Genel olarak numpy array işlemleri kullanılabilir. Bunun dışında nesnedeki beyaz arkaplanı yok etmek ve nesneyi kesite yerleştirmek için bitwise_and, bitwise_not gibi işlemler tercih edilebilir.


### Gömülü Yazılım Takım Görev Takvimi

| Hafta | Görev | Issue |
| ---- | ---- | ---- |
| 15.01 - 22.01 | Eski görevler(ubuntu kurma ve airbenders görev 1) tamamlanacak<br>Airbenders görev 2 | [#2](https://github.com/BogaziciRoboticsAI/robotics-ai-work-management/issues/2) |
| 22.01 - 29.01 | Airbenders görev 3 - 4 - 5 |  |
| 29.01 - 05.02 | Airbenders görev 6 - 7 - 8 |  |
| 05.02 - 12.02 | C++ proje ödevi |  |

### Mekanik Takım Görev Takvimi

| Hafta | Görev | Issue |
| ---- | ---- | ---- |
| 15.01 - 22.01 | |  |
| 22.01 - 29.01 | |  |
| 29.01 - 05.02 | |  |
| 05.02 - 12.02 | |  |

