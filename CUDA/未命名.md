`__launch_bounds__(256, 2)` 可以理解成：

> 我的 Kernel 每个 Block 最多使用 256 个线程，希望编译器控制资源使用，让 SM 有能力同时驻留至少两个这样的 Block