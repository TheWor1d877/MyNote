## ZeRO
ZeRO（Zero Redundancy Optimizer）是 DeepSpeed 提出的一种分布式显存优化技术。
它要解决的问题是：数据并行中，每张 GPU 都保存完整模型状态，造成大量重复显存占用。

ZeRO将这些状态分片（Sharding）到不同 GPU，而不是让每张 GPU 都保存完整副本。

|状态|普通 DP|ZeRO-1|ZeRO-2|ZeRO-3|
|---|---|---|---|---|
|Parameters|完整复制|完整复制|完整复制|分片|
|Gradients|完整复制|完整复制|分片|分片|
|Optimizer States|完整复制|分片|分片|分片|

三个阶段是逐步增加分片范围：
- **Stage 1**：只分片 Optimizer States。
- **Stage 2**：分片 Optimizer States 和 Gradients。
- **Stage 3**：Parameters、Gradients、Optimizer States 全部分片。

#### ZeRO-3需要额外通信：
普通 DP 和 ZeRO-1/2 中，Parameters 仍然完整保存在每张 GPU 上，因此计算时可以直接读取本地权重。ZeRO-3 中，每张 GPU 只持有部分 Parameters。但执行一个 Linear Layer 时，需要使用完整的权重矩阵。

**Forward 阶段**
1. 每张 GPU 持有自己的参数分片。
2. 通过 All-Gather 收集当前计算所需的完整参数。
3. 执行当前层计算。
4. 参数在不再需要时可以释放完整副本，保留本地分片。

**Backward 阶段**
5. 重新获取反向计算所需的参数。
6. 执行反向计算。
7. 计算出的梯度通过 Reduce-Scatter 分发并规约到对应的参数所有者。
8. 每张 GPU 只保留自己的梯度分片。

