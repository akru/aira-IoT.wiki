# Отправка первого сообщения от человека роботу через сеть Ethereum.

## Компиляция контракта
Перед тем как работать с контрактом нам необходимо его скомпилировать. Компилировать мы будем [ROS.sol](https://github.com/aira-dao/aira-IoT/blob/master/Ethereum%20smart%20contracts/ROS.sol) и [gps-destination.sol](https://github.com/aira-dao/aira-IoT/blob/master/Ethereum%20smart%20contracts/example/gps-destination.sol). Для этого нам потребуется [онлайн компилятор](https://chriseth.github.io/browser-solidity/).

### Сначала соберём `ROS.sol`
Для этого необходимо скопировать код контракта в область для редактирования на страничке онлайн компилятора. При этом необходимо переименовать текущую вкладку в `ROS`.

### Теперь соберём `gps-destination.sol`
Для этого создадим новую вкладку в компиляторе, переназовём её в `gps-destination`

## Запуск примера
1. Прежде всего мы должны запустить geth делается это про разному, в зависимости от ваших настроек. Для подробной информации читайте [wiki по geth](https://github.com/ethereum/go-ethereum/wiki/Managing-your-accounts).
1. Теперь запустим ноду ROS.
```bash
roslaunch dron_ros_tutorial apm_sitl.launch
```
1. 

## Разбор примера.