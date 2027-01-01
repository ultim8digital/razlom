# Разлом · Razlom

**[Играть в браузере · Play now](https://ultim8digital.github.io/razlom/)**

Игра с открытым миром и разрушаемыми городами. На старте в Янтарске справа стоит оранжевый пикап. Прямо перед вами здание таможни. Откройте «Свободную игру», чтобы исследовать архипелаг, или выберите операцию «Отлив» из девяти заданий.

[![Разлом. Центральный мост](./cover.jpg)](https://ultim8digital.github.io/razlom/)

## Как играть с друзьями

1. Откройте [Разлом](https://ultim8digital.github.io/razlom/), нажмите **Играть с друзьями** и выберите режим.
2. Нажмите **Создать комнату**, затем **Скопировать ссылку** или **Поделиться**. Отправьте друзьям полную ссылку с частью `#room=`.
3. Каждый друг открывает приглашение и нажимает **Подключиться**. Когда все в комнате, ведущий нажимает **Начать**.

В свободной игре можно исследовать город и разрушать здания компанией из 2–4 человек. В машине один ведёт, второй стреляет. Для двоих есть ещё кооператив из девяти заданий и поединок до пяти очков или пяти минут.

Ссылка действует для текущей комнаты. Передавайте её только тем, кого хотите пригласить. Ведущему нужно держать вкладку открытой. После начала матча вход закрывается. Для новой компании создайте новую комнату. Сетевой матч не меняет одиночные сохранения.

Браузеры связываются напрямую через WebRTC. [PeerJS](https://peerjs.com/client/faq) помогает установить соединение. Оно может не пройти из-за ограничений сети. В таком случае попробуйте Chrome на компьютере или другую сеть.

## Управление

| Действие | На компьютере |
| --- | --- |
| Движение и вождение | W A S D |
| Обзор | Мышь или стрелки |
| Сесть в машину или выйти | E |
| Огонь и прицел | Удерживайте ПКМ для прицела и нажмите ЛКМ для выстрела. С клавиатуры удерживайте K и нажмите J |
| Сменить оружие | 1–6 или колесо мыши |
| Перезарядить | R |
| Сменить вид | V |
| Карта, транспорт, задания | M, T, L |
| Заказы и магазины в одиночной игре | N и B |
| Пауза и настройки | Esc |

## На телефоне

Нажмите **Прицел** один раз, затем ведите пальцем по экрану и нажмите **Огонь**. Чтобы выйти из прицела, нажмите **Прицел** ещё раз. Если удобнее удерживать кнопку, отключите «Прицел одним нажатием» в настройках.

- Двигайтесь левым джойстиком. Поворачивайте камеру правым пальцем. Во время стрельбы можно вести пальцем прямо по кнопке огня.
- Нажмите **Оружие**, чтобы увидеть шесть видов оружия и остаток патронов. Выберите нужный значок.
- У машины нажмите **Сесть**. Поворачивайте джойстиком, разгоняйтесь кнопкой **Газ**. Удерживайте **Тормоз** после остановки для заднего хода.
- В вертолёте левым стиком поворачивайте и летите вперёд или назад. Отпустите стик, чтобы зависнуть. Правым пальцем удерживайте **Вверх** или **Вниз**. Можно одновременно поворачивать, менять высоту и вести камеру по свободной части экрана. **Выйти** появится у стика после посадки, когда вертолёт почти остановится.
- Удерживайте кнопку камеры, чтобы сменить плечо при виде от третьего лица. Удерживайте **Зарядить**, чтобы переключить фонарь.

## Транспорт и огонь

В свободной игре откройте **Пауза → Транспорт** или нажмите **T**. Выберите автомобиль и проведите по нему пальцем или мышью, чтобы рассмотреть со всех сторон. Нажмите **Вызвать**, чтобы сесть за руль. Все четыре базовые модели доступны сразу и встречаются в городе.

[![Слева направо — Nord 7, Solis S, Vesper GT и «Мираж»](./cars.jpg)](https://ultim8digital.github.io/razlom/cars.jpg)

На снимке из игры слева направо стоят синий Nord 7, серебристый Solis S, зелёный Vesper GT и красный «Мираж».

В главном меню рядом со значком осталось только название «Архипелаг». Камера поднимается над соседними машинами. На крутом склоне автомобиль может заскользить или перевернуться, а на скорости колёса отрываются от земли на перегибах. Притормозите перед ямой.

После попадания в шину остаётся голый металлический диск. В версии 2.5.0 на ходу из-под диска летят искры и слышен скрежет. Даже на четырёх дисках можно ехать вперёд и назад. Машина медленнее разгоняется и хуже слушается руля. Проколы сохраняются после перезагрузки. У спидометра видно, какое колесо пробито. В одиночной игре остановитесь и откройте **Магазины → Заменить шины**. Замена бесплатная. Вмятины и груз сохраняются.

В меню паузы откройте **Заказы** или нажмите **N**. Выберите один из четырёх маршрутов, посмотрите оплату и выберите транспорт. Нажмите **На старт**, чтобы сразу оказаться у первой метки, или **Только маршрут**, чтобы добраться туда самостоятельно. Отсчёт бонуса начинается с первой метки. В **Магазинах** (**B**) можно купить улучшение сразу или проложить путь до магазина со скидкой 20%.

Нажмите **Продолжить игру**, чтобы вернуться в сохранённый мир. Для совместной игры всем участникам нужно обновить страницу. После этого ведущий создаёт новую комнату и отправляет новую ссылку.

Подойдите к остановившейся или медленно едущей машине. Если за рулём есть водитель, при захвате машины он выпадет на дорогу. Попадание через окно в водителя движущейся машины тоже выбивает его из салона. Машина по инерции катится дальше. В совместной игре к напарнику можно сесть пассажиром.

При ударах и попаданиях кузов мнётся, а стёкла разбиваются по отдельности. Новая машина выдерживает два прямых попадания. Огонь после взрыва продолжает наносить урон людям и технике. Выйдите из пламени или отгоните машину, пока она исправна.

Нужен браузер с WebGL 2. Игра запускается без установки и регистрации. Язык можно выбрать в настройках. Прогресс свободной игры и операции сохраняется отдельно в этом браузере. При очистке данных сайта сохранения удалятся.

## English

[Play Razlom](https://ultim8digital.github.io/razlom/) in a WebGL 2 browser. Use WASD to move, hold the right mouse button to aim and click the left button to shoot. Press E to drive the orange pickup and M for the map.

On a phone, tap **Aim** once, drag to track the target and tap **Fire**. Tap **Aim** again to lower the weapon. Tap the weapon selector to switch weapons and check ammunition.

In a helicopter, use the left stick to turn and fly forward or backward. Release it to hover. Hold **Up** or **Down** on the right to change altitude while steering. Drag across the clear area to look around. **Exit** appears by the stick when you land and slow to a near stop.

In **Free roam**, open **Vehicles** in the pause menu or press **T**. Drag the model to rotate it and press **Call** to drive. The [in-game photo](./cars.jpg) shows the Nord 7, Solis S, Vesper GT and Mirage from left to right. You can drive all four right away.

The main menu shows just the archipelago name beside the emblem. The chase camera rises above nearby traffic. Steep slopes can make the car slide or roll, and the wheels can leave the ground over a crest. Slow down before a pothole.

A punctured wheel now shows a bare metal rim, even after you reload a save. In 2.5.0, the rim throws sparks and makes a scraping sound as you drive. You can still move forward and reverse on four bare rims, but acceleration and steering suffer. Check the indicator by the speedometer. In solo play, stop and open **Shops → Change tires**. Tire changes are free and preserve body damage and cargo.

Open **Jobs** (**N**) to compare four routes, payouts and eligible vehicles. Pick **Start now** to go straight to the pickup or **Route only** to drive there yourself. The bonus timer starts at the first marker. In **Shops** (**B**), buy an upgrade or follow directions to a store for a 20% discount.

Choose **Continue game** to resume your old save. To play together after the update, everyone should reload the page. The host can then create a new room and share its link.

You can take over a stopped or slow car. Hitting the driver through a window ejects them while the car coasts. Collisions dent the panels, and individual windows can break. Stay clear of flames after an explosion. They damage people and vehicles until the fire dies out.

**Play with friends** → choose a mode → **Host a room** → **Copy link**. Send the whole link to your friends. They open it and press **Connect**. Once everyone is in, the host starts the game and keeps the tab open. Create a fresh room to invite new players after the match starts.

Explore and demolish the city in **Free roam** with 2–4 players. Two players can also take on the nine missions of **Operation Low Tide** together or play a timed duel. Solo saves stay in the browser, separate from multiplayer. Direct WebRTC connections may be blocked by some networks. Try Chrome on a computer or switch networks if needed.

## Авторские права

© 2026 ultim8digital@gmail.com

[Библиотеки, модели, шрифты и текстуры · Third-party credits](./CREDITS.txt)
