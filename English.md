#### Общее
* Настройка - Внутриигровые настройки(/cfg) или в файле ShestakUI\Config\Settings.lua.
* Разрешение экрана - Любое разрешение экрана выше 1280 пикселей по горизонтали.
* Режим - Во весь экран или оконный режим с включенной опцией "Постоянный размер".
#### Установка
<details>
  <summary>Основная</summary>

```
* Удалите папку "Interface\AddOns" или сделайте резервную копию.
* Скопируйте содержимое архива в папку "Interface\AddOns\".
```
</details>
<details>
  <summary>Дополнительная</summary>

```lua
* Если у Вас установлен MSBT: В игре введите команду "/settings msbt".
* Если у Вас установлен DBM: В игре введите команду "/settings dbm".
* Если у Вас установлен DXE: В игре введите команду "/settings dxe".
* Если у Вас установлен Skada: В игре введите команду "/settings skada".
```
</details>

#### Консольные команды

  <details>
    <summary>Основные команды</summary>

```lua
/config, /cfg       Open interface settings.
/moveui             Moving interface elements.
/hb                 Binding keys.
/rl                 Reload interface.
/rc                 Activates a ready check.
/gm                 Opens GM frame.
/rd                 Disband party or raid.
/convert            Convert to party or raid.
/uihelp             Description of commands.
/en ADDON_NAME      Enable addon. Changes will be made after UI reload. Example: /en Filger
/dis ADDON_NAME     Disable addon. Example: /dis Filger
```
</details>

<details>
  <summary>Команды настроек</summary>

```lua
/resetui            Resets general settings to default.
/resetuf            Resets the unit frames to their default position.
/resetconfig        Resets ShestakUI_Config settings.
/resetstats         Resets the statistics of gold and time spent.
/settings msbt      Applies settings to MSBT.
/settings dbm       Applies settings to DBM.
/settings skada     Applies settings to Skada.
/settings all       Applies settings to all addons.
```
</details>

<details>
  <summary>Команды модулей</summary>

```lua
/litestats, /ls     Help for LiteStats.
/dbmtest            DBM test mode.
/enemycd            Enemy cooldown test.
/raidcd             Raid cooldown test.
/pulsecd            Self cooldown pulse test.
/threat             Threat meter test.
/testuf             Unit frame test.
/bags               Managing bags.
/xct                Manage the combat text.
/testroll           Test group roll.
```
</details>

<details>
  <summary>Дополнительные команды</summary>

```lua
/heal               Switches to "Heal" layout.
/dps                Switches to "DPS" layout.
/farmmode, /fm      Increases the minimap.
/tt                 Whisper target.
/ainv               Enabling automatic invitation.
/align              Grid alignment interface.
```
</details>