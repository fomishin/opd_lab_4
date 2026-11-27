# Обзор прототипа: InteractiveCoinSystem

Документация составлена по результатам исследования проекта Unreal Engine 5 (`InteractiveCoinSystem.uproject`).

## 1. Конфигурация проекта (`Config/DefaultEngine.ini`)

- **Название игры:** `InteractiveCoinSystem`
- **Целевая платформа:** `Desktop` (графика `Maximum`), целевой список платформ в `.uproject`: `Linux`, `Mac`, `Windows`, `WindowsNoEditor`
- **Фиксированный FPS:** `bUseFixedFrameRate=True`, `FixedFrameRate=60.0`
- **Сглаживание:** `r.AntiAliasingMethod=2` (TAA)
- **GameInstance:** `/Game/InteractiveCoinSystem/GameInstance/Game_Instance_BP.Game_Instance_BP_C`
- **Стартовая карта (Editor и Game):** `/Game/InteractiveCoinSystem/Maps/ExampleLevel.ExampleLevel`

## 2. Структура `Content/InteractiveCoinSystem/`

- **`Maps/`** — основной уровень `ExampleLevel.umap` (переведён в режим World Partition + One File Per Actor; внешние акторы хранятся в `Content/__ExternalActors__/InteractiveCoinSystem/Maps/ExampleLevel/` и `ExampleLevel_WP/`), а также HLOD-слои (`ExampleLevel_HLODLayer_Instanced`, `ExampleLevel_HLODLayer_Merged`).
- **`Blueprints/`** — игровая логика и интерактивные объекты:
  - *Монеты и сплайны:* `Circle_Coin_Spline_BP`, `Instance_Coin_Spline_BP`, `Interactive_Coin_Spline_BP`, `Interp_Movement_Coin_Spline_BP`, `Loop_Coin_Spline_BP`, `Moving_Coin_Spline_BP`, `Rotating_Coin_Spline_BP`, `Translucent_Coin_BP`, `Translucent_Instance_Coin_Spline_BP`.
  - *Испытания и интерактивные элементы:* `Blue_Coin_Challenge_BP` / `Blue_Coin_Challenge_Pad_BP`, `Green_Coin_Challenge_BP` / `Green_Coin_Challenge_Pad_BP`, `Escaping_Coin_Challenge_BP`, `Press_Pad_Challenge_BP` / `Press_Pad_Challenge_Reward_BP`, `Ring_Challenge_BP`.
  - *Препятствия и платформы:* `Block_BP`, `Bounce_Pad_BP`, `Moving_Pads_BP`, `Moving_Platform_BP`, `Rotating_Cog_BP`, `Rotating_Platform_BP`, `Switch_Platform_BP`.
  - *Компоненты (`Blueprint_Components/`):* `Interp_Movement_Coin_Component_BP`, `Loop_Coin_Component_BP`.
  - *Интерфейсы (`Blueprint_Interfaces/`):* `Coin_Systems_Interface_BP`, `Game_Instance_Interface_BP`.
  - *Спавнеры (`Blueprint_Spawns/`):* `Coin_Spawn_1_BP`, `Coin_Spawn_2_BP`, `Gem_BP`, `Translucent_Coin_Spawn_BP`.
- **`Demo/`** — демонстрационный персонаж и управление:
  - *Персонаж:* `CharacterBlueprint/Player_Bot_BP.uasset` (скелетный меш `Bot_SKM`, анимационный блюпринт `Bot_AmimationBlueprint`, анимации `Idle`, `Walk`, `Run`, `Jump`, `Fall`, `LandIdle` и `Walk_BlendSpace1D`).
  - *Ввод (Enhanced Input):* `Input/Default_IMC.uasset` и Input Actions (`Move_IA`, `Look_IA`, `Jump_IA`).
- **`GameInstance/`** — `Game_Instance_BP.uasset`.
- **`Widget/`** — UI-виджет `Guide_Widget_BP.uasset`.
- **`NiagaraSystems/`** — визуальные эффекты (`Block_Burst_NS`, `Glow_NS`, `Pickup_NS`, `Pickup_White_NS`, `Ring_Burst_NS`).
- **`Audio/`** — звуковые эффекты (`Wav/`) и Sound Cues (`Cues/`).
- **`Meshes/`, `Materials/`, `Textures/`, `Fonts/`, `PhysicalMaterial/`** — визуальные и физические ассеты уровня.

## 3. Внешние ресурсы и инфраструктура Git

- **Git Submodule (`ContentSharedAssets/`):** подключён репозиторий `https://github.com/slonopotamus/effectbox`. После клонирования инициализируется командами:
  ```bash
  git submodule init
  git submodule update
  ```
- **Git LFS (`.gitattributes`):** бинарные ассеты (`.uasset`, `.umap` и др.) отслеживаются через LFS.
- **Git Hooks (`.githooks/`):** настроен `pre-commit`, блокирующий коммит файлов из `Saved/`, `Intermediate/`, `Binaries/`, `DerivedDataCache/`, `.vs/` и файлов тяжелее 50 МБ без LFS. Активация:
  ```bash
  git config core.hooksPath .githooks
  ```
