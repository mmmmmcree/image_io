# lcf::image_io

面向现代 C++（C++23+）的图像表示与编解码 I/O 协议库，围绕 `std::byte` 与 `std::mdspan` 提供零第三方依赖的像素存储、多维视图与可插拔编解码接入层。

> 占位文档 · 尚未确定最终 C++ API。

## 核心方向

- **标准库优先的底层与视图模型**：底层以 `std::byte`（支持 PMR 与对齐约束）搭配完整的 `ImageDescriptor`（像素格式、色彩空间/Alpha、Mipmap、Array/Cubemap、块压缩与行步长布局），在此之上提供 `std::mdspan<..., std::layout_stride>` 多维视图，天然支持 GPU 行对齐 padding 与子区域切片。
- **两阶段零拷贝解码协议**：通过 `probe`（解析头信息与精确存储预算）+ `decode_into`（直接解码到调用方提供的 PMR 或 GPU Staging 缓冲视图），避免多余的整图内存分配与拷贝。
- **编解码后端协议解耦**：核心不内置具体格式编解码实现，PNG、JPEG、WebP、EXR、DDS、KTX2 等编解码器均由使用者按协议自由接入。
- **非目标**：不耦合窗口系统或特定图形 API 纹理对象，只负责 CPU 侧图像表示与 I/O 协议。
