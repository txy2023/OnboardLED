# OnboardLED

STM32F103C8T6（Blue Pill）板载 LED 闪烁练习，CubeMX 生成（HAL 库 + Makefile）。

## 核心要点
- 板载用户灯接 **PC13**，**低电平点亮**（亮 = `GPIO_PIN_RESET`，灭 = `GPIO_PIN_SET`）。
- 主循环（`Core/Src/main.c`）：先拉低点亮，再翻转移到高电平熄灭，**亮 5s → 灭 1s** 循环（周期 6s）。
  ```c
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET); // 输出低电平，点亮
  HAL_Delay(5000);                                      // 亮 5s
  HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);                // 翻转为高电平，熄灭
  HAL_Delay(1000);                                      // 灭 1s
  ```

## 编译与烧录
```bash
make                                            # 生成 build/OnboardLED.bin
st-flash write build/OnboardLED.bin 0x08000000   # ST-Link 烧录
```

## 仓库
https://github.com/txy2023/OnboardLED.git （分支 `main`）
