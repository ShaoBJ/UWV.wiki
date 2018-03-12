# Chap 3. 效果细节

    现在我们已经介绍了效果插件的基础知识，我们将介绍一些细节以改进效果。 并非每个部分都与每个插件相关，因此请随时使用PDF文档书签跳至与当前项目相关的部分。
### 免费代码== 好的
    
    After Effects为插件提供尽可能多的信息和支持代码。 使用我们的函数套件和回调函数来获取不同时间的参数值（包括源素材）。 使用我们的内存分配套件来避免与主机竞争资源。 使用我们的图像处理套件来复制，填充，混合和卷积图像，并在颜色空间之间进行转换。 获取有关应用于图层的蒙版的信息。 还提供ANSI仿真和数学实用程序套件，以及有关应用程序，用户，序列号和当前绘图上下文的信息。   
    以前版本的After Effects为许多常见任务提供了功能。 当我们移动到支持更深的颜色时，这些被移动到功能套件。 尽可能使用更新的功能套件; 事情会更好。 使用我们的功能套件可以让您的插件紧凑; 你编写并测试更少的代码。 这些功能经过测试，优化并由我们自己的插件使用。 这些功能分配给多个处理器并利用可用的硬件加速。 不，真的，使用提供的功能。
## 访问AE功能套件
    
    如果您正在编写C ++代码，使用AEGP_SuiteHandler可以轻松访问我们的PICA函数套件中的函数，AEGP_SuiteHandler会在需要时自动获取套件，并在完成后处理它。 只是像这样实例化处理程序： AEGP_SuiteHandler suites(in_data->pica_basicP);   
    之后，您可以调用任何套件中的任何函数，如下所示：   PF_Handle infoH = suites.HandleSuite1()>host_new_handle(sizeof(MyStruct));    
    如果您必须使用C代码，那么使用PF_Suite_Helper实用程序文件手动获取并释放套件，如Checkout示例项目中所示。 在幕后，这两种方法都使用AcquireSuite获取PICA函数套件，这是PF_InData中指向的SPBasicSuite的成员函数。

### 套件版本
    
    WhizBangSuite1可能提供一个Foobar（）函数，它需要两个参数，而WhizBangSuite2> Foobar（）可能需要三个参数。 虽然套件的每个新版本都取代旧套件，但可以随时获取同一套件的多个版本; 我们绝不会删除或更改之前发布的套件。    
    如果不确定插件主机的功能（除了Premiere以外没有其他第三方主机支持PICA），请尝试获取最新版本，并“回退”到以前的版本。 如果您需要的功能不可用，请警告用户，并返回错误（或在运行于更多“原始”插件主机时回退其他行为）。 请注意，在After Effects插件的其他主机中对这些套件的支持完全类似于曲折的洞穴和段落迷宫。
### 线程
    除非另有证明，否则假定我们套件提供的任何功能都不是线程安全的。 例如，只有您的插件的主线程应该执行任何修改用户界面的操作。
## 内存分配
    
    使用After Effects处理任何重要大小的内存分配。 对于小分配，你可以使用new和delete，但这是例外，而不是规则。 在内存不足的情况下（例如在RAM预览期间），非常重要的一点是插件可以正常处理内存不足的情况，并且不会与After Effects for OS内存竞争。 通过使用我们的内存分配功能，After Effects可以知道何时释放缓存的图像，以避免内存交换。 未能使用我们的功能进行大规模分配会导致锁定，崩溃和技术支持电话。 不要这样做。   
    如果你正在封装现有的C ++类，创建一个基类来实现该类的new和delete，并从中派生出来。 要超载STL，我们不建议您重载全局新建和删除。 而是提供一个分配器作为模板定义的一部分。 通过After Effects传递给您的句柄在您被调用之前会被锁定，并且一旦您返回，就会解锁。
### 表 16: PF_HANDLESUITE1
| 函数 | 作用 |
| :--------:| :----: |
| host_new_handle | 分配一个新的处理过程。 代替 PF_NEW_HANDLE。   PF_Handle (*host_new_handle)(A_HandleSize size); |
| host_lock_handle | 锁定一个处理过程。代替 PF_LOCK_HANDLE。    void* (*host_lock_handle)(PF_Handle pf_handle);|
| host_unlock_handle | 解锁一个处理过程。代替 PF_UNLOCK_HANDLE。 void (*host_unlock_handle)(PF_Handle pf_handle);|
| host_dispose_handle | 释放一个处理过程。代替 PF_DISPOSE_HANDLE。 void (*host_dispose_handle)(PF_Handle pf_handle);|
| host_get_handle_size | 返回传入处理过程的可重分配块的大小（以字节为单位）。代替 PF_GET_HANDLE_SIZE。 A_HandleSize (*host_get_handle_size)(PF_Handle pf_handle);|
| host_resize_handle | 调整一个处理过程的大小。代替 PF_RESIZE_HANDLE。 PF_Err (*host_resize_handle)(A_HandleSize new_sizeL,PF_Handle *handlePH);|

## 图像缓冲区管理函数

    使用这些函数创建并销毁PF_EffectWorlds，并找出它们的位深度。
### 表 17: PF_WORLDSUITE2
| 函数 | 描述 |
| :--------:| :----: |
| PF_NewWorld | 创建一个新的PF_EffectWorld。   PF_Err PF_NewWorld(PF_ProgPtr effect_ref,A_long widthL,A_long heightL,PF_Boolean clear_pixB,PF_PixelFormat pixel_format,PF_EffectWorld *worldP); |
| PF_DisposeWorld |  处理PF_EffectWorld。   PF_Err PF_DisposeWorld(PF_ProgPtr effect_ref,PF_EffectWorld *worldP); |
| PF_GetPixelFormat |  获取给定PF_EffectWorld的像素格式。 PF_Err PF_GetPixelFormat(const PF_EffectWorld *worldP, PF_PixelFormat *pixel_formatP);   pixel_formatP 可以是: PF_PixelFormat_ARGB32 - standard 8-bit RGB，PF_PixelFormat_ARGB64 - 16-bit RGB，PF_PixelFormat_ARGB128 - 32-bit floating point RGB。 |

## 迭代套件
    
    效果通常遍历图像中的所有像素，对每个像素进行过滤。 通过利用After Effects的迭代套件，您可以使After Effects将您的任务重新分配到尽可能多的处理器，并利用特定于硬件的加速。 After Effects还将自动管理进度报告和用户取消。 使用这些套件！ 确保传递给这些迭代器回调的像素处理函数是可重入的。
