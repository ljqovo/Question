### Chat GPT聊天链接
https://chatgpt.com/share/6b2a486d-1b30-83ec-9c17-e105f6d93cdb?no_universal_links=1  
  
杂散图片示例：  
<img width="1680" height="1018" alt="image" src="https://github.com/user-attachments/assets/d7d2f890-e95c-4872-8e3e-a4c8879255bc" />

可以发现杂散之间的频率差和信号输入频率是一致的，这个结论更改信号源频率依旧成立  
询问Chat GPT得出杂散为高次谐波混叠（待学习）造成，解决方法可以加一个抗混叠滤波器（未落实），查询ADS1675芯片手册发现芯片有两种滤波器模式：  
1、低延迟滤波器  
2、宽带滤波器  
其中宽带滤波器的抑制效果比较好，测试一直用的是低延迟滤波器模式，将低延迟滤波器模式改为宽带滤波器模式后杂散消失。
