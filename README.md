# OnboardLED

STM32F103C8T6（Blue Pill）板载 LED 闪烁练习，CubeMX 生成（HAL 库 + Makefile）。

## 核心要点
- 板载用户灯接 **PC13**，**低电平点亮**（亮 = `GPIO_PIN_RESET`，灭 = `GPIO_PIN_SET`）。
- 主循环（`Core/Src/main.c`）：
  ```c
  HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
  HAL_Delay(500); // 500ms 翻转一次 = 1s 一个闪烁周期（当前代码写的 1000，周期为 2s）
  ```

## 编译与烧录
```bash
make                                            # 生成 build/OnboardLED.bin
st-flash write build/OnboardLED.bin 0x08000000   # ST-Link 烧录
```

## 仓库
https://github.com/txy2023/OnboardLED.git （分支 `main`）