### 表 18: PF_ITERATE8SUITE1, PF_ITERATE16SUITE1, PF_ITERATEFLOATSUITE1
| 函数 | 作用 |
| :--------:| :----: |
| iterate |  迭代来自源图像的像素，更改它们并填充目标图像。 你可以指定矩形区域的像素迭代; 如果不这样做，After Effects将遍历每个重叠的像素。 您给出一个refcon，然后使用该refcon调用该函数，加上当前像素的x和y坐标，以及指向源图像和目标图像中该像素的指针。 如果你传递一个NULL源，它将遍历dst。 此功能与质量无关。 不要依赖以任何特定顺序遍历的像素。 图像可能是不同CPU的子集，因此在处理After Effects时请考虑所有参数（dst除外）是只读的。 此回调会自动包含进度和中止检查，因此不要在像素函数中这样做。  iterate ( PF_InData *in_data, A_long progress_base, A_long progress_final, PF_EffectWorld *src, const PF_Rect *area, void *refcon, PF_Err (*pix_fn)(void *refcon,A_long x,A_long y,PF_Pixel *in,PF_Pixel *out),PF_EffectWorld *dst); | 
| iterate_origin |  让您指定从输入到输出的偏移量。 例如，如果您的输出缓冲区小于您的输入缓冲区，请将（in_- data> output_origin_x，in_data> output_origin_y）作为原点，并将NULL作为区域，并且此函数将为像素函数适当地偏移src像素指针。iterate_origin ( PF_InData *in_data, A_long progress_base, A_long progress_final, PF_EffectWorld *src, const PF_Rect *area, const PF_Point *origin, void *refcon, PF_Err (*pix_fn)( void *refcon, A_long x, A_long y, PF_Pixel *in, PF_Pixel *out), PF_EffectWorld *dst); |
| iterate_lut |  仅PF_Iterate8Suite。 允许传递查找表（LUT）进行迭代; 您可以为每个颜色通道传递相同或不同的LUT。 如果没有LUT通过，则使用身份LUT。 iterate_lut( PF_InData *in_data, A_long prog_base, A_long prog_final, PF_EffectWorld *src, const PF_Rect *area,  A_u_char *a_lut0, A_u_char *r_lut0, A_u_char *g_lut0, A_u_char *b_lut0, PF_EffectWorld *dst); |
| iterate_origin_non_clip_src | 允许跨越源图层和目标图层交叉点之外的像素进行迭代。 对于这些像素，您将传递一个值为{0,0,0,0}的PF_Pixel。 iterate_origin_non_clip_src( PF_InData *in_data, A_long progress_base, A_long progress_final, PF_EffectWorld *src, const PF_Rect *area, const PF_Point *origin, void *refcon, PF_Err (*pix_fn)( void *refcon, A_long x, A_long y, PF_Pixel *in, PF_Pixel *out), PF_EffectWorld *dst);|
| iterate_generic | 仅PF_Iterate8Suite。 如果你想在每个可用的CPU上执行一次操作，就可以使用这个函数（通过PF_Iterations_ONCE_PER_PROCESSOR进行迭代L）。 仅从线索索引0调用中止和进度函数。注意：您可以迭代多个像素。 在内部，我们将它用于基于行的图像处理，以及用于每次实体更新复杂序列数据。iterate_generic( A_long iterationsL, void *refconPV, PF_Err (*fn_func)( void *refconPV, A_long thread_idxL, A_long i, A_long itrtL); |

## 图形效用套件

    After Effects通过以下函数套件公开其内部变换和图形效用程序。
### 变换界

    这些函数以有趣的方式结合了PF_EffectWorlds。当你使用这些，你使用与After Effects在内部用的相同的代码。
### 表 19: PF_WORLDTRANSFORMSUITE1
 | 函数 | 作用 |
| :--------:| :----: |
 | composite_rect |  使用After Effects的传输模式之一将一个PF_EffectWorld中的矩形合成为另一个矩形。 PF_Err composite_rect ( PF_ProgPtr effect_ref, PF_Rect *src_rect, A_long src_opacity, PF_EffectWorld *src_world, A_long dst_x, A_long dst_y, PF_Field field_rdr, PF_XferMode xfer_mode, PF_EffectWorld *dst);   field_rdr可以是上限，下限或两者。 xfer_mode是以下之一：PF_Xfer_COPY，PF_Xfer_BEHIND，PF_Xfer_IN_FRONT。 |
 | blend |  混合两个图像，阿尔法加权。 不处理不同大小的数据源，但目标可能是PF_EffectWorld。 PF_Err blend ( PF_ProgPtr effect_ref, const PF_EffectWorld *src1, const PF_EffectWorld *src2, PF_Fixed ratio, PF_EffectWorld *dst); |
 | convolve |  分别在a，r，g和b通道的每一个通道上卷积任意大小的内核图像。 您可以指定一个矩形进行卷积（例如，extent_hint），或者传递0来卷积整个图像。 如果源是目标，则不要使用。 描述使用内核标志的卷积。 PF_Err convolve( PF_EffectWorld *src, const PF_Rect *area, PF_KernelFlags flags, A_long kernel_size, void *a_kernel, void *r_kernel,void *g_kernel, void *b_kernel, PF_EffectWorld *dst); |
 | copy  |将一个PF_EffectWorld的区域复制到另一个区域，保留Alpha（与Mac OS CopyBits不同）。PF_Err copy ( PF_EffectWorld *src, PF_EffectWorld *dst, PF_Rect *src_r, PF_Rect *dst_r);|
 | copy_hq | 以上的高保真度版本（使用相同的参数）。 |
 | transfer_rect | 使用传输模式混合，并带有可选的遮罩模板。 PF_Err transfer_rect ( PF_ProgPtr effect_ref, PF_Quality quality, PF_ModeFlags m_flags, PF_Field field, const PF_Rect *src_rec, const PF_EffectWorld *src_world, const PF_CompositeMode *comp_mode, const PF_MaskWorld *mask_world0, A_long dest_x, A_long dest_y, PF_EffectWorld *dst_world); |
 | transform_world |  给定一个PF_EffectWorld和一个矩阵（或矩阵数组），使用After Effects传输模式和可选遮罩模板进行变换和混合。 矩阵指针指向用于运动模糊的矩阵数组。 什么时候变换不是变换？ Z尺度变换不是变换，除非变换图层是其他图层的父图元，它们并不都位于z = 0平面中。 PF_Err transform_world ( PF_InData *in_data, PF_Quality quality, PF_ModeFlags m_flags, PF_Field field, const PF_EffectWorld *src_world, const PF_CompositeMode *comp_mode, const PF_MaskWorld *mask_world0, const PF_FloatMatrix *matrices, A_long num_matrices, Boolean src2dst_matrix, const PF_Rect *dest_rect, PF_EffectWorld *dst_world);|
### 内核标志

    诸如卷积或高斯内核之类的函数与内核或过滤器权重值的矩阵一起工作。 这些矩阵可以是任何格式。 内核标志描述了如何创建和使用矩阵。 或将您需要的任何标志放在一起 与给定例程相关的标志与常规原型一起记录。左列中的第一个条目始终是默认值，其值为0。
### 表 20: 内核标志
| 内核标志 | 表明 |
| :--------:| :----: |
| PF_KernelFlag_2D，PF_KernelFlag_1D| 指定一维或二维内核。 |
| PF_KernelFlag_UNNORMALIZED，PF_KernelFlag_NORMALIZED | 归一化均衡内核;内核表面下的体积与像素覆盖区域下的体积相同。|
| PF_KernelFlag_CLAMP，PF_KernelFlag_NO_CLAMP | CLAMP将值限制为其数据类型的有效范围。 |
| PF_KernelFlag_USE_LONG，PF_KernelFlag_USE_CHAR，PF_KernelFlag_USE_FIXED，PF_KernelFlag_USE_UNDEFINED | USE_LONG将内核定义为长度为0到255的数组。USE_CHAR将内核定义为从0到255的无符号字符数组。USE_FIXED将内核定义为从0到1的固定数组。USE_LONG是唯一实现的标志。 |
| PF_KernelFlag_HORIZONTAL，PF_KernelFlag_VERTICAL | 指定卷积的方向。 |
| PF_KernelFlag_TRANSPARENT_BORDERS，PF_KernelFlag_REPLICATE_BORDERS | 使用REPLICATE_BORDERS在边缘取样时复制边界像素，使用TRANSPARENT_BORDERS将像素从边缘视为零（黑色）。 REPLICATE_BORDERS未实现，将被忽略。 |
| PF_KernelFlag_STRAIGHT_CONVOLVE，PF_KernelFlag_ALPHA_WEIGHT_CONVOLVE | 使用STRAIGHT_CONVOLVE指示直卷积，使用ALPHA_WEIGHT_CONVOLVE将卷积代码指示为像素对所得卷积输出的贡献的阿尔法加权。 ALPHA_WEIGHT_CONVOLVE未实现，将被忽略。 |
### 填充!

FillMatteSuite可用于填充PF_EffectWorld，可以使用特定的颜色或预乘alpha值。
### 表 21: PF_FILLMATTESUITE2
| 函数 | 作用 |
| :--------:| :----: |
| fill |  用颜色填充矩形（或者，如果颜色指针为空，则填充黑色和alpha零）。 如果矩形为空，则会填充整个图像。 PF_Err fill ( PF_ProgPtr effect_ref, const PF_Pixel *color, const PF_Rect *dst_rect, PF_EffectWorld *world); |
|  fill16 | 与fill相同，但需要指向PF_Pixel16颜色的指针。 |
| fill_float |将指针指向PF_PixelFloat颜色。 |
| premultiply | 转换为（从）与黑色预乘的r，g和b颜色值以表示alpha通道。 质量无关。 forward用作布尔值; true意味着将非预乘转换为预乘，false意味着非预乘。 PF_Err premultiply ( A_long forward, PF_EffectWorld *dst);|
| premultiply_color |  转换为具有任何颜色预乘的r，g和b颜色值以表示alpha通道（从中）。 PF_Err premultiply_color ( PF_ProgPtr effect_ref, PF_EffectWorld *src, PF_Pixel *color, A_long forward, PF_EffectWorld *dst); |
|  premultiply_color16 | 与上面相同，但需要一个指向PF_Pixel16颜色的指针。|
| premultiply_color_float | 将指针指向PF_PixelFloat颜色。|
### 采样图像

    注意：被采样图像边界以外的区域被视为零阿尔法。 为方便起见，PF_Sampling8Suite1，PF_Sampling16Suite1和PF_SamplingFloatSuite1中的功能全部列在此表中。
### 表22: PF_SAMPLINGSUITE 函数 (多套件)
| 函数 | 作用 |
| :--------:| :----: |
| nn_sample | 执行最近邻采样。 PF_Err nn_sample ( PF_ProgPtr effect_ref, PF_Fixed x, PF_Fixed y, const PF_SampPB *params, PF_Pixel *dst_pixel ); |
| nn_sample16 | 与上面相同，但需要一个指向PF_Pixel16 dst_pixel的指针。|
| nn_sample_float |  将指针指向PF_PixelFloat dst_pixel。 |
| subpixel_sample | 以高质量查询源图像中非整数点处颜色的适当阿尔法加权插值。 最近邻采样用于低质量。 由于采样例程（如果使用的话）通常会被多次调用，所以将函数指针复制到回调结构并将其复制到寄存器或堆栈中以加快内部循环很方便。 查看示例代码。 注意：采样假定0,0是左上角像素的中心。 PF_Err subpixel_sample ( PF_ProgPtr effect_ref, PF_Fixed x, PF_Fixed y, const PF_SampPB *params, PF_Pixel *dst_pixel); |
| subpixel_sample16 |与上面相同，但需要一个指向PF_Pixel16* dst_pixel的指针。  |
| subpixel_sample_float | 将指针指向PF_PixelFloat* dst_pixel。|
| area_sample |  使用它可以高质量地计算源图像中颜色的轴对齐非整数矩形的相应Alpha加权平均值。 最近邻采样用于低质量。 由于溢出问题，这只能平均最大256×256像素区域（即x和y半径<128像素）。 注：x和y中的采样半径必须至少为1。 PF_Err area_sample ( PF_ProgPtr effect_ref, PF_Fixed x, PF_Fixed y, const PF_SampPB *params, PF_Pixel *dst_pixel);  注意：为了采样目的，图层边界外的区域被认为与零alpha相同。 |
| area_sample16 | 同上，但需要PF_Pixel16 * dst_pixel。|
### 表 23: PF_BATCHSAMPLINGSUITE1
| 函数 | 作用 |
| :--------:| :----: | 
| begin_sampling |  您的效果将执行一些批次抽样; After Effects将执行安装任务以优化您的采样。 PF_Err (*begin_sampling)( PF_ProgPtr effect_ref, PF_Quality qual, PF_ModeFlags mf, PF_SampPB *params); |
| end_sampling |  告诉After Effects您完成采样。 PF_Err (*end_sampling)( PF_ProgPtr effect_ref, PF_Quality qual, PF_ModeFlags mf, PF_SampPB *params); |
| get_batch_func |  获取After Effects的批量采样功能（高度优化）的指针。PF_Err (*get_batch_func)( PF_ProgPtr effect_ref, PF_Quality quality, PF_ModeFlags mode_flags, const PF_SampPB *params, PF_BatchSampleFunc *batch); |
| get_batch_func16 |  获得After Effects'16-bpc批量采样功能（也高度优化）的指针。 PF_Err (*get_batch_func16)( PF_ProgPtr effect_ref, PF_Quality quality, PF_ModeFlags mode_flags, const PF_SampPB *params, PF_BatchSample16Func *batch);|
### 为我做数学

    除了各种图形工具外，我们还提供了一组ANSI标准例程，以便插件不需要包含其他库以使用标准功能。 我们给函数指针提供了大量的数学函数（trig函数，平方根，日志等）。使用我们的套件函数提供了一些（应用程序级别）错误处理，并防止包含多个“标准”库的不同版本的问题。 所有函数都返回一个double。 所有角度均以弧度表示，如有必要，使用PF_RAD_PER_DEGREE（来自AE_EffectCB.h的常量）将度数转换为弧度。
### 表 24: PF_ANSICALLBACKSSUITE1
| 函数 | 作用 |
| :--------:| :----: |  
| acos | 返回x的反余弦。 替换PF_ACOS。 |
| asin | 返回x的反正弦。 替换PF_ASIN。  |
| atan | 返回x的反正切值。 替换PF_ATAN。 |
| atan2 | 返回atan（y / x）。 替换PF_ATAN2。 |
| ceil |  返回x上的下一个整数。 替换PF_CEIL。 |
| cos |  返回x的余弦。 替换PF_COS。|
| exp | 返回e的x指数幂。 替换PF_EXP。 |
| fabs |返回x的绝对值。 替换PF_FABS。 |
| floor | 返回x下面最接近的整数。 替换PF_FLOOR。 |
| fmod | 返回x模y的值。 替换PF_FMOD。|
| hypot |返回x和y的斜边，即sqrt（x * x + y * y）。 替换PF_HYPOT。 |
| log | 返回x的自然对数（ln）。 替换PF_LOG。 |
| log10 | 返回x的对数（底为10）。 替换PF_LOG10。 |
| pow |  返回x的y次幂。 替换PF_POW。|
| sin |  返回x的正弦值。 取代PF_SIN。|
| sqrt | 返回x的平方根。 取代PF_SQRT。|
| tan  | 返回x的正切值。 替换PF_TAN。 |
| sprintf | 模拟C sprintf函数。 替换PF_SPRINTF。 (虽然不是严格的数学函数，这些模拟ANSI功能)|
| strcpy | 模拟C strcpy函数。 替换PF_STRCPY。(虽然不是严格的数学函数，这些模拟ANSI功能)|
## 交互回调函数

    虽然PF_InData中提供了非宏函数指针，但使用提供的宏来访问它们。 了解我们对于不推荐使用宏的态度有多严格？ 让我们让这是我们的小秘密。
### 表 25: 交互回调
| 函数 | 作用 |
| :--------:| :----: |
| PF_ADD_PARAM |  在PF_Cmd_PARAM_SETUP期间，使用对此函数的多次调用，将插件的参数枚举为After Effects。 注意：未能完全清除PF_ADD_PARAM（）之前的PF_ParamDef会导致很多问题。 在添加参数之前始终使用AEFX_CLR_STRUCT。 PF_Err PF_ADD_PARAM ( PF_InData *in_data, PF_ParamIndex index, PF_ParamDefPtr def);  我们在Utils / Param_Utils.h中为特定的参数类型提供了便利的宏： PF_ADD_COLOR, PF_ADD_ARBITRARY, PF_ADD_SLIDER, PF_ADD_FIXED, PF_ADD_FLOAT_SLIDERX, PF_ADD_CHECKBOXX, PF_ADD_BUTTON, PF_ADD_ANGLE, PF_ADD_NULL, PF_ADD_LAYER, PF_ADD_255_SLIDER, PF_ADD_PERCENT, PF_ADD_POINT, PF_ADD_POINT_3D, PF_ADD_TOPICX, PF_END_TOPIC, PF_ADD_POPUPX, PF_ADD_FLOAT_SLIDERX_DISABLED |
|  PF_ABORT | 如果用户已取消，则返回非零值; 将该值返回到After Effects。 在循环中将渲染例程封装在“当中止没有被要求”中。 PF_Err PF_ABORT (PF_InData *in_data); |
| PF_PROGRESS |  在句柄中显示进度条; 当前和总数描述完成的百分比。 如果您应暂停或中止当前处理，则返回非零值; 将该值返回到After Effects。 每条扫描线调用一次，除非您的效果非常缓慢。 如果总数为0，则改用PF_ABORT（向用户提供不同的选择）。 PF_Err PF_PROGRESS ( PF_InData *in_data, A_long current, A_long total ); |
| PF_CHECKOUT_PARAM | 在指定的时间获取参数值或源视频图层。 After Effects根据参数的检出状态进行缓存决定。 分配一个新的PF_ParamDef来保存结果; 传递给插件的是只读的。 如果检出设置为<无>的图层参数，则返回的图层将填充零。 校验图层不包含面具。 在UI事件处理期间不要检出图层参数。PF_Err PF_CHECKOUT_PARAM ( PF_InData *in_data, PF_ParamIndex index, A_long what_time, A_long step, A_long time_scale, PF_ParamDef *param); 如果检出源图层，则会返回一个非隔行扫描帧。 如果您询问引用上方字段的时间，您将收到带有用于生成额外扫描线的过滤器的上方字段。 例如，假设第0行和第2行是上部字段，第1行是较低字段，如果检出上部字段，第0行和第2行将直接从源素材返回，第1行将通过平均值计算 第0行和第2行。如果要重新组合具有两个字段的全分辨率源帧，可以两次调用PF_CHECKOUT_PARAM以获取两个字段，然后重新插入镜头。检查一个不是帧对齐的图层时会发生什么？ 所有物品都具有基本无限的时间分辨率，因此当需要任何时间值时，AE会在当时渲染物品。 对于构图而言，其涉及将所有关键帧值插值到子帧时间。 对于素材，AE会返回与所问时间相对应的完整图像，这是最接近左侧的帧。 如果用户在该图层上进行了帧混合，则会生成插值帧。 |
| PF_CHECKIN_PARAM | 用PF_CHECKIN_PARAM平衡每个PF_CHECKOUT_PARAM。 不这样做会导致令人沮丧的性能并泄漏内存。 一旦签入，PF_ParamDef中的字段将不再有效。 PF_Err PF_CHECKIN_PARAM ( PF_InData *in_data, PF_ParamDef *param );|
| PF_REGISTER_UI |  注册一个自定义用户界面元素。 查看活动。 PF_Err PF_REGISTER_UI ( PF_InData *in_data, PF_CustomUIInfo *cust_info ); |
| PF_CHECKOUT_LAYER_AUDIO |  给定索引，start_time，duration，time_scale，rate，bytes_per_sample，num_channels和fmt_signed，After Effects将返回相应的PF_LayerAudio。 After Effects将执行任何必要的重采样。PF_Err PF_CHECKOUT_LAYER_AUDIO ( PF_InData *in_data, PF_ParamIndex index, A_long start_time, A_long duration, A_u_long time_scale, PF_UFixed rate, A_long bytes_per_sample, A_long num_channels, A_long fmt_signed, PF_LayerAudio *audio); |
| PF_CHECKIN_LAYER_AUDIO |  将所有对PF_CHECKOUT_LAYER_AUDIO的调用与PF_CHECKIN_LAYER_AUDIO的匹配调用进行平衡，无论错误情况如何。 PF_Err PF_CHECKIN_LAYER_AUDIO ( PF_InData *in_data, PF_LayerAudio audio ); |
| PF_GET_AUDIO_DATA |  返回有关PF_LayerAudio的信息。 音频后的所有参数都是可选的; 将您不感兴趣的任何值传递给0。 rate0是无符号的，并且fmt_signed0对于有符号应该是非零，对于无符号是零。 此回调用于读取音频信息的视觉效果。 要改变音频，请编写一个音频过滤器。 PF_Err PF_GET_AUDIO_DATA ( PF_InData *in_data, PF_LayerAudio audio, PF_SndSamplePtr *data0, A_long *num_samples0, PF_UFixed *rate0, A_long *bytes_per_sample0, A_long *num_channels0, A_long *fmt_signed0);|
### 参数检验 vs. 参数0

    效果按照效果控制（和合成）面板中从0到n的顺序应用于图像。 效果[n-1]的输出是效果[n]的输入（参数[0]）。 另一方面，当正常效果使用PF_CHECKOUT_PARAM检出图层时，它会接收原始（未受影响的）源图层，而不管其顺序如何。 但是，当SmartFX效果检出其输入参数（params [0]）时，会应用先前的效果。
### 参数检验行为

    无论图层的入点和出点是否已被裁剪，您都将获得从源素材开始到结束的有效帧，然后在之前和之后获得透明。帧频低于其检出组合的帧参数只会按较低帧频所需的频率刷新。 以30fps构图签出的10fps图层只需要每隔3帧刷新一次。 如果你的效果不管静态输入层如何改变它的输出，你需要设置PF_Outflag_NON_PARAM_VARY。当效果检出连续栅格化的Adobe Illustrator图层时，After Effects会在组合大小的缓冲区中呈现应用了几何图形的Illustrator图层。
### 参数检验与重入

    在不同时间检出图层的插件可能会产生重入行为。 考虑将结帐样本插件应用于组合B中的图层的实例，并且将B预先合成为组合物A，并将Checkout应用于其中。 当作品A被渲染时，Checkout [A]将被发送PF_Cmd_RENDER，在此期间它会从当前时间以外的时间检出一个图层（构图B）。 为了提供检出图层，After Effects将PF_Cmd_RENDER发送给Checkout [B]。 Presto，递归！如果您要查看参数，则您的效果必须适当地处理重新呈现的呈现请求。 不要使用全局变量，也不要读取或写入静态变量......但不管怎么样，对吧？
### 迭代过程中的进展

    fter Effects致力于尽可能地对用户交互作出响应，即使在渲染时也如此。 通过适当使用PF_ITERATE（）来做同样的事情。 例如，也许您在响应PF_Cmd_RENDER时使用了PF_ITERATE的函数三次。 在这种情况下，您将开始使用：   
lines_per_iterateL = in_data>extent_hint.top - in_data>extent_hint.bottom;   
total_linesL = 3 * lines_per_iterateL;   
lines_so_farL = 0;

    每次迭代之后，您都会将已完成的行添加到当前位置。
suites.iterate8suite()>iterate( lines_so_farL,   
        total_linesL,   
          input_worldP,   
              &output>extent_hint,    
                 refcon,    
                    WhizBangPreProcessFun,    
                        output_worldP);  
 
lines_so_farL += lines_per_iterateL;   
ERR(PF_PROGRESS(lines_so_farL, total_linesL)); 
  
suites.iterate8suite()>iterate( lines_so_farL,   
total_linesL,   
input_worldP,   
&output>extent_hint,    
refcon,    
WhizBangRenderFunc,    
output_worldP);   

lines_so_far += lines_per_iterateL;   
ERR(PF_PROGRESS(lines_so_farL, total_linesL));  
 
suites.iterate8suite()>iterate( lines_so_farL,   
total_linesL,   
input_worldP,   
&output>extent_hint,    
refcon,    
WhizBangPostProcessFunc,    
output_worldP);   

ERR(PF_PROGRESS(lines_so_farL, total_linesL));

## 像素高宽比

    效果必须正确响应具有非方形像素的画面以及不均匀的下采样因子。 即使不同的图层参数也可以有不同的像素长宽比！一旦理解了所涉及的概念，这样做并不困难。简单的效果不需要做任何工作来将点参数与输出中的实际像素进行匹配。对缩放采样因子和像素长宽比缩放的效果给予点参数; 它们在输入缓冲区的坐标系中。这提供了一个隐含的“像素坐标系”。该坐标系非常方便且易于理解。但是，使用绝对像素测量或几何图形的效果必须深入研究输入缓冲区和最终渲染图像之间的关系。
### 不要假设像素是正方形，或1比1

    首先，由于像素高宽比和非均匀下采样因子，它不一定是平方坐标系。相对于您的效果处理的像素，最终渲染的图像可以水平拉伸或压扁。圆圈将显示为椭圆形，正方形为矩形。两个点之间的距离根据其在此坐标系中的角度而变化; 在这个系统中旋转的任何东西在最终输出中都是倾斜的。   
    其次，即使它是一个正方形的坐标系，它也不一定与最终输出尺寸相同。 这意味着任何定义像素大小的滑块在图像呈现下采样时都会成为问题; 抗混叠滤波器的宽度根据下采样因子而改变。有时候这些问题不是问题。仅基于x和y坐标的线性函数对像素着色的任何效果都不需要像素纵横比和下采样因子。保持输入坐标空间是一种选择，但您必须考虑像素高宽比和其他地方的下采样因子。   
    假设您正在编写一个粒子系统效果，该效果从效果控制点定义的源位置喷出纹理子画面。使用像素坐标来表示粒子位置似乎很好（只要粒子不必围绕某个点旋转），但是当您实际渲染粒子纹理时，必须按像素高宽比缩放它们，并且下采样因子。如果一个效应在其管道中已经有了坐标转换机器，那么通常会有一个简单的选择。许多算法需要某种坐标转换; 例如，使用矩阵建立一个转换。但还有其他一些容易适应的算法，例如纹理生成效果，它只根据其位置计算每个像素的值。在这种情况下，代码必须采用原始像素位置并考虑像素高宽比和下采样因子。
### 建议的方法 

    获得所有这一切的最简单方法是完全在全分辨率平方坐标下工作，然后通过降采样因子和像素纵横比作为最终输出变换进行缩放。 由于点参数始终在输入缓冲区坐标中报告，因此在使用前将其转换为全分辨率的平方坐标。 使用这种方法，您无需担心以像素为单位定义大小的滑块; 只是将它们解释为在全分辨率垂直像素中定义大小。   
1）获取点参数时，立即转到浮点和全分辨率方形像素系统，如下所示：  
x *= in_data>pixel_aspect_ratio.num / (float)in_data>pixel_aspect_ratio.den;   
x *= in_data>downsample_x.den / (float)in_data>downsample_x.num;   
y *= in_data>downsample_y.den / (float)in_data>downsample_y.num;   
2）在该坐标空间中执行所有设置（定义转换矩阵，生成坐标以供后面的扫描转换，根据点之间的距离计算值，旋转物体等等）。 请注意，在这个阶段你实际上并没有处理像素。 你只是在操纵坐标或坐标转换。   
3）要返回到与输出缓冲区的像素直接对应的坐标系，请撤消第一步的转换。 尽可能晚地做到这一点，因为尽可能少的代码需要处理这个非方形空间。 如果你使用矩阵，这将是最终的输出转换。 对于根据每个像素的坐标呈现某些内容的效果，在对像素执行任何处理之前，迭代输出像素并将像素坐标转换为平方坐标。 这可能看起来像额外的工作，但像这样的最复杂的效果无论如何都有一个坐标变换步骤; 如果他们不这样做，他们仍然需要正确处理像素纵横比和下采样因子。
### 应用用户输入像素
After Effects将其全部水平拉伸以免引入不必要的场插值; 当像素用作一个单位时，我们将它们视为垂直像素。
### 测试 测试 测试!
在1/2，1/4和自定义分辨率下进行测试并比较输出。 使用变形（2：1）像素纵横比组合来追踪像素高宽比处理中的错误（它确实使它们变得明显），并且确保使用不同的水平和垂直下采样因子进行测试。 一些开发人员报告了一些“兼容After Effects”插件主机为零提供的下采样因子的问题。 分割前检查零点。

## 参数和浮点值

    我们有什么可以向你承认的; 多年来，即使我们给了你8位颜色值，我们在内部也使用了浮点表示法。 没错，即使颜色过于鲜艳，我们也只会告诉你'255,255,255'。 是的，没错。 那么，我们再也不能生活了！ 给定一个颜色参数（由效果的参数数组中的After Effects传递给你），该函数返回一个浮点表示，包括任何高动态范围分量。
### 表 26: PF_COLORPARAMSUITE1
| 函数 | 作用 |
| :--------:| :----: |
| PF_GetFloatingPointColorFromColorDef | PF_Err PF_GetFloatingPointColorFromColorDef( PF_ProgPtr effect_ref, const PF_ParamDef *color_defP, PF_PixelFloat *fp_colorP); |
    我们还提供了获取点参数的浮点值的方法。
### 表 27: PF_POINTPARAMSUITE1
| 函数 | 作用 |
| :--------:| :----: |
| PF_GetFloatingPointValueFromPointDef | PF_Err PF_GetFloatingPointValueFromPointDef( PF_ProgPtr effect_ref, const PF_ParamDef *point_defP, A_FloatPoint *fp_pointP);|
    CS6.0.2中的新增功能，我们现在提供了一种获取角度参数的浮点值的方法。
### 表 28: PF_ANGLEPARAMSUITE1
| 函数 | 作用 |
| :--------:| :----: |
| PF_GetFloatingPointValueFromAngleDef | PF_Err PF_GetFloatingPointValueFromAngleDef( PF_ProgPtr effect_ref, const PF_ParamDef *angle_defP, A_FloatLong *fp_valueP); |

## 参数监督

    监督意味着根据他人的价值动态地改变一些参数的值。要监督参数，请在PF_Cmd_PARAMS_SETUP期间添加它之前设置PF_ParamFlag_SUPERVISE。 每当它发生变化时，您将收到PF_Cmd_USER_CHANGED_PARAM。更改后的参数的索引（插入到插件的参数数组中）通过PF_UserChangedParamExtra（extra）参数发送。在PF_Cmd_USER_CHANGED_PARAM期间，您可以更改任何参数的值和外观。
### 更新参数UI

    如果您在任何参数上设置PF_ParamFlag_SUPERVISE，After Effects将向您发送PF_Cmd_UPDATE_PARAMS_UI，就像您已设置PF_OutFlag_SEND_UPDATE_PARAMS_UI一样。在PF_Cmd_UPDATE_PARAMS_UI期间，您只能更改参数的外观和启用状态。使用PF_ParamUtilsSuite中的PF_UpdateParamUI（）更新UI，并将其传递给想要修改的参数副本。 要试图修改原文。没有必要设置PF_OutFlag_REFRESH_UI; PF_UpdateParamUI（）为你处理。还要注意，这是更新PF_PUI_STD_CONTROL_ONLY参数的UI的唯一方法。
### 更新参数值

    在PF_Cmd_USER_CHANGED_PARAM和PF_Cmd_EVENT（PF_Event_DO_CLICK，PF_Event_DRAG和PF_Event_KEYDOWN）期间可以修改参数的值（不仅仅是UI）。After Effects不会兑现其他时间所做的更改。更改参数值（而不仅仅是UI）时，请修改原始参数，并将PF_Paramdef.uu.change_flags设置为PF_ChangeFlag_CHANGED_VALUE。 此更改也将更新UI，并且将由用户撤销。请注意，图层参数不支持PF_ChangeFlag_CHANGED_VALUE。
### 参数实用套件

    提供此套件可使插件对其参数流进行一些访问，而无需使用AEGP套件。至少其中一些功能由几个第三方主机提供。这些功能对监督参数的效果特别有用。
### 表 29: PF_PARAMUTILSSUITE3
| 函数 | 作用 |
| :--------:| :----: |
| PF_UpdateParamUI |  PF_UpdateParamUI( PF_ProgPtr effect_ref, PF_ParamIndex param_index, const PF_ParamDef *defP);   强制After Effects刷新参数的UI，在效果控件面板中。从CC 2014开始，After Effects现在将兑现自定义用户界面高度。 只需更改自定义UI PF_ParamDef的ui_height，然后调用PF_UpdateParamUI。效果的自定义UI高度将在效果控制窗口中更新。从CS6开始，当插件禁用参数时，我们现在将该状态保存在UI标志中，以便插件将来可以检查该标志是否被禁用。注意：不要将param [0]传递给此函数。|
| PF_GetCurrentState |  PF_GetCurrentState( PF_ProgPtr effect_ref, PF_ParamIndex param_index, const A_Time *startPT0, const A_Time *durationPT0, PF_State *stateP);    此API与下面的PF_AreStatesIdentical结合使用，可以确定当您首次调用PF_GetCurrentState和当前调用时，一组输入（层或其他属性或两者）是否不同，因此可用于缓存。您可以指定考虑的时间范围或全部时间。在CS6中更新以添加param_index，startPT0和durationPT0。 param_index的预定义常量如下所示：PF_ParamIndex_CHECK_ALL - 检查每个参数，包括层参数引用的每个图层。 PF_ParamIndex_CHECK_ALL_EXCEPT_LAYER_PARAMS - 省略所有图层。传递特定的图层参数索引以将其作为唯一测试的图层参数。 PF_ParamIndex_CHECK_ALL_HONOR_EXCLUDE - 与CHECK_ALL类似，但荣誉PF_ParamFlag_EXCLUDE_FROM_HAVE_INPUTS_CHANGED。在开始和持续时间中传递NULL表示所有时间。对于随时间进行模拟并因此设置PF_OutFlag2_AUTOMATIC_WIDE_TIME_INPUT的效果，当您询问时间范围时，它将被扩展以包括产生该范围所需的任何时间。填充一个PF_State，一个不透明的数据类型，用作效果参数当前状态的收据（PF_State用于我们的内部帧缓存数据库中）。|
| PF_AreStatesIdentical |  PF_AreStatesIdentical( PF_ProgPtr effect_ref, const PF_State *state1P, const PF_State *state2P, A_Boolean *samePB);   CS6新增功能 比较两种不同的状态，使用上面的PF_GetCurrentState检索。 |
| PF_HasParamChanged |  不再支持PFParamUtilsSuite3。PF_HasParamChanged( PF_ProgPtr effect_ref, const PF_State *stateP, PF_ParamIndex param_index, PF_Boolean *changedPB);    给定PF_State，如果任何测试参数与保存状态不同，则返回true。 与名称相反，该调用不提供测试单个参数的方法。 至少，所有非图层参数都将被测试。 为了更细粒度地测试一组特定的参数，请改为使用下面的PF_HaveInputsChangedOverTimeSpan。 param_index的预定义常量如下所示：PF_ParamIndex_CHECK_ALL - 检查每个参数，包括层参数引用的每个图层。 PF_ParamIndex_CHECK_ALL_EXCEPT_LAYER_PARAMS - 省略所有图层。 传递特定的图层参数索引以将其作为唯一测试的图层参数。 |
| PF_HaveInputsChangedOverTimeSpan | 不再支持PFParamUtilsSuite3。 使用PF_AreStatesIdentical（）代替。|
| PF_IsIdenticalCheckout |  PF_IsIdenticalCheckout( PF_ProgPtr effect_ref, PF_ParamIndex param_index, A_long what_time1, A_long time_step1, A_u_long time_scale1, A_long what_time2, A_long time_step2, A_u_long time_scale2, PF_Boolean *identicalPB);    如果参数值在两个传递时间相同，则返回TRUE。 注意：时间不需要连续; 可能会有不同的干预值。 |
| PF_FindKeyframeTime |  PF_FindKeyframeTime( PF_ProgPtr effect_ref, PF_ParamIndex param_index, A_long what_time, A_u_long time_scale, PF_TimeDir time_dir, PF_Boolean *foundPB, PF_KeyIndex *key_indexP0, A_long *key_timeP0, A_u_long *key_timescaleP0);    搜索（按指定方向）参数流中的下一个关键帧。 最后三个参数是可选的。 |
| PF_GetKeyframeCount |  PF_GetKeyframeCount( PF_ProgPtr effect_ref, PF_ParamIndex param_index, PF_KeyIndex *key_countP);    返回参数流中关键帧的数量。 |
| PF_CheckoutKeyframe | PF_CheckoutKeyframe( PF_ProgPtr effect_ref, PF_ParamIndex param_index, PF_KeyIndex key_index,  A_long *key_timeP0, A_u_long *key_timescaleP0, PF_ParamDef *paramP0);    从关键帧数据库中检查指定参数的关键帧。 param_index是从零开始的。 您可以请求时间，时间表或者都不要; 如果你正在执行你自己的运动模糊，这会很有用。|
| PF_CheckinKeyframe |  PF_CheckinKeyframe( PF_ProgPtr effect_ref, PF_ParamDef *paramP);    所有对PF_CheckoutKeyframe的调用都必须与此签入保持平衡，否则将会引发痛苦。|
|  PF_KeyIndexToTime | PF_KeyIndexToTime( PF_ProgPtr effect_ref, PF_ParamIndex param_index, PF_KeyIndex key_indexP,  A_long *key_timeP,  A_u_long *key_timescaleP);     返回指定关键帧的时间（和时间刻度）。|

## 全局，序列和帧数据
    
    结果允许插件在三个范围内存储数据：全局、序列和帧。仔细考虑存储信息的地方；选择不当会影响性能，或者使插件对用户感到迷惑。使用全局数据信息的所有实例的共同影响：静态变量和数据，位图，其他DLL或外部应用程序的指针。在序列数据中存储任何特定于插件的实例（UI设置、文本字符串和任何不存储在参数中的自定义数据），使用后效应的内存分配函数。    
    帧数据用于特定于呈现给定帧的信息。这已被废弃，因为大多数机器能够一次将整个帧加载到内存中。当然，您的IMAX生成用户仍然会喜欢您可以进行的任何优化。
### 留存

    After Effects将序列数据保存在项目文件中，但不保存全局或帧数据。序列数据中指向外部数据的指针很可能在重新打开项目时无效，并且必须重新连接。 我们称这个过程为“扁平化”和“解除”序列数据。
### 验证序列数据

    仔细的序列数据验证对于随时间进行模拟的效果非常重要，其中帧N取决于帧N-1，并且可以在序列数据中使用计算数据的缓存。 如果参数发生变化，某些计算的数据可能不再有效，但在每次更改后盲目地重新计算所有内容也是非常浪费的。    
    当要求渲染帧N时，假设您已将缓存数据计算到帧N-1，则在给定当前参数设置的情况下，调用PF_GetCurrentState（）/ PF_AreStatesIdentical（）以查看计算数据的缓存是否仍然有效。 在传递的时间范围内检查所有参数的状态（除了设置了PF_ParamFlag_EXCLUDE_FROM_HAVE_INPUTS_CHANGED的参数），包括图层参数（包括参数[0]）。 这是高效完成的，因为更改跟踪是使用时间戳完成的。   
    如果输入没有改变，您可以安全地使用缓存，并且内部缓存系统会假设您对传递范围具有时间依赖性。 所以如果东西发生了变化，主机的缓存将自动失效。要测试它是否正在工作，请在每帧上应用一个参数关键帧的效果。 RAM预览来填充缓存，然后更改其中一个关键帧。 相关帧和所有相关帧（例如，在模拟的情况下，后面的帧）应该丢失它们的缓存标记并且需要重新渲染。 同样，对图层参数源的上游更改也会导致高速缓存的时间选择性失效。
### 平与不平的序列数据

    如果您的序列数据引用外部存储器（在指针或句柄中），则必须将数据展平并解除平铺以保存磁盘安全存储。 这与创建您自己的微型文件格式类似。在收到PF_Cmd_SEQUENCE_FLATTEN后，将由指针引用的数据放入一个连续的块中，以便以后可以恢复旧结构。 如果序列数据包含指向long的指针，则分配4个字节来存储展平的数据。 您必须处理平台特定的字节顺序。   
    请记住，您的用户（无论如何都购买了两个插件副本的用户）可能希望同一个项目能够在Mac OS和Windows上工作。 After Effects在重新加载数据时发送PF_Cmd_SEQUENCE_RESETUP，用于平坦或不平坦的数据。 在两个结构中的通用偏移处使用标志来指示数据的状态。  
typedef struct {A_char* messageZ; PF_FpLong big_numF; void* temp_storage; } non_flat_data;     
typedef struct { char message[256]; PF_FpLong big_numF; A_Boolean big_endianB; } flat_data;
### 重新调整序列数据的大小

在PF_Cmd_SEQUENCE_SETUP期间，为特定于此效果实例的数据分配一个句柄。 您可以在任何选择器中修改序列数据的内容，但不能修改其大小。 您只能在以下选择器中调整序列数据句柄的大小： 
PF_Cmd_AUDIO_SETUP   
PF_Cmd_AUDIO_SETDOWN   
PF_Cmd_FRAME_SETUP    
PF_Cmd_FRAME_SETDOWN   
PF_Cmd_AUDIO_RENDER   
PF_Cmd_RENDER   
PF_Cmd_SEQUENCE_SETUP (duh)   
PF_Cmd_SEQUENCE_SETDOWN   
PF_Cmd_SEQUENCE_FLATTEN   
PF_Cmd_SEQUENCE_RESETUP   
PF_Cmd_DO_DIALOG

## 任意数据参数

    After Effects现有参数类型没有充分表示某些值。 通过创建任意数据类型的参数或“arb数据”，您可以创建并注册任何After Effects插值数据。 您可以依靠我们的插值引擎和参数管理，而不必将您的数据强制为预定义的参数类型。 我们为自定义数据类型创建了一个新的消息传递结构，它们很容易被概念化为C ++类的成员（和朋友）函数。 如果您使用arb数据，您必须对此处详述的所有选择器作出响应。 这些功能处理自定义数据结构管理。 您的arb数据将被卸载并在用户的兴致时重新加载; 提供磁盘安全平铺和不平放功能。
### 表 30: 任意数据选择器
| 选择器 | 响应 |
| :--------:| :----: |
| PF_Arbitrary_NEW_FUNC |  分配，填充并返回句柄到您的arb数据的新实例。 |
| PF_Arbitrary_DISPOSE_FUNC | 释放并销毁您的任意数据类型的实例。 |
| PF_Arbitrary_COPY_FUNC |  制作现有实例的副本。 您将传递两个句柄，但只有源句柄包含有效的实例。 您必须创建一个新实例，从源中复制值并将其放入目标句柄中。 如果您传递了NULL句柄，请创建您的arb数据的默认实例。|
| PF_Arbitrary_FLAT_SIZE_FUNC | 您将传递一个句柄给您的数据类型的实例，以及一个返回该实例的展开版本大小的变量。|
| PF_Arbitrary_FLATTEN_FUNC | 展平你传递的实例，并将其放入提供的缓冲区中。 该缓冲区将是您为响应PF_Arbitrary_FLAT_SIZE_FUNC而报告的大小。 |
| PF_Arbitrary_UNFLATTEN_FUNC | 将缓冲区解包到任意数据类型的实例中，并放入已传递的句柄中。 |
|  PF_Arbitrary_INTERP_FUNC | 您的插值函数将三个句柄传递给您的任意数据类型的实例; 一个包含初始值（0），一个最终值（1），第三个保存插值数据（介于0和1之间）。 你也传递一个浮点数，表示你的解释值应该在0到1之间。 分配一个实例并用插值数据填充它。 然后将插入的实例放入已传递的句柄中。 速度曲线已经在计算归一化时间值时考虑到了。 注意：如果in_data> effect_ref为NULL，请不要检出参数。 |
| PF_Arbitrary_COMPARE_FUNC |  您传递了任意数据的两个实例以及一个指向比较结果的指针。 使用PF_ArbCompareResult的其中一个值填充结果（请参阅AE_Effect.h），以指示第一个是等于，小于，还是不等于第二个。|
|  PF_Arbitrary_PRINT_SIZE_FUNC |通过设置print_sizePLu（print_size_func_params的成员，PF_ArbParamsExtra结构的一部分）来指示打印参数当前值所需的缓冲区大小。 |
| PF_Arbitrary_PRINT_FUNC | 为任意数据格式化基于文本的导出，并将结果复制到缓冲区。 这可以像你想的那样精心制作。 您的插件应模拟剪切和粘贴行为，以粘贴After Effects附带的插件显示的参数设置的文本表示（例如，插入到Microsoft Excel电子表格中）。 您在如何格式化输出方面有很大的灵活性。 |
| PF_Arbitrary_SCAN_FUNC | 给定文本数据的缓冲区（通常来自系统剪贴板），将其解析为任意数据格式。 |
### 实施任意数据

    除了常规的命令和事件选择器之外，arb数据还需要另一组主机交互。 对于其他参数类型，这是透明的，因为After Effects管理它们的表示数据。 编写一个arb数据插件可让您深入了解After Effects执行的大量参数管理以及这些管理操作发生的顺序。 它甚至可能会导致您重新考虑您的实现，并使用After Effects为您管理的参数类型。实例化你的arb数据（当然使用After Effects的内存分配函数）并指向它的ParamDef.u.arb_d.dephault。 用适当的默认值填充它。 设置参数不需要值变量; 为了安全起见，将它归零。    
    在您的插件的入口函数中，包含一个用于处理PF_Cmd_ARBITRARY_CALLBACK的案例。 调用一个辅助事件处理程序HandleArbitrary。 它接收一个额外的PF_ArbParamsExtra，其中包含一个PF_FunctionSelector，用于标识发送的命令。 也许After Effects发送了PF_Cmd_ARBITRARY_CALLBACK并且PF_FunctionSelector是PF_Arbitrary_COPY_FUNC。 指向源和目标Arb的指针在PF_ArbParamsExtra.copy_func_params中提供。 分配一个新的Arb，并指向它的dest_arbPH。 如果src_arbH为NULL，则为dest_arbPH创建一个默认Arb。   
    用户可以在时间轴面板中选择arb的关键帧数据，复制它，然后切换到另一个应用程序。 你将被发送一个PF_Arbitrary_PRINT_SIZE_FUNC; 通过在PF_ArbParamsExtra中设置print_sizePLu来设置输出缓冲区的大小。 您将收到PF_Arbitrary_PRINT_FUNC; 用相关Arb（s）的文本表示填充print_bufferPC输出缓冲区。 用户可以将关键帧数据粘贴到Arb的时间轴中。 您将收到PF_Arbitrary_SCAN_FUNC。 根据交给你的字符缓冲区的内容创建一个Arb（它的大小用print_sizeLu表示）。
### 任意数据？重入

    您的插件代码必须以递归方式重新进入以支持自定义数据类型，因为After Effects可能由于多种原因而被调用。 您的插件可以检出一个图层，而该图层又取决于您的效果的另一个实例。 您的插件的任意数据处理代码将由您尝试检出（看似）无关的图层而触发。 注意调用依赖于通过全局变量访问的静态值的C运行时库。 如果您对这种可能性没有做好准备，则会挂起After Effects，用户会诅咒他们的显示器。
### 何时不能访问任意参数

    如果in_data> effect_ref为NULL，则不要检出任意参数。
### 对话中的变化
    
    After Effects忽略PF_Cmd_DO_DIALOG期间对任意数据参数所做的任何更改。这是设计的; 在显示选项对话框期间所做的更改会影响整个效果流，而不仅仅是给定时间的任意参数。 如果您必须根据这些更改更改您的arb的行为，请将该信息保存在顺序数据中，并在以后使用，通常在PF_Cmd_USER_CHANGED_PARAM期间应用。

## 有用的实用函数
### PF_EFFECTUISUITE

    尽管不严格关注参数，但该套件可以更改选项按钮的名称。
### 表 31: PF_EFFECTUISUITE
| 函数 | 作用 |
| :--------:| :----: |
| PF_SetOptionsButtonName | 更改效果控制面板中选项按钮上的文字。 注意：这必须在PF_Cmd_PARAM_SETUP期间调用。  PF_SetOptionsButtonName( PF_ProgPtr effect_ref, const A_char *nameZ);   namez长可能达到a_char [ 31 ]。 |
### PF_APPSUITE

    大约437年前，当我们发布After Effects 5.0后，我们在PF_AppSuite中发布了一些有用的实用程序回调。 他们今天和现在一样有用。 After Effects具有用户可控制的UI亮度。 除了PF_EffectCustomUIOverlayThemeSuite用于自定义用户界面效果之外，还可以使用这些调用无缝集成到After Effects用户界面中。羞于某人购买你的插件副本比通过将他们的个人信息放入水印中有什么更好的方式，呃？ 或者将光标设置为添加蒙版顶点，只是为了让人们感到困惑？ 嘿嘿嘿。 但那会是错误的。
### 表 32: PF_APPSUITE5
| 函数 | 作用 |
| :--------:| :----: |
| PF_AppGetBgColor | 检索当前背景颜色。PF_AppGetBgColor( PF_App_Color *bg_colorP);|
| PF_AppGetColor |  检索指定UI元素的颜色。 有关可用的PF_App_Color值的完整枚举，请参阅AE_EffectSuites.h; 基本上可以检索After Effects UI中的任何颜色。 CC为可以查询的新元素添加了几个新的PF_App_ColorType枚举值。 请注意，在CS6中，颜色定义从FILL_LIGHT向下偏离。 仅对CS6使用以下伪代码：  GetColor(enum e) { if host_is_CS6 and e >= FILL_LIGHT e += 3 call real GetColor }；PF_AppGetColor(  PF_App_ColorType color_type,  PF_App_Color *app_colorP); |
|  PF_AppGetLanguage | CC新增功能。检索AE UI的活动显示语言，以便插件可以匹配。以下是可能的CC语言代码： Chinese - zh_CN，English - en_US，French - fr_FR，German - de_DE，Italian - it_IT，Japanese - ja_JP，Korean - ko_KR，Spanish - es_ES。 PF_AppGetLanguage( A_char *lang_tagZ);|
| PF_GetPersonalInfo | 检索用户的注册信息。 PF_GetPersonalInfo( PF_AppPersonalTextInfo *ptiP);   typedef struct PF_AppPersonalTextInfo { A_char name[PF_APP_MAX_PERS_LEN + 1]; A_char org[PF_APP_MAX_PERS_LEN + 1]; A_char serial_str[PF_APP_MAX_PERS_LEN+1]; } PF_AppPersonalTextInfo; |
| PF_GetFontStyleSheet | 检索After Effects UI中使用的字体的字体样式表信息。 琐事：After Effects UI中使用的字体是Windows上的Tahoma和Mac OS X上的Lucida Grande。   PF_GetFontStyleSheet( PF_FontStyleSheet sheet, PF_FontName *font_nameP0,  A_short *font_numPS0,  A_short *sizePS0,  A_short *stylePS0); |
|  PF_SetCursor | 将光标设置为任何After Effects的游标。 有关完整的枚举，请参阅AE_EffectUI.h。 设置为PF_Cursor_NONE以允许After Effects设置光标。 如果您使用特定于操作系统的调用来更改光标，则设置为PF_Cursor_CUSTOM（After Effects会遵守您的更改）。  PF_SetCursor( PF_CursorType cursor);|
| PF_IsRenderEngine |  如果After Effects在监视文件夹模式下运行，或者是渲染引擎安装，则返回TRUE。 PF_IsRenderEngine( PF_Boolean *render_enginePB);  从AE6.5开始，如果安装是渲染引擎，或者After Effects在没有UI的情况下运行，或者After Effects处于监视文件夹模式，则此函数返回TRUE。 |
| PF_AppColorPickerDialog |  显示After Effects颜色选择器对话框（可能是系统颜色选择器，具体取决于用户的偏好）。 如果用户取消对话，将返回PF_Interrupt_CANCEL。 返回的颜色在项目的工作色彩空间中。   PF_AppColorPickerDialog( const A_char *dialog_titleZ0, const PF_PixelFloat *sample_colorP, PF_PixelFloat *result_colorP); |
| PF_GetMouse |  返回自定义UI坐标空间中鼠标的位置。 PF_GetMouse( PF_Point *pointP);|
| PF_InvalidateRect |  为特效排队重绘自定义用户界面的特定区域。 仅在处理效果中的非绘制事件时有效。 指定rectP0为NULL以使整个窗口无效。 重绘将在事件返回后的下一个空闲时刻发生。 设置PF_EO_UPDATE_NOW事件outflag以在事件返回后立即更新窗口。   PF_InvalidateRect( const PF_ContextH contextH, const PF_Rect* rectP0); |
| PF_ConvertLocalToGlobal |  从自定义UI坐标系转换为全局屏幕坐标。 仅在自定义UI事件处理期间使用。  PF_ConvertLocalToGlobal( const PF_Point *localP,  PF_Point *globalP); |
### 高级APPSUITE：你可以做到这一点？！

    PF_AdvAppSuite最初是为了一些非常邪恶的目的而设计的; 一个外部应用程序假装是一个After Effects插件，并且需要通知After Effects它对项目所做的更改。 我们的API杂质是您的收益。
### 表 33: AE_ADVAPPSUITE2
| 函数 | 作用 |
| :--------:| :----: |
| PF_SetProjectDirty | 告诉After Effects项目自上次保存以来已更改。PF_SetProjectDirty(void); |
| PF_SaveProject |  将项目保存到当前路径。 要将项目保存到别处，请使用AEGP_SaveProjectToPath（）。PF_SaveProject(void); |
| PF_SaveBackgroundState |存储背景状态（After Effects在打开的应用程序和窗口的堆叠顺序中的位置）。PF_SaveBackgroundState(void); |
| PF_ForceForeground | 将After Effects带到所有当前打开的应用程序和窗口的前端。PF_ForceForeground(void); |
| PF_RestoreBackgroundState | 将After Effects放回原来的位置，与其他应用程序和窗口相关。PF_RestoreBackgroundState(void); |
|  PF_RefreshAllWindows | 强制所有After Effects窗口进行更新。 请注意，虽然“合成”面板将被刷新，但这并不能保证新的帧将被发送到外部监视器预览插件。  PF_RefreshAllWindows(void); |
| PF_InfoDrawText |  将文字写入After Effects信息面板。 PF_InfoDrawText( const A_char *line1Z0, const A_char *line2Z0); |
| PF_InfoDrawColor | 在After Effects信息面板中绘制指定的颜色（alpha被忽略）。 PF_InfoDrawColor( PF_Pixel color); |
| PF_InfoDrawText3 | 将三行文字写入After Effects信息面板。PF_InfoDrawText3( const A_char *line1Z0, const A_char *line2Z0, const A_char *line3Z0);|
|  PF_InfoDrawText3Plus | 将三行文本写入After Effects信息面板，第二行和第三行的部分左右对齐。  PF_InfoDrawText3Plus( const A_char *line1Z0, const A_char *line2_jrZ0, const A_char *line2_jlZ0, const A_char *line3_jrZ0, const A_char *line3_jlZ0); |
| PF_AppendInfoText | 追加字符到当前显示的信息文本。 PF_AppendInfoText( const A_char *appendZ0); |
### 格式化时间

    PF_AdvTimeSuite提供了几个函数来匹配After Effects显示时间的方式。 实际上，这些是我们在内部使用的相同功能。
### 表 34: PF_ADVTIMESUITE2
| 函数 | 作用 |
| :--------:| :----: |
| PF_FormatTimeActiveItem |  给定时间值和比例，返回表示该时间的格式化字符串。 持续时间为TRUE，适当的单位将被追加。 PF_FormatTimeActiveItem( A_long time_valueUL, A_u_long time_scaleL, PF_Boolean durationB, A_char *time_buf); |
| PF_FormatTime |  将给定的PF_InData和PF_EffectWorld的格式化时间字符串上下文化（即层时间）。PF_FormatTime( PF_InData *in_data, PF_EffectWorld *world, A_long time_valueUL, A_u_long time_scaleL, PF_Boolean durationB, A_char *time_buf); |
| PF_FormatTimePlus |  允许您选择组合或图层时间。 PF_FormatTimePlus( PF_InData *in_data, PF_EffectWorld *world, A_long time_valueUL, A_u_long time_scaleL, PF_Boolean comp_timeB, PF_Boolean durationB, A_char *time_buf); |
| PF_GetTimeDisplayPref |  返回起始帧号（由用户在合成设置中指定）以及合成的时间显示首选项。 PF_GetTimeDisplayPref( PF_TimeDisplayPref2 *tdp, A_long *starting_num);     typedef struct { A_char display_mode; A_char framemax; A_char frames_per_foot; A_char frames_start; A_Boolean nondrop30B; A_Boolean honor_source_timecodeB; A_Boolean use_feet_framesB; } PF_TimeDisplayPrefVersion2; |
### 影响时间表

    很久以前，我们帮助开发人员将他们的独立跟踪器与After Effects集成在一起，通过公开一组函数来为他们提供某种方式来通知我们，并通知我们对时间线的更改。 随着众多的AEGP API调用可用，这些用途并不多，但它们仍然可用。 不要将此套件与AEGP_ItemSuite混淆。
### 表 35: PF_ADVITEMSUITE1
| 函数 | 作用 |
| :--------:| :----: |
| PF_MoveTimeStep | 将当前时间num_stepsL移动到指定的方向。 PF_MoveTimeStep( PF_InData *in_data, PF_EffectWorld *world, PF_Step time_dir, A_long num_stepsL); |
| PF_MoveTimeStepActiveItem | 针对活动项目以指定方向移动num_stepsL。 PF_MoveTimeStepActiveItem( PF_Step time_dir, A_long num_stepsL); |
| PF_TouchActiveItem | 告诉After Effects必须更新活动项目。 PF_TouchActiveItem (void); |
| PF_ForceRerender | 强制After Effects重新渲染当前帧。PF_ForceRerender( PF_InData *in_data, PF_EffectWorld *world); |
| PF_EffectIsActiveOrEnabled | 返回拥有PF_ContextH的效果当前是活动还是启用（如果不是，After Effects将不会侦听来自它的函数调用）。 PF_EffectIsActiveOrEnabled( PF_ContextH contextH, PF_Boolean *enabledPB);|
### 访问辅助通道数据

    一些文件类型不仅包含像素数据， 使用PF_ChannelSuite来确定是否存在此类信息，并使用AE_ChannelSuites.h中的宏以您需要的格式检索它。
### 表 36: PF_CHANNELSUITE1
| 函数 | 作用 |
| :--------:| :----: |
| PF_GetLayerChannelCount | 检索与索引图层关联的辅助通道的数量。PF_GetLayerChannelCount( PF_ProgPtr effect_ref, PF_ParamIndex param_index,  A_long *num_channelsPL); |
| PF_GetLayerChannelIndexedRefAndDesc | 检索（按索引）指定通道的引用和说明。PF_GetLayerChannelIndexedRefAndDesc( PF_ProgPtr effect_ref, PF_ParamIndex param_index, PF_ChannelIndex channel_index, PF_Boolean *foundPB, PF_ChannelRef *channel_refP,  PF_ChannelDesc *channel_descP); |
| PF_GetLayerChannelTypedRefAndDesc |类型检索辅助通道。 只有当foundPB返回TRUE时，返回的信息才有效。  PF_GetLayerChannelTypedRefAndDesc( PF_ProgPtr effect_ref, PF_ParamIndex param_index, PF_ChannelType channel_type, PF_Boolean *foundPB, PF_ChannelRef *channel_refP,  PF_ChannelDesc *channel_descP);   PF_DataType 是下列的其中之一: PF_DataType_FLOAT 34 bytes，PF_DataType_DOUBLE 38 bytes，PF_DataType_LONG 34 bytes，PF_DataType_SHORT 32 bytes，PF_DataType_FIXED_16_16 34 bytes，PF_DataType_CHAR 31 byte，PF_DataType_U_BYTE 31 byte，PF_DataType_U_SHORT 32 bytes，PF_DataType_U_FIXED_16_16 34 bytes，PF_DataType_RGB 3 bytes。 PF_ChannelType 是下列的其中之一： PF_ChannelType_DEPTH，PF_ChannelType_NORMALS，PF_ChannelType_OBJECTID ，PF_ChannelType_MOTIONVECTOR，PF_ChannelType_BK_COLOR，PF_ChannelType_TEXTURE，PF_ChannelType_COVERAGE，PF_ChannelType_NODE，PF_ChannelType_MATERIAL，PF_ChannelType_UNCLAMPED，PF_ChannelType_UNKNOWN 。|
| PF_CheckoutLayerChannel | 检索包含与给定PF_ChannelRefPtr关联的数据的PF_ChannelChunk。PF_CheckoutLayerChannel( PF_ProgPtr effect_ref, PF_ChannelRefPtr channel_refP, long what_time, long duration, unsigned long time_scale, PF_DataType data_type, PF_ChannelChunk *channel_chunkP);|
| PF_CheckinLayerChannel |  检查PF_ChannelChunk。 始终，始终，始终检查数据。PF_CheckinLayerChannel( PF_ProgPtr effect_ref, PF_ChannelRefPtr channel_refP, PF_ChannelChunk *channel_chunkP); |

## 运动模糊

    效果处理他们自己的运动模糊，使用PF_InData> shutter_angle以及PF_InData> shutter_phase。 该插件必须设置PF_OutFlag_I_USE_SHUTTER_ANGLE，以便After Effects知道它需要此信息。 他们必须在其他时间检查自己的参数，以检查快门间隔内的变化。 如果插件在此时间间隔之外检出参数，请设置PF_OutFlag_WIDE_TIME_INPUT。 这样做可以使After Effects在抽样间隔内比较参数，并确定它们是否已更改。
## 处理路径
### 访问路径数据

    路径与其他参数类型不同，因为它们的值不能直接访问。 除了检查它们（如层参数）之外，还必须使用我们的路径数据函数套件来获取给定时间的路径细节。 请参阅PF_PathQuerySuite和PF_PathDataSuite。 传递给您时，切勿使用路径参数中存在的值，而不要先将其检出; 而删除的路径将不可用，进一步更新“懒惰”（稍后）; 除非检查出路径，否则效果不会看到这些更改。

### 操纵路径数据

您也可以使用AEGP_MaskOutlineSuite来操作路径。 请参阅“作弊”.Path参数被视为不透明的数据斑点; 必须使用get和set函数来访问和操作它们。 像图层参数一样，它们必须通过访问它们的效果检出（和检入！）。
### 顶点

路径顶点比简单的点更复杂。 所有的成员变量都是PF_FpLongs（double），并且在图层的坐标空间中。
### 表 37: PF_PATHVERTEX
| 成员 | 描述 |
| :--------:| :----: |
| x，y |  顶点位置。|
| tan_in_x，tan_in_y | 输入的切点。 |
| tan_out_x，tan_out_y | 输出的切点。|
### PF_PATHDATASUITE

    该套件提供有关路径（顶点序列）的信息。
### 表 38: PF_PATHDATASUITE1
| 函数 | 描述 |
| :--------:| :----: |
| PF_PathIsOpen | 如果路径未关闭，则返回TRUE（如果开始和结束顶点不相同）。 PF_PathIsOpen( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, PF_Boolean *openPB); |
| PF_PathNumSegments | 检索路径中的段数。 N段表示有段[0.N-1]; 段J由顶点J和J + 1定义。 PF_PathNumSegments( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, A_long *num_segmentsPL); |
| PF_PathVertexInfo | 检索指定路径的PF_PathVertex。 点的范围是[0.num_segments]; 对于封闭路径，顶点[0] ==顶点[num_segments]。 PF_PathVertexInfo( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, A_long which_pointL, PF_PathVertex *vertexP); |
| PF_PathPrepareSegLength | 这个非常直观的函数会通知After Effects，您将询问段的长度（使用下面的PF_PathGetSegLength），并且最好准备好。 frequencyL表示您希望我们抽取长度的次数; 我们的内部效应使用100。  PF_PathPrepareSegLength( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, A_long which_segL, A_long frequencyL, PF_PathSegPrepPtr *lengthPrepPP); |
| PF_PathGetSegLength |  检索给定段的长度。 PF_PathGetSegLength( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, A_long which_segL, PF_PathSegPrepPtr *lengthPrepP0, PF_FpLong *lengthPF); |
| PF_PathEvalSegLength |  检索沿给定路径段一点lengthF位置。PF_PathEvalSegLength( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, PF_PathSegPrepPtr *lengthPrepPP0, A_long which_segL, PF_FpLong lengthF, PF_FpLong *x, PF_FpLong *y); |
| PF_PathEvalSegLengthDeriv1 |  检索沿给定路径段的点长度F的位置和一阶导数。 如果你不确定为什么你需要这个，不要使用它。 数学很难。 PF_PathEvalSegLengthDeriv1( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, PF_PathSegPrepPtr *lengthPrepPP0, A_long which_segL, PF_FpLong lengthF, PF_FpLong *x, PF_FpLong *y, PF_FpLong *deriv1x, PF_FpLong *deriv1y); |
|  PF_PathCleanupSegLength |在完成评估段长度后调用此函数，因此After Effects可以正确清理PF_PathSegPrepPtr。PF_PathCleanupSegLength( PF_ProgPtr effect_ref0, PF_PathOutlinePtr pathP, A_long which_segL, PF_PathSegPrepPtr *lengthPrepPP); |
| PF_PathIsInverted |  如果路径反转，则返回TRUE。 PF_PathIsInverted( PF_ProgPtr effect_ref, PF_PathID unique_id, PF_Boolean *invertedB);|
| PF_PathGetMaskMode | 检索给定路径的模式。 PF_PathGetMaskMode( PF_ProgPtr effect_ref, PF_PathID unique_id, PF_MaskMode *modeP); 掩码模式是以下之一： PF_MaskMode_NONE，PF_MaskMode_ADD，PF_MaskMode_SUBTRACT，PF_MaskMode_INTERSECT，PF_MaskMode_LIGHTEN，PF_MaskMode_DARKEN，PF_MaskMode_DIFFERENCE，PF_MaskMode_ACCUM。 |
| PF_PathGetName | 检索路径的名称（最长为PF_MAX_PATH_NAME_LEN）。PF_PathGetName( PF_ProgPtr effect_ref, PF_PathID unique_id, A_char *nameZ); |
### PF_PATHQUERYSUITE

    该套件用于识别和访问与效果的源图层相关联的路径。
### 表 39: PF_PATHQUERYSUITE
| 函数 | 作用 |
| :--------:| :----: |
|  PF_NumPaths | 检索与效果的源图层关联的路径数量。PF_NumPaths( PF_ProgPtr effect_ref, A_long *num_pathsPL); |
| PF_PathInfo |检索指定路径的PF_PathID。 PF_PathInfo( PF_ProgPtr effect_ref, A_long indexL, PF_PathID *unique_idP); |
|  PF_CheckoutPath | 在指定的时间获取路径的PF_PathOutlinePtr。PF_CheckoutPath( PF_ProgPtr effect_ref, PF_PathID unique_id, A_long what_time, A_long time_step, A_u_long time_scale, PF_PathOutlinePtr *pathPP); |
| PF_CheckinPath |将路径释放回After Effects。 无论遇到任何错误情况，始终这样做。 每次结账必须通过签入进行平衡，否则会造成痛苦。 PF_CheckinPath( PF_ProgPtr effect_ref, PF_PathID unique_id, PF_Boolean changedB, PF_PathOutlinePtr pathP); |

## 访问相机和照明信息

使用AEGP_PFInterfaceSuite中提供的功能，效果可以访问它们应用到的图层的相机和照明信息; 请参阅Resizer示例。 您还可以使用AE_GeneralPlug.h中的许多其他功能; 可能性很大。

## 彩色空间转换

    不同的像素格式对于不同的操作很有用。 After Effects通过PF_ColorCallbacksSuite公开其内部函数。 这里是支持的格式。
### 表 40: 用于不同颜色空间的像素类型
| 像素类型 | 数据结构 |
| :--------:| :----: |
| 8 bpc ARGB | typedef struct { A_u_char alpha, red, green, blue; } PF_Pixel8; |
| 16 bpc ARGB |  typedef struct { A_u_short alpha, red, green, blue;} PF_Pixel16; |
| 32 bpc ARGB | typedef struct { PF_FpShort alpha, red, green, blue;} PF_PixelFloat, PF_Pixel32; |
| HLS (Hue, Lightness, Saturation) | typedef PF_Fixed PF_HLS_PIXEL[3] |
| YIQ (luminance, in-phasechrominance, quadraturechrominance)|  typedef PF_Fixed PF_YIQ_PIXEL[3] |
    插件可以利用以下回调函数绘制几乎所有颜色空间所编写的图像处理算法。
### 表 41: 彩色空间转换回调
| 函数 | 作用 |
| :--------:| :----: |
| RGBtoHLS | 给定一个RGB像素，返回一个HLS（色调，亮度，饱和度）像素。HLS值在固定点从0到1缩放。 替换PF_RGB_TO_HLS。 |
|   HLStoRGB | 给定一个HLS像素，返回一个RGB像素。 替换PF_HLS_TO_RGB。 |
| RGBtoYIQ | 给定一个RGB像素，返回一个YIQ（亮度，同相色度，正交色度）像素。 Y在固定点为0到1，I在固定点为-0.5959到0.5959，Q在固定点为-0.5227到0.5227。 替换PF_RGB_TO_YIQ。|
| YIQtoRGB |  给定一个YIQ像素，返回一个RGB像素。 替换PF_YIQ_TO_RGB。|
|  Luminance |给定RGB像素，返回其亮度值的100倍（0至25500）。 取代PF_LUMINANCE。 |
|  Hue|给定一个RGB像素，使其色调角度从0到255映射，其中0是0度，255是360度。 取代PF_HUE。 |
| Lightness | 给定一个RGB像素，返回其明度值（0到255）。 替换PF_LIGHTNESS。 |
| Saturation  | 给定一个RGB像素，返回其饱和度值（0到255）。 取代PF_SATURATION。 |

## 改变参数顺序，好方法

    可以添加或删除插件中的参数，而不强制用户重新应用该插件的所有实例以使用更新后的版本。 但是，为了适应这种变化，您需要进行一些预先规划。 您的用户（和技术支持人员）会对此付出努力。   
    您必须先创建一个参数数组索引。 在PF_Cmd_PARAM_SETUP期间，使用简单的枚举将索引值分配给每个参数。 枚举顺序与PF_Cmd_PARAM_SETUP期间注册参数的顺序相对应，顺序决定它们在效果控件和时间轴面板中的显示顺序。    
    为磁盘ID创建另一个枚举。 这个枚举的顺序不能改变，尽管你可能会添加到这个列表的末尾。 请注意，该列表的顺序不需要与参数数组索引的顺序一致。 参数磁盘ID应该在1到9999之间。为什么不是零？ 这是一个很长的故事...    
    在After Effects插件编程的早期“狂野西部”日子里，开发人员不打扰设置ID是相当普遍的事情。 After Effects，实现这一点，检查由该效果添加的第一个参数的ID; 如果它为零，则认为程序员没有打扰身份识别参数; After Effects然后分配每个自己的ID。 如果你从不设置参数ID，这个假设工作得很好，但如果你从NULL开始编号你的ID，那么不太好。 这就是为什么。    
    在调用PF_ADD_PARAM（）之前，请在PF_ParamDef.uu.id字段中指定磁盘ID。 如果未指定值，则After Effects会使参数顺序从1开始。参数的信息在保存时使用此ID进行标记。 通过这种方式，After Effects仍然可以理解，尽管您的“Foobarocity”滑块现在是第四个传递的参数，但它与第二个参数的参数相同。    
    要删除参数而不强制重新应用，请删除创建它的代码及其在参数数组索引列表中的条目。 但是，请勿删除其在磁盘ID列表中的条目。 要添加新参数，请在参数数组索引列表的相应位置添加一个条目，添加参数创建代码，并将磁盘ID附加到磁盘ID枚举的末尾。 要重新排序，请更改参数数组索引列表并适当地重新排序参数创建代码。
### 更改默认值？ 更改IDS

    如果你不这样做，如果有人用旧的默认值保存一个项目，然后在安装新的效果的情况下读取它，那么该参数将更改为新的默认值。普雷斯托！ 即时支持呼叫。 这是PF_ParamFlag_USE_VALUE_FOR_OLD_PROJECTS的另一个主要用例。

## 提示和小技巧
### 最好的实践

    如果您的原型与我们的原型类似，那么运行时没有崩溃的插件的第一个版本与实际发布的版本截然不同。 您的插件如何响应缩减采样，错误和异常，像素高宽比，内存不足情况以及在处理过程中被中断确定其可用性（以及您需要处理多少支持请求）等情况。
### 响应性

    尽可能使用PF_ABORT（）和PF_PROGRESS（）尽可能快地响应插件。 我们实际上测试了所有我们的可中断效果; 你会很惊讶胡思乱想的用户如何等待你的pokey效果来完成处理电影分辨率序列！ After Effects的迭代函数固有地提供了这种功能; 您无需担心在像素处理功能中调用上述功能。
### 使你的效果容易找到

    当用户搜索插件名称以外的内容时，可以在“效果和预设”选项板中显示效果。 应用效果（将设置保留为默认设置，除非您确定用户在搜索给定词语时会想要不同的东西），然后从效果控件选用板中选择“将选择另存为动画预设”。 将其保存到希望用户查找插件的名称。 让您的插件的安装程序将生成的.ffx文件放入\ Presets可执行文件旁边的\ Presets目录中。 当用户搜索保存的名称时，您的预设会显示出来。
### 在（X，Y）上采样像素

有时候，您不希望仅处理每个像素，而是希望在输入框中获得特定的偏移量。 以下是在给定（x，y）位置对像素进行采样的一种方法; 可以使用类似的代码写入给定的位置。   
PF_Pixel *sampleIntegral32(PF_EffectWorld &def, int x, int y){return (PF_Pixel*)((char*)def.data + (y * def.rowbytes) +(x * sizeof(PF_Pixel)));}   
PF_Pixel16 *sampleIntegral64(PF_EffectWorld &def, int x, int y){assert(PF_WORLD_IS_DEEP(&def));return (PF_Pixel16*)((char*)def.data + (y * def.rowbytes) + (x * sizeof(PF_Pixel16)));}    
特别感谢Profound Effects的Paul Miller，他在ae_api邮件列表上回答了这个问题。
### 一个像素的中心在哪？

    很深，伙计。 当定位点（请参见用户文档）为（0,0）时，After Effects围绕左上角像素的左上角旋转。 但是，子像素采样和区域采样回调实际上将（.0，.0）视为直接命中。 为了弥补这一点，在调用这些函数之前，从x和y值中减去0.5。 矩阵函数（transform_world）没有这个问题。 当以亚像素量翻译图像时，使输出层比其输入宽一个像素，并将原点保留在（0,0）处。
### 清理状态

    您不一定开始使用干净的输出平板进行效果处理。 我们的高斯模糊过滤器为了实现这一点，在渲染之前执行以下操作：
src_rect.left = in_data>output_origin_x;   
src_rect.right = src_rect.left + input>width;   
src_rect.top = in_data>output_origin_y;   
src_rect.bottom = src_rect.top + input>height;   
err = PF_FILL(NULL, NULL, output);   
if (!err) {err = PF_COPY(&params[0]>u.ld, output, NULL, &src_rect);}
### 缓存行为

    After Effects提供了多种方式来指定缓存行为。 PF_OutFlag_NON_PARAM_VARY，PF_OutFlag_WIDE_TIME_INPUT，PF_OutFlag_I_USE_SHUTTER_ANGLE，PF_OutFlag_I_SYNTHESIZE_AUDIO，PF_OutFlag2_I_USE_3D_CAMERA和PF_OutFlag2_I_USE_3D_LIGHTS都会影响缓存决策。   
    支持动态外标可以极大地提高性能，从而防止After Effects使其影响无效，与其他情况一样积极。 确认您的插件可以使用不同的After Effects缓存设置。 您的插件是否会像预期的那样被调用来更新？还是After Effects认为它具有有效的像素？
### 全局性能缓存考虑
    
    使用CS6中的新缓存，您可能需要在更改效果渲染后清除缓存帧，以便在更改之前渲染并存储在缓存中的帧将不会被重用。 在开发过程中手动执行此操作：   
1）在“首选项”>“媒体和磁盘缓存”中，禁用磁盘缓存   
2）单击“清空磁盘缓存”，以确保（在步骤1中禁用磁盘缓存仅禁止*写入*磁盘缓存，不一定是使用情况）   
3）重新启动
    如果遇到故障，它可能是一个合法的错误，例如SmartFX中不正确的矩形处理。另一方面，如果您修复插件中的渲染错误并发布更新，则无法期望所有用户都将清空其磁盘缓存。 用户可能拥有磁盘缓存，并且需要使其无效。 该怎么办？ 更新您的插件的效果版本。 此值（和AE内部版本号）是缓存键的一部分，因此如果您更新缓存键，则缓存中包含来自插件内容的任何帧将不再匹配。
### 对长期发展者的一些思考

    斯托尼巴拉德汇总了以下关于时间如何影响效果的总结; 你可能会发现它有帮助。 有五个in_data参数描述过滤器的时间：   
current_time   
time_step   
local_time_step   
total_time  
time_scale

它们的值取决于：   
渲染的帧   
图层和构图的持续时间   
帧率   
任何时间拉伸   
任何时间重新映射   
外部组合物的时间行为（其中一个封闭具有被过滤的层的组合物的时间行为）   
“嵌套或呈现队列中保留帧速率”（PFR）开关的设置

    正在渲染的帧影响current_time。 它在本地（层）时间系统中表示。 如果PFR开关关闭，current_time可能是任何非负值。 如果打开，它将被限制为time_step和local_time_step的倍数。 层持续时间只影响total_time。 只有当时间重新映射（TR）打开时，Comp时间才是一个因素。 在这种情况下，total_time是层持续时间和构图持续时间中较大的一个。 构图帧率仅影响time_scale。 时间拉伸仅影响time_step和local_time_step。 如果时间拉伸为负值，则这些值为负值。 即使图层的持续时间（如comp中所示）发生变化，total_time仍然不受影响。 这就好像Time Stretch在过滤器之上，但低于外部comp。 PFR不会改变Time Stretch的效果。 时间拉伸与外部拉伸不同，因为它同样影响两个步骤参数，而外部拉伸仅影响time_step。   
    时间重新映射发生在过滤器下方，因此它不会影响total_time以外的时间参数。 当TR打开时，无论实际花费多少时间，或者图层的位置在哪里，图层都会延长到与图像相同（但从不缩短）。 这可能会导致total_time变大。 它与实际的时间地图无关，只是它是否被启用。除非PFR打开，否则最大的变化来自嵌套在外部组件中。 当PFR打开时，滤波器完全与外部补偿器中的时间变化隔离。 当然，在这种情况下，current_time不一定会以time_step为增量进行移动。 它可能跳过帧或倒退。   
    当PFR关闭时，local_time_step，total_time和time_scale保持设置为内部压缩器的值，但time_step包含外部压缩器中下一帧的时间，以本地时间系统表示。 这可以是任何值，包括0.这可以被解释为瞬时时间速率，而不是持续时间。 0值可以持续任意数量的渲染帧，但current_time在本地层不会改变。   
    从另一个方向看：   
    current_time被量化为time_step间隔，除非渲染内部comp的PFR关闭的外部comp。 这是图层中的当前时间，而不是任何图像。   
    local_time_step的值仅受Time Stretch影响。 它永远不会是零，但它可能是负面的。 time_step和local_time_step始终是相同的值，除非在PFR关闭的情况下渲染外部补偿。 time_step也受外部组件的时间行为（PFR关闭）的影响。 它可以具有任何值，正值，负值或零值，并且对于每个帧（外部比较）都可以不同。 time_step可用于确定当前帧的持续时间（关闭PFR）。 total_time是图层的持续时间，除非“时间重新映射”处于打开状态，这使得图层持续时间和图像的持续时间更长。 time_scale是这样一个比例，total_time / time_scale是其comp中的图层持续时间（以秒为单位）。 它只受到帧速率的影响，尽管大概所有时间值都可以出于任何原因按比例缩放。   
    图层的固有帧速率（如果有的话）在任何地方都不可见，尽管它通常与合成帧速率相同。 如果过滤器需要访问剪辑的实际帧，则只能通过处于相同帧速率的合成，并且没有将时间延展或时间重新映射应用于其图层。 它应该使用local_time_step来确定帧的位置。
### 速率 X 时间 == 路径

    如果其中一个参数是速度或速度参数，请小心。考虑涟漪效应。它假定一个常数，并使用当前时间来确定沿着波纹走了多远（d = v * t）。如果用户随时间插入速度，则应该将从零时间到当前时间的速度函数进行积分。纹波不会这样做，但会提供一个“相位”参数，用户可以根据需要进行插值，只要速度设置为零，就可以提供正确的结果。如果要提供正确的行为，可以使用PF_CHECKOUT_PARAM（）从时间开始到当前时间对速度参数进行采样（并整合），或者可以提供“相位”或“距离”参数并警告用户关于内插速度。与渲染相比，检出许多参数值的成本可以忽略不计，并且是推荐的方法。如果您在其他时间检出参数值，或根本不使用图层参数，则即使出现错误，您也必须在完成后检入这些参数。请记住，签出参数是只读的。
### 测试

    尝试在RAM预览中使用您的插件，以确保您优雅地处理内存不足的情况。 你的插件处理内存是否正常运行？ 如果在请求内存时收到PF_Err_OUT_OF_MEMORY，是否将其传回After Effects？ 将视频效果应用于仅音频层时发生了什么？ 测试使用旧版插件创建的项目。