ZeRO-3 并不是把所有参数一次性全部 All-Gather，而是可以按层或参数单元进行收集，并通过 Prefetch 提前准备后续参数。

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1400 900" width="1400" height="900"
     font-family="-apple-system, 'PingFang SC', 'Microsoft YaHei', 'Noto Sans CJK SC', 'Segoe UI', sans-serif">
  <defs>
    <marker id="arrSolid" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 Z" fill="#4A90D9"/>
    </marker>
    <marker id="arrDash" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 Z" fill="#7FB3E6"/>
    </marker>
    <marker id="arrRed" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 Z" fill="#E74C3C"/>
    </marker>
  </defs>

  <!-- 背景 -->
  <rect x="0" y="0" width="1400" height="900" fill="#FFFFFF"/>

  <!-- 顶部标题栏 -->
  <text x="24" y="42" font-size="26" font-weight="700" fill="#0F172A">ZeRO-3 参数分片与通信流程</text>
  <text x="24" y="66" font-size="13.5" fill="#64748B">DP / ZeRO-1/2：参数完整常驻本地  │  ZeRO-3：参数分片 + 按需 All-Gather + 梯度 Reduce-Scatter</text>
  <line x1="20" y1="82" x2="1380" y2="82" stroke="#E2E8F0" stroke-width="1"/>

  <!-- ================= 左栏：对比栏 ================= -->
  <rect x="20" y="92" width="184" height="688" rx="14" fill="#F8FAFC" stroke="#E2E8F0" stroke-width="1"/>
  <text x="112" y="122" text-anchor="middle" font-size="15" font-weight="700" fill="#334155">DP / ZeRO-1/2</text>
  <text x="112" y="142" text-anchor="middle" font-size="12" fill="#64748B">每张 GPU 常驻完整参数</text>

  <!-- GPU0 完整参数 -->
  <rect x="30" y="162" width="164" height="100" rx="10" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1"/>
  <text x="42" y="186" font-size="13" font-weight="700" fill="#1E293B">GPU0</text>
  <rect x="60" y="196" width="26" height="24" fill="#4A90D9" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="86" y="196" width="26" height="24" fill="#50B86C" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="112" y="196" width="26" height="24" fill="#F5A623" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="138" y="196" width="26" height="24" fill="#9B59B6" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="60" y="196" width="104" height="24" rx="2" fill="none" stroke="#94A3B8" stroke-width="1"/>
  <text x="112" y="244" text-anchor="middle" font-size="12" fill="#475569">完整参数常驻</text>

  <!-- GPU1 完整参数 -->
  <rect x="30" y="280" width="164" height="100" rx="10" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1"/>
  <text x="42" y="304" font-size="13" font-weight="700" fill="#1E293B">GPU1</text>
  <rect x="60" y="314" width="26" height="24" fill="#4A90D9" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="86" y="314" width="26" height="24" fill="#50B86C" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="112" y="314" width="26" height="24" fill="#F5A623" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="138" y="314" width="26" height="24" fill="#9B59B6" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="60" y="314" width="104" height="24" rx="2" fill="none" stroke="#94A3B8" stroke-width="1"/>
  <text x="112" y="362" text-anchor="middle" font-size="12" fill="#475569">完整参数常驻</text>

  <!-- GPU2 完整参数 -->
  <rect x="30" y="398" width="164" height="100" rx="10" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1"/>
  <text x="42" y="422" font-size="13" font-weight="700" fill="#1E293B">GPU2</text>
  <rect x="60" y="432" width="26" height="24" fill="#4A90D9" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="86" y="432" width="26" height="24" fill="#50B86C" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="112" y="432" width="26" height="24" fill="#F5A623" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="138" y="432" width="26" height="24" fill="#9B59B6" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="60" y="432" width="104" height="24" rx="2" fill="none" stroke="#94A3B8" stroke-width="1"/>
  <text x="112" y="480" text-anchor="middle" font-size="12" fill="#475569">完整参数常驻</text>

  <!-- GPU3 完整参数 -->
  <rect x="30" y="516" width="164" height="100" rx="10" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="1"/>
  <text x="42" y="540" font-size="13" font-weight="700" fill="#1E293B">GPU3</text>
  <rect x="60" y="550" width="26" height="24" fill="#4A90D9" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="86" y="550" width="26" height="24" fill="#50B86C" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="112" y="550" width="26" height="24" fill="#F5A623" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="138" y="550" width="26" height="24" fill="#9B59B6" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="60" y="550" width="104" height="24" rx="2" fill="none" stroke="#94A3B8" stroke-width="1"/>
  <text x="112" y="598" text-anchor="middle" font-size="12" fill="#475569">完整参数常驻</text>

  <line x1="40" y1="652" x2="184" y2="652" stroke="#E2E8F0" stroke-width="1"/>
  <text x="112" y="686" text-anchor="middle" font-size="12" fill="#64748B">计算直接读本地，</text>
  <text x="112" y="708" text-anchor="middle" font-size="12" fill="#64748B">无 All-Gather</text>

  <!-- ================= Row 1 初始 ================= -->
  <rect x="216" y="92" width="1164" height="164" rx="12" fill="#FAFBFD" stroke="#E2E8F0" stroke-width="1"/>
  <text x="262" y="113" font-size="13" font-weight="700" fill="#334155">初始状态：参数已分片</text>
  <circle cx="240" cy="174" r="10.5" fill="#334155"/>
  <text x="240" y="178" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">1</text>

  <!-- Row1 GPU0：仅蓝色分片 -->
  <rect x="266" y="122" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="141" font-size="12.5" font-weight="700" fill="#334155">GPU0</text>
  <rect x="346" y="128" width="18" height="16" rx="3" fill="#4A90D9"/>
  <rect x="367" y="128" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="388" y="128" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="409" y="128" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>

  <!-- Row1 GPU1：仅绿色分片 -->
  <rect x="266" y="154" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="173" font-size="12.5" font-weight="700" fill="#334155">GPU1</text>
  <rect x="346" y="160" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="367" y="160" width="18" height="16" rx="3" fill="#50B86C"/>
  <rect x="388" y="160" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="409" y="160" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>

  <!-- Row1 GPU2：仅橙色分片 -->
  <rect x="266" y="186" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="205" font-size="12.5" font-weight="700" fill="#334155">GPU2</text>
  <rect x="346" y="192" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="367" y="192" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="388" y="192" width="18" height="16" rx="3" fill="#F5A623"/>
  <rect x="409" y="192" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>

  <!-- Row1 GPU3：仅紫色分片 -->
  <rect x="266" y="218" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="237" font-size="12.5" font-weight="700" fill="#334155">GPU3</text>
  <rect x="346" y="224" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="367" y="224" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="388" y="224" width="18" height="16" rx="3" fill="#F8FAFC" stroke="#CBD5E1" stroke-width="1" stroke-dasharray="3 2"/>
  <rect x="409" y="224" width="18" height="16" rx="3" fill="#9B59B6"/>

  <text x="844" y="172" text-anchor="middle" font-size="15" font-weight="700" fill="#1E293B">仅本地 1/4 参数分片</text>
  <text x="844" y="196" text-anchor="middle" font-size="12" fill="#64748B">其余 3/4 参数分片在其它 GPU 上</text>

  <!-- ================= Row 2 Forward：All-Gather ================= -->
  <rect x="216" y="266" width="1164" height="164" rx="12" fill="#FAFBFD" stroke="#E2E8F0" stroke-width="1"/>
  <text x="262" y="287" font-size="13" font-weight="700" fill="#334155">Forward：All-Gather 参数</text>
  <circle cx="240" cy="324" r="10.5" fill="#334155"/>
  <text x="240" y="328" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">2</text>
  <circle cx="240" cy="348" r="10.5" fill="#334155"/>
  <text x="240" y="352" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">3</text>
  <circle cx="240" cy="372" r="10.5" fill="#334155"/>
  <text x="240" y="376" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">4</text>

  <!-- Row2 GPU 方块 -->
  <rect x="266" y="296" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="315" font-size="12.5" font-weight="700" fill="#334155">GPU0</text>
  <rect x="401" y="301" width="26" height="18" rx="4" fill="#4A90D9" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="266" y="328" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="347" font-size="12.5" font-weight="700" fill="#334155">GPU1</text>
  <rect x="401" y="333" width="26" height="18" rx="4" fill="#50B86C" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="266" y="360" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="379" font-size="12.5" font-weight="700" fill="#334155">GPU2</text>
  <rect x="401" y="365" width="26" height="18" rx="4" fill="#F5A623" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="266" y="392" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="411" font-size="12.5" font-weight="700" fill="#334155">GPU3</text>
  <rect x="401" y="397" width="26" height="18" rx="4" fill="#9B59B6" stroke="#FFFFFF" stroke-width="1.5"/>

  <!-- Row2 All-Gather 实线箭头 -->
  <line x1="442" y1="310" x2="736" y2="346" stroke="#4A90D9" stroke-width="2" marker-end="url(#arrSolid)"/>
  <line x1="442" y1="342" x2="736" y2="354" stroke="#4A90D9" stroke-width="2" marker-end="url(#arrSolid)"/>
  <line x1="442" y1="374" x2="736" y2="362" stroke="#4A90D9" stroke-width="2" marker-end="url(#arrSolid)"/>
  <line x1="442" y1="406" x2="736" y2="370" stroke="#4A90D9" stroke-width="2" marker-end="url(#arrSolid)"/>

  <!-- Row2 完整权重矩阵 -->
  <text x="844" y="322" text-anchor="middle" font-size="12" font-weight="700" fill="#475569">完整参数（当前层）</text>
  <rect x="740" y="332" width="52" height="52" fill="#4A90D9" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="792" y="332" width="52" height="52" fill="#50B86C" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="844" y="332" width="52" height="52" fill="#F5A623" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="896" y="332" width="52" height="52" fill="#9B59B6" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="740" y="332" width="208" height="52" rx="4" fill="none" stroke="#475569" stroke-width="1.2"/>

  <text x="964" y="352" font-size="14" font-weight="700" fill="#1E293B">All-Gather 当前层参数 → Forward 计算</text>
  <text x="964" y="376" font-size="12" fill="#64748B">按层/参数单元收集，可 Prefetch 下一层</text>
  <text x="844" y="407" text-anchor="middle" font-size="12" fill="#64748B">计算后释放完整副本，保留本地分片</text>

  <!-- ================= Row 3 Backward：重新 All-Gather ================= -->
  <rect x="216" y="440" width="1164" height="164" rx="12" fill="#FAFBFD" stroke="#E2E8F0" stroke-width="1"/>
  <text x="262" y="461" font-size="13" font-weight="700" fill="#334155">Backward：重新 All-Gather 参数</text>
  <circle cx="240" cy="508" r="10.5" fill="#334155"/>
  <text x="240" y="512" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">5</text>
  <circle cx="240" cy="532" r="10.5" fill="#334155"/>
  <text x="240" y="536" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">6</text>

  <!-- Row3 GPU 方块 -->
  <rect x="266" y="470" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="489" font-size="12.5" font-weight="700" fill="#334155">GPU0</text>
  <rect x="401" y="475" width="26" height="18" rx="4" fill="#4A90D9" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="266" y="502" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="521" font-size="12.5" font-weight="700" fill="#334155">GPU1</text>
  <rect x="401" y="507" width="26" height="18" rx="4" fill="#50B86C" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="266" y="534" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="553" font-size="12.5" font-weight="700" fill="#334155">GPU2</text>
  <rect x="401" y="539" width="26" height="18" rx="4" fill="#F5A623" stroke="#FFFFFF" stroke-width="1.5"/>
  <rect x="266" y="566" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="585" font-size="12.5" font-weight="700" fill="#334155">GPU3</text>
  <rect x="401" y="571" width="26" height="18" rx="4" fill="#9B59B6" stroke="#FFFFFF" stroke-width="1.5"/>

  <!-- Row3 重新 All-Gather 虚线箭头 -->
  <line x1="442" y1="484" x2="736" y2="520" stroke="#7FB3E6" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#arrDash)"/>
  <line x1="442" y1="516" x2="736" y2="528" stroke="#7FB3E6" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#arrDash)"/>
  <line x1="442" y1="548" x2="736" y2="536" stroke="#7FB3E6" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#arrDash)"/>
  <line x1="442" y1="580" x2="736" y2="544" stroke="#7FB3E6" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#arrDash)"/>

  <!-- Row3 完整参数矩阵 -->
  <text x="844" y="496" text-anchor="middle" font-size="12" font-weight="700" fill="#475569">完整参数（反向所需）</text>
  <rect x="740" y="506" width="52" height="52" fill="#4A90D9" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="792" y="506" width="52" height="52" fill="#50B86C" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="844" y="506" width="52" height="52" fill="#F5A623" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="896" y="506" width="52" height="52" fill="#9B59B6" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="740" y="506" width="208" height="52" rx="4" fill="none" stroke="#475569" stroke-width="1.2"/>

  <text x="964" y="526" font-size="14" font-weight="700" fill="#1E293B">重新 All-Gather 反向所需参数 → 反向计算</text>
  <text x="964" y="550" font-size="12" fill="#64748B">与 Forward 相同来源，按需再次收集</text>
  <text x="844" y="581" text-anchor="middle" font-size="12" fill="#64748B">与 Forward 相同：用完即释放完整副本</text>

  <!-- ================= Row 4 梯度：Reduce-Scatter ================= -->
  <rect x="216" y="614" width="1164" height="164" rx="12" fill="#FAFBFD" stroke="#E2E8F0" stroke-width="1"/>
  <text x="262" y="635" font-size="13" font-weight="700" fill="#334155">梯度：Reduce-Scatter 回各 GPU</text>
  <circle cx="240" cy="682" r="10.5" fill="#334155"/>
  <text x="240" y="686" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">7</text>
  <circle cx="240" cy="706" r="10.5" fill="#334155"/>
  <text x="240" y="710" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">8</text>

  <!-- Row4 GPU 方块（红色描边 shard 表示梯度分片） -->
  <rect x="266" y="644" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="663" font-size="12.5" font-weight="700" fill="#334155">GPU0</text>
  <rect x="401" y="649" width="26" height="18" rx="4" fill="#4A90D9" stroke="#E74C3C" stroke-width="2"/>
  <text x="414" y="662" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">g</text>
  <rect x="266" y="676" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="695" font-size="12.5" font-weight="700" fill="#334155">GPU1</text>
  <rect x="401" y="681" width="26" height="18" rx="4" fill="#50B86C" stroke="#E74C3C" stroke-width="2"/>
  <text x="414" y="694" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">g</text>
  <rect x="266" y="708" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="727" font-size="12.5" font-weight="700" fill="#334155">GPU2</text>
  <rect x="401" y="713" width="26" height="18" rx="4" fill="#F5A623" stroke="#E74C3C" stroke-width="2"/>
  <text x="414" y="726" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">g</text>
  <rect x="266" y="740" width="172" height="28" rx="6" fill="#F1F5F9" stroke="#CBD5E1" stroke-width="1"/>
  <text x="280" y="759" font-size="12.5" font-weight="700" fill="#334155">GPU3</text>
  <rect x="401" y="745" width="26" height="18" rx="4" fill="#9B59B6" stroke="#E74C3C" stroke-width="2"/>
  <text x="414" y="758" text-anchor="middle" font-size="12" font-weight="700" fill="#FFFFFF">g</text>

  <!-- Row4 Reduce-Scatter 红色箭头（从完整梯度散射回各 GPU） -->
  <line x1="738" y1="694" x2="444" y2="658" stroke="#E74C3C" stroke-width="2.2" marker-end="url(#arrRed)"/>
  <line x1="738" y1="702" x2="444" y2="690" stroke="#E74C3C" stroke-width="2.2" marker-end="url(#arrRed)"/>
  <line x1="738" y1="710" x2="444" y2="722" stroke="#E74C3C" stroke-width="2.2" marker-end="url(#arrRed)"/>
  <line x1="738" y1="718" x2="444" y2="754" stroke="#E74C3C" stroke-width="2.2" marker-end="url(#arrRed)"/>

  <!-- Row4 完整梯度矩阵 -->
  <text x="844" y="670" text-anchor="middle" font-size="12" font-weight="700" fill="#B91C1C">完整梯度</text>
  <rect x="740" y="680" width="52" height="52" fill="#4A90D9" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="792" y="680" width="52" height="52" fill="#50B86C" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="844" y="680" width="52" height="52" fill="#F5A623" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="896" y="680" width="52" height="52" fill="#9B59B6" stroke="#FFFFFF" stroke-width="2"/>
  <rect x="740" y="680" width="208" height="52" rx="4" fill="none" stroke="#E74C3C" stroke-width="1.8"/>

  <text x="964" y="700" font-size="14" font-weight="700" fill="#C0392B">Reduce-Scatter → 每卡仅保留梯度分片</text>
  <text x="964" y="724" font-size="12" fill="#64748B">规约后每张 GPU 只保留自己负责的梯度分片</text>
  <text x="844" y="755" text-anchor="middle" font-size="12" fill="#64748B">按分片归属规约，各卡只留 1/4</text>

  <!-- ================= 底部图例条 ================= -->
  <rect x="20" y="796" width="1360" height="82" rx="12" fill="#F8FAFC" stroke="#E2E8F0" stroke-width="1"/>

  <rect x="48" y="828" width="18" height="18" rx="3" fill="#4A90D9"/>
  <rect x="72" y="828" width="18" height="18" rx="3" fill="#50B86C"/>
  <rect x="96" y="828" width="18" height="18" rx="3" fill="#F5A623"/>
  <rect x="120" y="828" width="18" height="18" rx="3" fill="#9B59B6"/>
  <text x="152" y="843" font-size="13" fill="#334155">4 色 = 4 个参数分片（GPU0 ~ GPU3）</text>

  <line x1="430" y1="837" x2="478" y2="837" stroke="#4A90D9" stroke-width="2" marker-end="url(#arrSolid)"/>
  <text x="492" y="843" font-size="13" fill="#334155">All-Gather（Forward）</text>

  <line x1="720" y1="837" x2="768" y2="837" stroke="#7FB3E6" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#arrDash)"/>
  <text x="782" y="843" font-size="13" fill="#334155">重新获取（Backward）</text>

  <line x1="1070" y1="837" x2="1118" y2="837" stroke="#E74C3C" stroke-width="2.2" marker-end="url(#arrRed)"/>
  <text x="1132" y="843" font-size="13" fill="#334155">Reduce-Scatter（梯度分片）</text>
</svg>
