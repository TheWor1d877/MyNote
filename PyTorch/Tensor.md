PyTorch Tensor 是一份数据的逻辑描述，它关联底层内存，并记录数据的形状、类型、设备和布局

## Tensor内存模型
Tensor Metadata 描述数据的逻辑组织方式，Storage 对应实际的数据存储。
```mermaid
flowchart TD
    TM["<b>Tensor Metadata (元数据)</b><br/>• Shape: 数据维度<br/>• Stride: 内存步长<br/>• Dtype: 数据类型<br/>• Device: CPU / CUDA<br/>• Storage Offset: 数据起始偏移"]
    
    Storage["<b>Storage (底层存储)</b><br/>管理 Tensor 关联的数据存储及其容量。"]
    
    CPU["<b>CPU RAM</b><br/>主机内存"]
    GPU["<b>GPU VRAM</b><br/>设备显存"]

    TM --> Storage
    Storage --> CPU
    Storage --> GPU

    %% 样式设置（还原原图配色）
    style TM fill:#0d1b2a,stroke:#1b263b,stroke-width:2px,color:#ffffff,text-align:left
    style Storage fill:#0b2920,stroke:#1b4332,stroke-width:2px,color:#ffffff,text-align:left
    style CPU fill:#1f1f1f,stroke:#333333,stroke-width:2px,color:#ffffff
    style GPU fill:#1f1f1f,stroke:#333333,stroke-width:2px,color:#ffffff
```
