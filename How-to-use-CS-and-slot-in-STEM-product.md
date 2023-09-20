In this article, we discuss about how to use `slot` and `chip_select`.
Let's take STEM and AIO modules for examples.

```python
AI_enableCS(slot, chip_select, timeout=timeout)
```

## STEM
- The following figure illustrates the STEM product, and you could see C1, C2, C3 and C4
- C1 represents slot=1
- C2 represents slot=2
- C3 represents slot=3
- C4 represents slot=4
 <img src="https://github.com/WPC-Systems-Ltd/WPC_Python_driver_release/assets/45706135/d631fa67-1b58-4ff3-88ba-17c9935f729b" width="450" height="250" />

## 24ch-AIO module
- The following figure illustrates the AIO modules, and you could see T1, T2, T3 and T4
- T1 represents chip_select=0 (AI 0-7)
- T2 represents chip_select=1 (AI 8-15) 
- T3 represents chip_select=2 (AI 16-23)
- T4 (AO 0~7)
<img src="https://github.com/WPC-Systems-Ltd/WPC_Python_driver_release/assets/45706135/8d53216f-6a79-421a-ac47-951342348036" width="450" height="450" />

## How to read AI data simultaneously with AI (0-7) and AI (8-15) in slot1?

```python
slot=1 
chip_select=[0, 2]
AI_enableCS(slot, chip_select, timeout=timeout)
AI_readOnDemand(slot, timeout=timeout)
```

### AI_readOnDemand will return 1D list

```python
data:
          [CH0, CH1, CH2, CH3, CH4, CH5, CH6, CH7, CH0, CH1, CH2, CH3, CH4, CH5, CH6, CH7]
          |                                       |                                      |
          |-------------->   CS0   <--------------|------------->   CS2   <------------- |
　
```

### AI_readStreaming will return 2D list

```python
data:
          [CH0, CH1, CH2, CH3, CH4, CH5, CH6, CH7, CH0, CH1, CH2, CH3, CH4, CH5, CH6, CH7]
          |                                       |                                      |
          |-------------->   CS0   <--------------|------------->   CS2   <------------- |
[sample0]
[sample1]
   .
   .
   .
[sampleN]
```
