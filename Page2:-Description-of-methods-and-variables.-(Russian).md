[Страница 1: Общее описание. Установка. Использование.](https://github.com/filln/UE4-TargetSelectionPlugin/wiki/Page1:-General-description.-Installation.-Use.-(Russian))
# Описание методов и переменных.
## Методы.

Все методы проверяют входные данные на валидность, входные массивы на заполненность. Содержимое массива также проверяется на валидность.

* **WatchActors**

![watch_actors](https://user-images.githubusercontent.com/40821615/69904408-2f327400-13b7-11ea-86ae-485584da70b1.jpg)

Наблюдать новых акторов. Должна срабатывать при нажатии на клавишу наблюдения.

ClassesFilter - Массив ссылок на классы акторов, которые должны наблюдаться.

ClassesFilterException - Массив ссылок на классы, которые нужно исключить из наблюдения.

InterfaceFilter - Ссылка на класс интерфейса, который наследует акторов, которые должны наблюдаться.

IputKey - Клавиша, нажимаемая при включении наблюдения. Позволяет устанавливать наблюдение за разными акторами по нажатию разных клавиш.

***

* **WatchActors_OneFilter_Interface**

![watch_actors_interface](https://user-images.githubusercontent.com/40821615/69904410-2f327400-13b7-11ea-8a33-05cbe28e98ba.jpg)

Наблюдать новых акторов. Версия с одним фильтром по интерфейсу.

Должна срабатывать при нажатии на клавишу наблюдения.

InterfaceFilter - Ссылка на класс интерфейса, который наследует акторов, которые должны наблюдаться.

IputKey - Клавиша, нажимаемая при включении наблюдения. Позволяет устанавливать наблюдение за разными акторами по нажатию разных клавиш.

***

* **WatchActors_CustomArray**

![watch_actors_custom](https://user-images.githubusercontent.com/40821615/69904409-2f327400-13b7-11ea-964e-6121a5a8bd49.jpg)

Наблюдать новых акторов. Версия с внешним массивом. Компонент работает с копией входного массива.

CustomArray - внешний массив. Массив проверяется на заполненность. Акторы массива проверяются на валидность.

IputKey - Клавиша, нажимаемая при включении наблюдения. Позволяет устанавливать наблюдение за разными акторами по нажатию разных клавиш.

***

* **OffWatchingActors**

![off_watching](https://user-images.githubusercontent.com/40821615/69904404-2e99dd80-13b7-11ea-9c11-abd2cea889b7.jpg)

Выключить наблюдение. Должен срабатывать при нажатии на клавишу отключения наблюдения.

***

* **RemoveAndSwitchActors**

![remove_and_switch](https://user-images.githubusercontent.com/40821615/69904405-2e99dd80-13b7-11ea-9d2b-8e6e277b72cf.jpg)

Удалить наблюдаемого актора из массива и переключиться на следующего. Должна срабатывать при выходе наблюдаемого актора из коллизии компонента.

RemovingActor - Актор, который покинул коллизию и будет удален.

***

* **AddActor**

![add_actor](https://user-images.githubusercontent.com/40821615/69904394-2cd01a00-13b7-11ea-856d-a825ca753e5e.jpg)

Добавить актор в массив. Должна срабатывать при входе актора в коллизию компонента.
При использовании вручную и без коллизии убедитесь, что установили **bIsCheckAddingActorsForDuplicates** = true. Имейте ввиду, что при добавлении актора метод использует фильтр, заданный при последнем включении наблюдения. Метод не работает, если наблюдение выключено.

NewActor - Актор, который пришел в коллизию.

***

* **SetObservedActorByPointer**

![set_by_pointer](https://user-images.githubusercontent.com/40821615/69904407-2e99dd80-13b7-11ea-98fc-cff24b66e865.jpg)

Задать наблюдаемого актора по указателю. Актор должен быть в массиве ObservedActorsArr. Если его там нет, то сначала добавьте его методом AddActor.

NewObservedActor - Актор, который будет наблюдаемым. Проверяется методом на валидность и присутствие в массиве.

***

* **SetObservedActorByIndex**

![set_by_index](https://user-images.githubusercontent.com/40821615/69904406-2e99dd80-13b7-11ea-973c-9fe2e33ade14.jpg)

Задать наблюдаемого актора по индексу в массиве ObservedActorsArr.

IndexOfNewObservedActor - индекс актора, который будет наблюдаемым. Проверяется методом на валидность.

***

* **OnStateOfTargetSelection**

![dispatcher_on_state](https://user-images.githubusercontent.com/40821615/69904396-2cd01a00-13b7-11ea-9252-46957892d503.jpg)

Диспатчер, вызываемый при включении или отключении наблюдения. 

IsEnableTargetSelection - Возвращает состояние наблюдения: True - Включено, False - Выключено.

***

* **OnSwitchActor**

![dispatcher_on_switch](https://user-images.githubusercontent.com/40821615/69904397-2d68b080-13b7-11ea-97d6-0303c44f37cc.jpg)

Диспатчер, вызываемый при переключении на другого наблюдаемого актора.

ObservedActorNow - Актор, который стал наблюдаться.

***

* **IsObserved**

![event_is_observed](https://user-images.githubusercontent.com/40821615/69904692-7d954200-13ba-11ea-9bbd-bb7d775ae62c.jpg)

Метод интерфейса **TargetSelectionInterface**. Должен вызываться из актора, когда он стал наблюдаться.

***

* **IsNotObserved**

![event_isnot_observed](https://user-images.githubusercontent.com/40821615/69904693-7e2dd880-13ba-11ea-93ee-2f04effb382e.jpg)

Метод интерфейса **TargetSelectionInterface**. Должен вызываться из актора, когда он перестал наблюдаться.

***

### Геттеры.

* **GetObservedActor**

![get_observed_actor](https://user-images.githubusercontent.com/40821615/69904402-2e014700-13b7-11ea-9c5c-ea4a00a858df.jpg)

Получить указатель на наблюдаемого актора.

***

* **GetObservedActorsArr**

![get_observed_actors_arr](https://user-images.githubusercontent.com/40821615/69904403-2e014700-13b7-11ea-8dc9-3a78e17fde16.jpg)

Получить массив акторов для наблюдения.

***

* **GetTargetSelectionCollision**

![get_collision](https://user-images.githubusercontent.com/40821615/69904398-2d68b080-13b7-11ea-8a71-38f1070a7225.jpg)

Получить указатель на коллизию.

***

* **GetIndexOfCurrentObservedActor**

![get_index](https://user-images.githubusercontent.com/40821615/69904399-2d68b080-13b7-11ea-98fe-b35924469ae2.jpg)

Получить индекс наблюдаемого актора в массиве.

***

* **GetIsWatchingNow**

![get_is_watching](https://user-images.githubusercontent.com/40821615/69904401-2e014700-13b7-11ea-91ba-9d7922b4d5c7.jpg)

Получить текущее состояние - наблюдается ли сейчас?

![get_is_custom](https://user-images.githubusercontent.com/40821615/69904400-2e014700-13b7-11ea-9277-41ba91e3aeee.jpg)

* **GetIsCustomArray**

Получить текущее состояние - используется ли внешний массив?

***

## Переменные

Переменные, расположенные на панели Details компонента TargetSelectionComponent. C помощью них можно настроить работу компонента перед игрой или во время нее. Так же настраиваются параметры коллизии TargetSelectionCollision. Например, радиус сферы и каналы коллизии. 
Для сортировки применяется быстрая сортировка.

![variables](https://user-images.githubusercontent.com/40821615/69904783-dfa27700-13bb-11ea-9d38-d2677e0c5947.jpg)

* **bool IsSortArrayOfActors_WhenBegin**

Сортировать ли массив акторов при включении наблюдения?
***

* **bool IsSortArrayOfActors_WhenSwitch**

Сортировать ли массив акторов при каждом их переключении?
***

* **bool IsSortArrayOfActors_WhenRemove**

Сортировать ли массив акторов при удалении актора из массива?
***

* **bool IsSortArrayOfActors_WhenAddNew**

Сортировать ли массив акторов при добавлении актора в массив?
***

* **bool IsSwitchToFirstActor_WhenRemoveObservedActor**

Переключаться ли на первого актора в массиве, если был удален наблюдаемый сейчас актор? По умолчанию True. Если False, то компонент переключится на предыдущего актора.
***

* **bool IsDebugMode**

Включить ли режим дебага? В режиме дебага в Output Log выводятся сообщения о событиях наблюдения.
***

* **bool IsShowCollision**

Показывать ли коллизию в игре? Нужно для отладки.
***

* **bool IsCheckAddingActorsForDuplicates**

Проверять ли добавляемого актора на его присутствие в массиве ObservedActorsArr? По умолчанию False. Можно не проверять, если методы AddActor и RemoveAndSwitchActor работают вместе с коллизией. Так как актор не может войти в коллизию больше одного раза. Если все же такое возможно, или вы добавляете акторов вручную, то поставьте True и тогда будет производиться проверка в методе AddActor.


