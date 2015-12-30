# Отправка первого сообщения от человека роботу через сеть Ethereum.

## Компиляция контракта
Перед тем как работать с контрактом нам необходимо его скомпилировать. Компилировать мы будем [ROS.sol](https://github.com/aira-dao/aira-IoT/blob/master/Ethereum%20smart%20contracts/ROS.sol) и [gps-destination.sol](https://github.com/aira-dao/aira-IoT/blob/master/Ethereum%20smart%20contracts/example/gps-destination.sol). Для этого нам потребуется [онлайн компилятор Solidity](https://chriseth.github.io/browser-solidity/).

### Сначала соберём `ROS.sol`
Для этого необходимо скопировать код контракта в область для редактирования на страничке онлайн компилятора. При этом необходимо переименовать текущую вкладку редактора кода из `Untitled` в `ROS`.

### Теперь соберём `gps-destination.sol`
Для этого создадим новую вкладку в компиляторе, переназовём её в `gps-destination` и вставим код соответствующего контракта. После чего в правой, в пункте `GPSDestination` будет находится наша собранная программа. Нам нужно из подпункта `Web3 deploy` скопировать весь текст и вставить его в файл на нашем ПК `~/AIRA/geth_node/scripts/create.js`. Теперь в этом файле находится скомпилированный контракт. **Компилятор пока не закрываем.**

## Запуск примера
#####1. Прежде всего мы должны запустить geth.
Делается это про разному, в зависимости от ваших настроек. Для подробной информации читайте [wiki по geth](https://github.com/ethereum/go-ethereum/wiki/Managing-your-accounts).
#####2. Теперь запустим ноду ROS:
```bash
$ roslaunch dron_ros_tutorial apm_sitl.launch
```
#####3. Теперь нужно получить доступ к консоли geth:
```bash
$ cd ~/AIRA/geth_node/
$ ./geth_attach.sh
```
#####4. После, уже в консоли пишем:
```JavaScript
> loadScript("create.js")
```
На это через некоторое время в ответ придёт сообщение вроде этого:
```
Contract mined! address: 0xdce2626c3f90a7b5fc26937cfea7291d078fea87 transactionHash: 0x38f397e159749d203f1e56ec6353cd8c88e64378a1d6ffd9444c718ab0b19e2a
```
Нам отсюда потребуется адрес нашего контракта, он стоит после `address:`, пока мы его просто куда-нибудь сохраним.
#####5. Теперь нужно создать переменную и поместить в неё наш контракт:
```JavaScript
var contract = eth.contract(interface).at(address)
```
Тут вместо `interface` нужно вставить строку которую мы получили в онлайн компиляторе в пункте `GPSDestination`,  в подпункте `Interface`. Теперь эта вкладка нам будет не нужна какое-то время. Вместо `address` нужно вставить адрес нашего контракта который мы скопировали выше, при этом его нужно заключить в двойные кавычки, что бы передать его как строку, а не число.
#####6. Следующей командой мы инициализируем ROS:
```JavaScript
contract.initROS.sendTransaction({from: eth.accounts[0], gas: 3000000})
```
#####7. Теперь запустим `aira_ros_bridge`. Для этого в соседней консоли пишем:
```bash
$ cd ~/AIRA/aira-IoT/ROS/aira_ros_bridge/
$ node start.js address
```
Где `address` это адрес нашего контракта.
#####8. Теперь можно в ещё одном термиале прослушивать `/drone_employee/target`:
```bash
$ rostopic echo /dron_employee/target
```
#####9. После этого возвращаемся в `geth_attach.sh` и отправляем новую координату:
```JavaScript
contract.setNewEstimate.sendTransaction(Longitude, Latitude, {from: eth.accounts[0], gas: 3000000})
```
Где `Longitude` и `Latitude` это строки задающие широту и долготу точки назначения соответственно.
#####10. Теперь можно вернуться в терминал с прослушкой `/drone_employee/target` и через некоторое вчемя увидеть там отправленные координаты.

Подробнее о коде контракта можно почитать [здесь](https://github.com/aira-dao/aira-IoT/blob/devel/ROS/dron_ros_tutorial/doc/Tutorial.md).