# Отправка первого сообщения от человека роботу через сеть Ethereum.

## Компиляция контракта
Перед тем как работать с контрактом нам необходимо его скомпилировать. Компилировать мы будем [ROS.sol](https://github.com/aira-dao/aira-IoT/blob/master/Ethereum%20smart%20contracts/ROS.sol) и [gps-destination.sol](https://github.com/aira-dao/aira-IoT/blob/master/Ethereum%20smart%20contracts/example/gps-destination.sol). Для этого нам потребуется [онлайн компилятор](https://chriseth.github.io/browser-solidity/).

### Сначала соберём `ROS.sol`
Для этого необходимо скопировать код контракта в область для редактирования на страничке онлайн компилятора. При этом необходимо переименовать текущую вкладку в `ROS`.

### Теперь соберём `gps-destination.sol`
Для этого создадим новую вкладку в компиляторе, переназовём её в `gps-destination` и вставим код соответствующего контракта. После чего в правой, в пункте `GPSDestination` будет находится наша собранная программа. Нам нужно из подпункта `Web3 deploy` скопировать весь текст и вставить его в файл на нашем ПК `~/AIRA/geth_node/scripts/create.js`. Теперь в этом файле находится скомпилированный контракт. **Компилятор пока не закрываем.**

## Запуск примера
1. Прежде всего мы должны запустить geth делается это про разному, в зависимости от ваших настроек. Для подробной информации читайте [wiki по geth](https://github.com/ethereum/go-ethereum/wiki/Managing-your-accounts).
1. Теперь запустим ноду ROS:
```bash
roslaunch dron_ros_tutorial apm_sitl.launch
```
1. Теперь нужно получить доступ к консоли geth:
```bash
cd ~/AIRA/geth_node/
./geth_attach.sh
```
1. После, уже в консоли пишем:
```JavaScript
> loadScript("create.js")
```

## Разбор примера.