# Chap 2. Effect Basics
本章将提供您需要了解的所有信息，以了解基本效果插件的工作原理。这些细节对每个效果插件都很重要。当你完成这一章的时候，你将准备好有趣的东西；修改像素！

## Entry Point 入口点
AE和效果插件之间的所有通信都是由AE发起的，所有这些都是由主机（AE）调用一个入口点函数来实现的。所有的效果插件，入口点函数必须具有以下特征:  
PF_Err main (  
PF_Cmd  cmd,  
PF_InData  *in_data,  
PF_OutData  *out_data,   
PF_ParamDef  *params[],   
PF_LayerDef  *output,  
void  *extra )  
以上的入口点函数的名称是“main”，但它可以是任何被PiPL资源指定的名称。  
在每次调用的入口点函数，AE更新 PF_InData 和插件的参数数组 PF _ ParamDef [ ]（除注明外）。在从调用插件返回后，AE检查 PF _ OutData 变化，在适当的时候，用 PF _ LayerDef 效果渲染。

### 表 3: 入口点函数参数  

| 参数 | 目的 |
| :--------:| :----: |
| cmd  |AE设置命令选择器告诉插件要做什么| 
| in _ data | 关于应用程序的状态和插件被告知要执行的数据的信息。还提供了许多接口和图像处理函数的指针|
| out _ data | 通过设置out _ data来给AE返回信息|
| params | 由in_data>current_time提供的插件参数数组。 params[0] 是将要应用效果的输入图像(a PF_EffectWorld)。这些值仅在某些选择器中有效（在选择器描述中有注解）。这里详细讨论了参数。|
|output	|输出图像，由效果插件呈现并传递给AE。仅在某些选择器中有效。|
| extra	|随发送的命令或(in the case of PF_Cmd_EVENT)事件类型变化的额外参数。主要用于事件管理和参数监视。|

## Command Selector 命令选择器 
命令就是AE想要你的效果做的事。对某些选择器的响应是必需的；大多数都是可选的，尽管我们确实出于某种原因添加了它们。  
随着选择器发送每个命令，效果从AE 的pf _ indata、input和pf _ paramdef [ ]的参数值（参数描述的数组，包括输入层）中接收信息，并获得回调和功能套件。他们将信息发送回AE的pf _ outdata，并（适当时）渲染输出到一个pf _ layerdef，也称为pf _ effectworld。在事件期间，它们在extra中接收事件特定的信息。  
### Calling Sequence 调用序列
只有第一个命令选择器是可预测的；其余的调用序列由用户操作决定。
当一个插件第一次被应用时，会依次接收 PF_Cmd_GLOBAL_SETUP和 PF_Cmd_PARAM_SETUP。
每次永和添加效果到一层就会发送 PF_Cmd_SEQUENCE_SETUP 。对于每一帧由一个基本的non-SmartFX效果渲染，AE依次发送 PF_Cmd_FRAME_SETUP,  PF_Cmd_RENDER和 PF_Cmd_FRAME_SETDOWN。所有效果插件必须回应 PF_Cmd_RENDER。对于 SmartFX, PF_Cmd_SMART_PRE_RENDER 可能会在一个PF_Cmd_SMART_RENDER 被发送前被发送很多次。
  
PF_Cmd_SEQUENCE_SETDOWN 作为退出的信号再用户移除一个效果或者关闭项目时被发送。 PF_Cmd_SEQUENCE_RESETUP 在一个项目被载入或者某一效果应用的层改变时被发送。 PF_Cmd_SEQUENCE_FLATTEN 在AE项目写出到硬盘上时被发送。 PF_Cmd_ABOUT在用户从效果控制窗口（ECW）中选择About… 时被发送。 PF_Cmd_GLOBAL_SETDOWN 在AE关闭或效果的最后一个实例被移除时被发送。不要依赖此消息来确定何时从内存中删除插件；使用特定于操作系统的入口点。

### 表 4: 命令选择器

表4-1 全局选择器:所有插件都必须响应这些选择器。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_ABOUT  |显示描述插件的对话框。 填充out_data> return_msg，After Effects将以简单的模式对话框显示它。 在对话框中包含插件的版本信息。 在Mac OS上，当前资源文件将在此选择器中设置为效果模块。| 
| PF_Cmd_GLOBAL_SETUP | 设置所有必需的标志和PF_OutData字段（包括out_data> my_version）来描述插件的行为。|
| PF_Cmd_GLOBAL_SETDOWN | 释放所有全局数据（只有在您分配一些数据时才需要）。|
| PF_Cmd_PARAM_SETUP | 描述您的参数并使用PF_ADD_PARAM注册它们。 另外，注册自定义用户界面元素。 设置PF_OutData> num_params以匹配您的参数计数。 |

表4-2 序列选择器：控制序列数据处理。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_SEQUENCE_SETUP | 分配并初始化任何序列特定的数据。 当效果第一次应用时发送。 PF_InData在此时被初始化。 |
| PF_Cmd_SEQUENCE_RESETUP | 重新创建（通常是不平坦的）序列数据。 序列数据从磁盘中读取后，在合成前或复制效果后发送; After Effects在复制之前压缩序列数据。 在复制期间，PF_Cmd_SEQUENCE_RESETUP将针对旧序列和新序列发送。 不要期望PF_Cmd_SEQUENCE_RESETUPs之间有PF_Cmd_SEQUENCE_FLATTEN。 |
| PF_Cmd_SEQUENCE_FLATTEN | 在保存和复制序列时发送。 平展包含指针或句柄的序列数据，以便将其写入磁盘。 这将与项目文件一起保存。 释放unflat数据并设置out_data> sequence_data指向新的展平数据。 平面数据必须按文件存储的字节顺序排列。 从6.0开始，如果某个效果的序列数据最近已经变平，则可能会删除该效果，而不会收到额外的PF_Cmd_SEQUENCE_SETDOWN。 在这种情况下，After Effects将处理您的平面序列数据。 |
| PF_Cmd_SEQUENCE_SETDOWN | 释放所有序列数据。 |

表4-3 帧选择器：通过您的插件渲染的每个帧（或一组音频样本）传递。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_FRAME_SETUP | 分配任何帧特定的数据。 这是在每个帧被渲染之前立即发送的，以允许帧特定的设置数据。 如果您的效果更改了其输出缓冲区的大小，请指定新的输出高度，宽度和相对原点。 除输入图层外的所有参数均有效。 如果将宽度和高度设置为0，则After Effects将忽略对以下PF_Cmd_RENDER的响应。 注意：如果PF_Outflag_I_EXPAND_BUFFER被设置，您将接收到这个选择器（和PF_Cmd_FRAME_SETDOWN）两次，一次没有PF_Cmd_RENDER。 这是因为我们知道给定图层是否可见。 帧数据来自机器可能具有8MB RAM的日期。 考虑到调用序列（上图），在PF_Cmd_RENDER期间进行分配会更有效率。  |
| PF_Cmd_RENDER | 根据输入框和任何参数将效果渲染到输出中。 此渲染调用只能支持每通道渲染的8位或16位。 必须在PF_Cmd_SMART_RENDER中处理每个通道的32位渲染。 PF_InData中的所有字段均有效。 如果您对此选择器的响应中断（您对PF_ABORT或PF_PROGRESS的调用返回错误代码），则不会使用您的结果。 在这个选择器中你不能删除frame_data; 您必须等到PF_Cmd_FRAME_SETDOWN。|
| PF_Cmd_FRAME_SETDOWN | 释放在PF_Cmd_FRAME_SETUP期间分配的任何帧数据。|
| PF_Cmd_AUDIO_SETUP | 在每个音频呈现之前发送。 请求输入音频的时间跨度。 分配并初始化任何序列特定的数据。 如果您的效果要求输入时间跨度不同于输出时间跨度，请更新PF_OutData中的_startsampL_和_endsampL_字段。|
| PF_Cmd_AUDIO_RENDER | 用效果编辑的音频填充PF_OutData.dest_snd。 PF_InData中的所有字段均有效。 如果您对此选择器的响应中断（您对PF_ABORT或PF_PROGRESS的调用返回错误代码），则不会使用您的结果。|
| PF_Cmd_AUDIO_SETDOWN | 释放在PF_Cmd_AUDIO_SETUP期间分配的内存。 |
| PF_Cmd_SMART_PRE_RENDER  | 仅限SmartFX。 根据影响实施的任何标准，确定影响需要产生其输出的输入区域。|
| PF_Cmd_SMART_RENDER  |仅限SmartFX。 执行渲染并为要求渲染效果的区域提供输出。|

表4-4 消息传递：AE和插件之间的通信通道。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_EVENT  | 这个选择器使用额外的参数; 要处理的事件类型由e_type字段指示，这是extra指向的结构的成员。 请参阅效果UI和事件。 |
| PF_Cmd_USER_CHANGED_PARAM | 用户更改了参数值。 只有您设置了PF_ParamFlag_SUPERVISE标志，您才会收到此命令。 您修改参数以控制值，或者使一个参数的值影响其他值。 参数可以通过不同的操作进行修改。 in_data.current_time设置为用户在UI中查看的帧的时间（内部为转换为层时间的当前时间），同时它们正在更改触发PF_Cmd_USER_CHANGED_PARAM的参数。 这也是自动添加关键帧的时间（如果已经没有，并且秒表已启用）。 这通常与紧跟在PF_Cmd_RENDER后面的值相同（除非大写锁定已关闭），但不一定 - 可能会打开其他计算机窗口，导致在不同时间响应更改的参数进行渲染。 |
| PF_Cmd_UPDATE_PARAMS_UI | 效果控件调色板（ECP）需要更新。 这可能在打开ECP或在组合内移动到新时间后发生。 您可以通过调用PF_UpdateParamUI（）修改参数特征（例如启用或禁用它们）。 响应此命令只能进行整体更改。 在响应PF_Cmd_UPDATE_PARAMS_UI时不要更改参数值; 相反，在PF_Cmd_USER_CHANGED_PARAM期间这样做。 只有在PiPL中设置了PF_OutFlag_SEND_UPDATE_PARAMS_UI以及PF_Cmd_GLOBAL_SETUP期间，才会定期发送此命令。 注意：切勿在此选择器中检查参数。 递归不良几乎可以保证结果。 |
| PF_Cmd_DO_DIALOG | 显示选项对话框。 当点击选项按钮（或者选择了菜单命令）时发送。 只有当效果之前表明它有对话时才会发送此选择器（通过设置全局PF_OutFlag_I_DO_DIALOG标志来响应PF_Cmd_GLOBAL_SETUP）。 在版本3.x中，PF_Cmd_DO_DIALOG传递的参数无效。 这已不再是这种情况; 插件可以访问非层参数，在其他时候检出参数，并在PF_Cmd_DO_DIALOG期间执行UI更新。它们仍然可能不会更改参数的值。 |
| PF_Cmd_ARBITRARY_CALLBACK |管理你的任意数据类型。 如果您注册了自定义数据类型参数，则只会收到此信息。 额外的参数指示正在调用哪个处理函数。 自定义数据类型将在Implementation中进一步讨论。 |
| PF_Cmd_GET_EXTERNAL_DEPENDENCIES | 仅当在PF_Cmd_GLOBAL_SETUP期间设置PF_OutFlag_I_HAVE_EXTERNAL_DEPENDENC IES时才会发送。 填充一个字符串句柄（在额外指向的PF_ExtDependenciesExtra中），并描述插件的依赖关系，确保为终止空字符分配空间。 如果没有依赖关系要报告，则只返回字符串句柄的NULL指针。 如果检查类型为PF_DepCheckType_ALL_DEPENDENCIES，请报告插件可能需要呈现的所有内容。 如果检查类型为PF_DepCheckType_MISSING_DEPENDENCIES，则只报告缺失的项目（如果没有缺失，则报告为空字符串）。|
| PF_Cmd_COMPLETELY_GENERAL | 回应AEGP。 额外的参数指向AEGP发送的任何参数。 AEGP只能与响应此选择器的效果进行通信。 |
| PF_Cmd_QUERY_DYNAMIC_FLAGS | 5.0中的新功能 只发送给在PF_OutFlags2，PiPL中和PF_Cmd_GLOBAL_SETUP期间指定PF_OutFlag2_SUPPORTS_QUERY_DYNAMIC_F LAGS的插件。 对于所有的动态标志，如果你在这个命令期间改变它们，你必须在PF_Cmd_GLOBAL_SETUP期间设置标志。 这个选择器将在任意时间发送。作为响应，效果应该访问其（非层）的参数，并决定是否任何支持PF_Cmd_QUERY_DYNAMIC_FLAGS应设置，如标志：PF_OutFlag_WIDE_TIME_INPUT，PF_OutFlag_NON_PARAM_VARY，PF_OutFlag_PIX_INDEPENDENT，PF_OutFlag_I_USE_SHUTTER_ANGLE，PF_OutFlag2_I_USE_3D_CAMERA，PF_OutFlag2_I_USE_3D_LIGHTS，PF_OutFlag2_DOESNT_NEED_EMPTY_PIXELS，PF_OutFlag2_REVEALS_ZERO_ALPHA，PF_OutFlag2_DEPENDS_ON_UNREFERENCED， _MASKS，PF_OutFlag2_OUTPUT_IS_WATERMARKED。 After Effects将此信息用于缓存和优化目的，因此请尽可能快地做出响应。 |

### 差别是什么？

PF _ Cmd _ USER _ CHANGED _ PARAM 和 PF _ Cmd _ UPDATE _ PARAMS _ UI有微妙的差别。效果需要区分用户是真的改变一个参数值(PF_Cmd_USER_CHANGED_PARAM),还是只是在时间线上擦除(PF_Cmd_UPDATE_PARAMS_UI, 在插件首次载入时被发送)。

## PF_InData

AE的沟通系统，工程，层和音频信息会使用PF_InData。在将每个命令选择器发送到插件之前，对该结构进行更新。只对特定的PF_Cmds有效的领域会被注释。另外，不要担心；虽然PF_InData是惊人的大，你不需要记住每个成员的目的；你将只在有时使用一些领域。

### 表 5: PF_InData

| 名称 | 描述 |
| :--------:| :----: |
| inter  | 用于用户交互的回调，添加参数，检查用户是否已中断效果，显示进度条，以及在呈现当前时间以外的时间获取源框架和参数值。 交互回调函数中描述了这个非常有用的函数套件。 |
| utils | 图形和数学回调。 该指针始终定义。 |
| effect_ref |必须传递给大部分各种回调例程的不透明数据。 After Effects使用它来识别您的插件。|
| quality | 当前质量设置，PF_Quality_HI或PF_Quality_LO。 效果在LO中应该更快，而在HI中更准确。 图形工具回调在LO和HI质量之间表现不同， 你的效果应该如此！ 该字段在所有帧和序列选择器中定义。 |
| version | 效果规格版本，指示您需要在PF_Cmd_GLOBAL_SETUP期间成功运行的版本。|
| serial_num | 调用应用程序的序列号。 |
| appl_id |调用应用程序的标识符。 如果您的插件在After Effects中运行，则appl_id包含应用程序创建者代码'FXTC'。 如果它在Premiere Pro中运行，它将是'PrMr'。 使用它来测试您的插件是否与另一个应用程序一起使用。  |
| num_params | 输入参数计数。|
| what_cpu | 在Mac OS中，这包含CPU类型的格式塔值（请参见Inside Macintosh，第6卷）。 在Windows上未定义。|
| what_fpu | 在Mac OS中，这包含FPU类型的格式塔值。 在Windows上未定义。|
| current_time | 当前帧的渲染时间，在PF_Cmd_RENDER期间有效。 这是图层中的当前时间，而不是任何构图。 如果图层从时间0以外开始或时间拉伸，图层时间和组合时间是不同的。 当前帧号是current_time除以time_step。 当前时间（以秒为单位）是current_time除以time_scale。 要处理时间拉伸，合成帧速率更改和时间重新映射，After Effects可能会要求效果在非整数时间（两帧之间）进行渲染。 为此做好准备; 不要以为只会要求帧边界上的帧。 注：从CS3（8.0）开始，可能会要求效果在负电流时间渲染。定了！|
| time_step | 正在渲染当前源帧的持续时间。在嵌套合成的几种情况下，此源帧持续时间可能与图层中帧之间的时间跨度（local_time_step）不同。该值可以通过除以time_scale转换为秒数。计算其他源帧时间时（例如PF_CHECKOUT_PARAM），请使用此值而不是local_time_step。如果图层时间反转，则可能为负值。如果在嵌套合成上应用时间重映射，则可以从一帧到下一帧变化。当源材料在嵌套合成中拉伸或重新映射时，可以与local_time_step不同。例如，当内部组合以不同的帧速率嵌套在外部组合中，或者时间重新映射应用于外部组合时，可能发生这种情况。如果PF_Cmd_SEQUENCE_SETUP对于所有帧都不是常量，则该值将为0。它将在PF_Cmd_FRAME_SETUP和PF_Cmd_FRAME_SETDOWN选择器中正确设置。警告：这可能是零，所以在分割之前检查它。|
| total_time | 图层的持续时间。 如果图层延时超过100％，则会相应调整该值; 但如果图层缩短了时间，则该值不会受到影响。 如果启用时间重新映射，则此值将是构图的持续时间。 该值可以通过除以time_scale转换为秒。 |
| local_time_step | 图层中的帧之间的时间差异。 受任何时间拉伸应用于图层。 如果图层时间反转，则可能为负值。 与time_step不同，这个值从一帧到下一帧是不变的。 该值可以通过除以time_scale转换为秒。 对于在图层的整个帧范围内保持不变的步长值，请使用基于构图的帧速率和图层拉伸的local_time_step。|
| time_scale | current_time，time_step，local_time_step和total_time的单位为秒。如果time_scale为30，则current_time，time_step，local_time_step和total_time的单位为30秒。 time_step可能会是3，表示该序列实际上是以每秒10帧的速度渲染的。 total_time可能是105，表示该序列长3.5秒。|
| field |仅当在PF_Cmd_GLOBAL_SETUP期间设置PF_OutFlag_PIX_INDEPENDENT时才有效。 选中此字段以查看您是否只能处理上部或下部字段。 |
| shutter_angle | 运动模糊快门角度。 值范围从0到1，代表360度。 除非启用运动模糊并检查目标图层，否则将为零。 shutter_angle == 180表示current_time和current_time + 1/2 time_step之间的时间间隔。 只有在PF_Cmd_GLOBAL_SETUP期间设置了PF_OutFlag_I_USE_SHUTTER_ANGLE时才有效。 有关如何在效果中实现运动模糊的详细信息，请参阅运动模糊部分。|
| width,height| 源图层的尺寸，与输入图像参数中的宽度和高度字段不一定相同。 缓冲区大小调整效果会导致这种差异。 不受降采样影响。 |
| extent_hint | 输入层和输出层的可见部分的交集; 包围转换为图层坐标的合成矩形。 仅迭代这个矩形的像素可以显着加速你的效果。 有关正确使用方法，请参阅本章后面的注释。 |
| output_origin_x ,output_origin_y |输入缓冲区中输出缓冲区的来源。 仅当效果改变原点时才为非零。|
| downsample_x,downsample_y |点控制参数和图层参数尺寸会自动调整，以补偿告诉After Effects仅渲染每n个像素的用户。 效果需要下采样因子来解释表示图像中像素距离的标量参数（如滑块）。 例如，如果下采样因子在每个方向上为1/2（下采样因子表示为比率），则应将4像素模糊解释为2像素模糊。仅在PF_Cmd_SEQUENCE_SETUP，PF_Cmd_SEQUENCE_RESETUP，PF_Cmd_FRAME_SETUP和PF_Cmd_FRAME_RENDER期间有效。|
| pixel_aspect_ratio| 像素宽高比（宽度比高度）。 |
| in_flags | 不用 |
| global_data,sequence_data,frame_data | 您的插件在其他选择器中存储的数据。 在调用插件之前和之后，通过After Effects锁定和解锁。 |
| start_sampL | 开始采样编号，相对于音频图层的开始。|
| dur_sampL |音频持续时间，以样本数量表示。音频专用。|
| total_sampL |  音频层中的样本; 相当于样本中表达的total_time。 |
| src_snd | 描述输入声音的PF_SoundWorld。音频专用。|
| pica_basicP | 指向PICA Basic套件的指针，用于获取其他套件。  |
| pre_effect_source_origin_x,pre_effect_source_origin_y | 输入缓冲区中源图像的来源。 仅在使用帧选择器发送时才有效。 仅当在同一图层上出现此效果之前的一个或多个效果调整了输出缓冲区的大小并移动了原点时才为非零值。 检查调整大小和新原点以确定输出区域。 这对于具有隐式空间操作的效果（点控制除外）很有用，例如在图像中心周围翻转文件。 注：检查点参数在当前时间调整为预效果原点，而不是检出时间。 |
| shutter_phase |从帧时间到快门打开时间的偏移量，以帧持续时间的百分比表示。  |

### EXTENT_HINT用法

(注：提示矩形对于SmartFX更有效和复杂。)   
    使用extent_hint只处理那些输出要求的像素；这是你能做的一个简单的优化。告诉AE你使用in_data > extent_hint通过在PF_Cmd_GLOBAL_SETUP期间(且在你的 PiPL里)在PF_OutData中设置PF_OutFlag_USE_OUTPUT_EXTENT 。测试extent_hint代码前从设置菜单中禁用缓存，这样AE可以在你的项目发生任何改变时随时渲染你的效果。否则，缓存机制将模糊插件的（可能不正确的）输出。  
    在项目中移动层会使它被剪裁。output>extent_hint是项目中可见层的一部分。向你的层添加一个遮罩然后移动它。这改变了包围图像所有的非零α区的extent_hint。in_data > extent_hint是这两个矩形（项目和遮罩）的交集，并会随两个矩形而改变。在调整大小和原点移动之前，在原始输入图层的坐标空间中计算扩展矩形，以简化设置PF_OutFlag_PIX_INDEPENDENT的效果的输入和输出扩展区之间的矩形交集。要在输出缓冲区的坐标系中获取输出范围，请使用PF_InData> output_origin_x和y字段对extent_hint进行偏移。  
    在计算输出大小时考虑降采样; 用户必须能够以全分辨率进行渲染。 如果输出缓冲区比30,000超过30,000，请将其限制为该大小，并考虑显示警报对话框。一旦代码行为正确，启用缓存并查看效果需要重新呈现的频率。 考虑一下阴影; 用户经常将静态阴影应用于静止图像。 output> extent_hint被忽略，所以更多地使用缓存。对于缓冲区扩展效果，请将output> extent_hint与插件的转换边界相交，并在PF_Cmd_FRAME_SETUP期间相应地设置大小。

### 现在增加了20%像素!  
    从6.0开始，通过的extent_hints比图层本身大20％，以帮助我们进行预测渲染决策。许多效果将缓冲区“只是一点点”展开，AE通常会在稍后使用提示矩形。

### 点控制和缓冲区扩展POINT CONTROLS AND BUFFER EXPANSION    
    通过在PF_Cmd_FRAME_SETUP期间在PF_InData中设置output_origin_x / y来扩展输出缓冲区位置，从而扩展原始图层左上角的效果。 这种转变会在pre_effect_source_origin_x / y中报告给后续效果。 点参数会自动调整为此换档。在效果之前应用缓冲扩展器（如高斯模糊或Resizer SDK示例），并使用较大的调整大小值。 如果你的效果没有正确处 pre_effect_source_origin_x / y，打开和关闭模糊将会改变输出的位置。所有点参数值（在任何时候）都有由pre_effect_source_origin_x / y描述的移位值。 对于大多数效果来说，这是透明的。但是，如果缓冲区扩展随时间变化（如动画模糊量），则原点移动将移动非动画点。 设计在帧之间缓存点参数值的效果时请考虑这一点。

## PF_OUTDATA  
使用PF_OutData将插件所做的更改传达给After Effects。注意修改这些字段的有效时间。
### 表6: PF_OUTDATA     
| 字段 | 描述 |
| :--------:| :----: |
| my_version |将此标志（使用PF_VERSION宏）设置为您的插件代码的版本。 After Effects使用此数据来决定要加载哪个重复效果。|
| name |不用 |
| global_data | 每次调用时将在PF_InData中返回给您的句柄。 使用After Effects的内存分配功能。 |
| num_params |After Effects根据对PF_ADD_PARAM进行的调用次数以及隐式输入层来检查此字段。 |
| sequence_data | 在接收PF_Cmd_SEQUENCE_SETUP时可分配，此句柄将在所有后续调用期间在PF_InData中传回给您。|
| flat_sdata_size | 未使用（After Effects知道大小，因为您使用它的分配函数来获取内存）。 |
| frame_data | 在PF_Cmd_FRAME_SETUP期间处理您（可能已分配）。 这不会写入磁盘; 它用于将来自PF_Cmd_FRAME_SETUP响应的信息传递给PF_Cmd_RENDER或PF_Cmd_FRAME_SETDOWN（如果调整输出缓冲区大小，则必须执行此操作）。 否则，这种内存很少使用。|
| width, height, origin | 如果输出图像大小与输入不同，则在PF_Cmd_FRAME_SETUP期间设置。 宽度和高度是输出缓冲区的大小，原点是输入应该映射到输出的点。 要创建一个5像素的投影并离开，请将原点设置为（5，5）。 |
| out_flags  | 将消息发送到After Effects。 或多个值一起 |
| return_msg |  After Effects显示您放置在此处的任何C字符串（在每个命令选择器后检查并清除）。|
| start_sampL,dur_sampL,dest_snd | 仅用于音频命令。|
| out_flags2  | 将消息发送到After Effects。 或多个值一起。|  

这些标志将能力和状态信息传达给After Effects。 在以前的版本中，它们也被用来发送基本消息，例如 刷新UI，发送错误消息。这些功能已经被功能套件取代，所有新的消息功能都将以这种格式出现。 但是，功能标志仍包含在PiPL中。 在更改时更新PiPL和源代码。 在After Effects会话期间，可以更改这些标志中的许多标志。 

### 表7: PF_OUTFLAGS  
| 标志 | 表明 |
| :--------:| :----: |
| PF_OutFlag_KEEP_RESOURCE_OPEN  |插件的资源必须在所有命令中都可用。 在PF_Cmd_GLOBAL_SETUP期间，插件的资源始终处于打开状态，但在所有其他时间（PF_Cmd_ABOUT和PF_Cmd_DO_DIALOG期间除外）都不可用，除非已设置此标志。 在PF_Cmd_GLOBAL_SETUP以外的任何时间需要访问资源时设置。 注：我们建议插件加载并将必要的资源存储在全局数据中，而不是保持文件资源的打开状态。|
| PF_OutFlag_WIDE_TIME_INPUT | 效果会在current_time以外的时间检出一个参数。 如果您从另一次使用参数（包括图层参数），请设置此标志。 否则，After Effects将无法正确地使效果使用的缓存帧无效。 在PF_Cmd_GLOBAL_SETUP期间设置。 如果您设置了此标志，我们强烈建议您也设置PF_OutFlag2_AUTOMATIC_WIDE_ TIME_INPUT以获得更好的性能。 |
| PF_OutFlag_NON_PARAM_VARY |  设置此标志后，After Effects将效果应用于静止时，After Effects不会缓存输出。 否则，如果可能，After Effects将缓存您的输出以用于渲染其他帧。 如果输出根据参数值之外的内容而变化，请设置此标志。 如果效果在应用于静止图像时产生变化的帧并且所有参数都是常量，那么这肯定表示应该设置该位（例如Wave Warp）。 例如，粒子效应将需要这个。 在PF_Cmd_GLOBAL_SETUP期间设置。 可以在PF_Cmd_QUERY_DYNAMIC_FLAGS期间根据需要动态重写。 尽可能关闭此功能以提高性能。|
| PF_OutFlag_RESERVED6 | 没用过。 以前是PF_OutFlag_SEND_PARAMS_UPDATE。 由PF_OutFlag_REFRESH_UI取代。|
| PF_OutFlag_SEQUENCE_DATA_NEEDS_FLATTENING |After Effects和Premiere Pro都假定此标志已设置。 当序列数据包含引用项目（指针，句柄）时，需要展平，这些项目必须展平以便存储并取消拼合使用。 请参阅PF_Cmd_SEQUENCE_RESETUP。|
| PF_OutFlag_I_DO_DIALOG | 效果将显示一个响应PF_Cmd_DO_DIALOG的对话框。 在PF_Cmd_GLOBAL_SETUP期间设置，在PF_Cmd_SEQUENCE_SETUP期间检查。 注意：该效果对PF_OutFlag_I_DO_DIALOG的响应不可恢复。 如果需要进行此类更改，则可以使用自定义UI中的任意数据。|
| PF_OutFlag_USE_OUTPUT_EXTENT | 效果尊重输出extent_rect。 在PF_Cmd_GLOBAL_SETUP期间设置。 有关正确使用方法，请参阅本章末尾的详细信息。 注意：对于SmartFX已过时。|
| PF_OutFlag_SEND_DO_DIALOG | 效果必须显示对话框的功能（为了与Photoshop插件兼容添加）。 After Effects在PF_Cmd_SEQUENCE_SETUP后发送PF_Cmd_DO_DIALOG。 在PF_Cmd_SEQUENCE_RESETUP期间设置，而不是在PF_Cmd_GLOBAL_SETUP期间 |
| PF_OutFlag_DISPLAY_ERROR_MESSAGE |  在错误对话框中显示return_msg的内容。 无论何时return_msg为非NULL，After Effects将在对话框中显示内容，如果设置了此标志，则该对话框将成为错误对话框。 在任何命令之后设置，并且可以在调试过程中使用。 这也是为tryout版本实现nag消息的好方法。 |
| PF_OutFlag_I_EXPAND_BUFFER |  效果扩展了输出缓冲区。 在PF_Cmd_GLOBAL_SETUP期间设置。 在PF_Cmd_FRAME_SETUP期间设置此标志和PF_OutFlag_USE_OUTPUT_EXTENT以使用输出extent_rect与新缓冲区大小的交集。 使用pre_effect_source_origin字段来检测其他转换。 注意：如果需要，只需设置此标志; 它大大降低了缓存效率。 注意：对于SmartFX已过时。 |
| PF_OutFlag_PIX_INDEPENDENT | 给定像素与其周围的像素无关。 在PF_Cmd_GLOBAL_SETUP或PF_Cmd_QUERY_DYNAMIC_FLAGS期间设置。 例如，色彩校正效果通常与像素无关，失真不是。 注：如果您的效果不使用一个像素的颜色值来影响相邻像素的颜色值，请设置此标志！ 它可以提供显着的性能改进。|
| PF_OutFlag_I_WRITE_INPUT_BUFFER |  该效果写入输入缓冲区。 这是有限的使用; 在保存分配的同时，会使某些管道缓存失效。 在PF_Cmd_GLOBAL_SETUP期间设置。|
| PF_OutFlag_I_SHRINK_BUFFER  | 该效果基于extent_rect缩小其缓冲区，以提高内存效率。 尽可能在PF_Cmd_GLOBAL_SETUP期间设置。 注意：对于SmartFX已过时。 |
| PF_OutFlag_WORKS_IN_PLACE,PF_OutFlag_SQUARE_PIX_ONLY  | 不用 |
|  PF_OutFlag_CUSTOM_UI | 该效果具有自定义用户界面，并且需要PF_Cmd_EVENT消息。 在PF_Cmd_GLOBAL_SETUP期间设置。|
| PF_OutFlag_RESERVED5 | 不用 |
| PF_OutFlag_REFRESH_UI | 刷新整个效果控制，合成和图层窗口。 在PF_Cmd_EVENT，PF_Cmd_RENDER和PF_Cmd_DO_DIALOG期间设置。 如果在PF_Cmd_EVENT期间刷新自定义UI，我们建议使用粒度更精细的新重绘机制。 |
| PF_OutFlag_NOP_RENDER | 在PF_Cmd_FRAME_SETUP期间设置此标志以使当前渲染无效。 |
| PF_OutFlag_I_USE_SHUTTER_ANGLE  | 表示渲染图像取决于shutter_angle的值。 |
| PF_OutFlag_I_USE_AUDIO |效果参数取决于使用PF_CHECKOUT_LAYER_AUDIO获取的音频数据。|
| PF_OutFlag_I_AM_OBSOLETE | 效果可用于处理最初应用的旧项目，但不会出现在效果菜单中。|
| PF_OutFlag_FORCE_RERENDER | 效果做了需要重新渲染的更改。 PF_ChangeFlag_CHANGED_VALUE也会强制重新渲染。 |
| PF_OutFlag_PiPL_OVERRIDES_OUTDATA_OUTFLAGS | After Effects将使用PiPL outflags，并忽略在PF_Cmd_GLOBAL_SETUP期间设置的那些。 |
| PF_OutFlag_I_HAVE_EXTERNAL_DEPENDENCIES|效果取决于外部文件（或外部字体）。 如果设置，After Effects将发送PF_Cmd_GET_EXTERNAL_DEPENDENCIES。 |
| PF_OutFlag_DEEP_COLOR_AWARE | 该效果处理16-bpc颜色。|
| PF_OutFlag_SEND_UPDATE_PARAMS_UI | 在PF_Cmd_GLOBAL_SETUP期间设置该标志以接收PF_Cmd_UPDATE_PARAMS_UI。 |
| PF_OutFlag_AUDIO_FLOAT_ONLY |  效果需要PF_SIGNED_FLOAT格式的音频数据。 After Effects将执行任何所需的格式转换。 您还必须设置PF_OutFlag_AUDIO_EFFECT_TOO或PF_OutFlag_AUDIO_EFFECT_ONLY。 |
| PF_OutFlag_AUDIO_IIR |  如果（音频）效果是无限脉冲响应滤波器，则在PF_Cmd_GLOBAL_SETUP期间设置。 如果给定时间的输出取决于以前时间的输出，则为真。 当IIR滤波器接收到PF_Cmd_AUDIO_RENDER时，输入音频时间跨度与输出音频时间跨度相同（当它们与PF_Cmd_AUDIO_SETUP中请求的输出时间跨度相交时）。 响应PF_Cmd_AUDIO_SETUP，滤波器可以请求较早时间的音频（如延迟效果）。 过滤器可以从较早的时间访问参数，并且应该将它们（以及临时音频）缓存在序列数据中。 如果生成的音频不符合请求的输出音频时间，则应将输出音频持续时间设置为零。 滤波器可以使用参数和输入音频更新其延迟线。 缓存了延迟线后，根据最后一次缓存的延迟线在PF_Cmd_AUDIO_SETUP期间请求更多输入音频。 使用PF_HasParamChanged来确定您的缓存是否有效。 |
| PF_OutFlag_I_SYNTHESIZE_AUDIO | 如果效果生成音频，则在PF_Cmd_GLOBAL_SETUP时间内设置，即使在静音时也是如此。 您还必须设置PF_OutFlag_AUDIO_EFFECT_TOO或PF_OutFlag_AUDIO_EFFECT_ONLY。 |
| PF_OutFlag_AUDIO_EFFECT_TOO | 如果效果改变音频，则在PF_Cmd_GLOBAL_SETUP期间设置。 |
| PF_OutFlag_AUDIO_EFFECT_ONLY  |如果效果只改变音频输出，则在PF_Cmd_GLOBAL_SETUP期间设置。|

### PF_OUTFLAGS2
  我们在After Effects 5.0中添加了第二套outflags; 部分是为了未来扩展的空间，另一部分是为了打破现有标志再利用的坏习惯。 与PF_OutFlags一样，在After Effects会话期间，可以更改这些标志中的很多标志。 当你做出改变时，不要忘记更新PiPL和你的源代码。

### 表8: PF_OUTFLAGS2

| 标志 | 表明 |
| :--------:| :----: |
| PF_OutFlag2_NONE |无|
| PF_OutFlag2_SUPPORTS_QUERY_DYNAMIC_FLAGS | 该效果响应PF_Cmd_QUERY_DYNAMIC_FLAGS。 必须在PiPL中和PF_Cmd_GLOBAL_SETUP期间设置。|
| PF_OutFlag2_I_USE_3D_CAMERA | 该效果可以访问3D相机信息。 |
| PF_OutFlag2_I_USE_3D_LIGHTS | 该效果可以访问3D照明信息。 |
| PF_OutFlag2_PARAM_GROUP_START_COLLAPSED_FLAG | 这个标志本身并不控制参数组的旋转状态。 通过在PF_ParamFlags中设置PF_ParamFlag_START_COLLAPSED标志，可在PF_Cmd_PARAM_SETUP期间设置每个单独参数组的初始崩溃状态。 但除非效果设置了这一点，否则这些单独的设置将不会被遵守。 否则，默认情况下所有参数组都会折叠。 请记住在PF_Cmd_GLOBAL_SETUP期间在PiPL和这里设置此标志。|
| PF_OutFlag2_I_AM_THREADSAFE | 目前这没有做什么。 如果这听起来很有趣，那么您可能会对PF_OutFlag2_PPRO_DO_NOT_CLONE_SEQUENCE_DATA_FOR_RENDER感兴趣，如下所述。|
| PF_OutFlag2_CAN_COMBINE_WITH_DESTINATION |最初添加用于Premiere使用，但不再使用。|
|  PF_OutFlag2_DOESNT_NEED_EMPTY_PIXELS |添加用于渲染优化; 收缩传递给效果的输入缓冲区以排除任何空像素（其中，空的意思是“零阿尔法”，除非设置了PF_OutFlag2_REVEALS_ZERO_ALPHA，在这种情况下RGB也必须为零）。 在PF_Cmd_GLOBAL_SETUP或PF_Cmd_QUERY_DYNAMIC_FLAGS期间设置。 修剪缓冲区的来源可以在in_data> pre_effect_source_origin中找到。 如果这些标志和PF_OutFlag_I_EXPAND_BUFFER集合的输入完全为空，则可能会使用空输入缓冲区调用，并且必须能够处理这种情况而不会崩溃。 注意：此标志可能导致输出缓冲区的大小发生改变。 注意：对于SmartFX已过时。 |
| PF_OutFlag2_REVEALS_ZERO_ALPHA |  这是执行者需要最重视的一个标志，因为它代表了默认行为的变化。设置此标志，如果效果可以使用零alpha的像素并在其中显示RGB数据（如我们的设置通道效果）。这告诉After Effects在确定效果的输入时不要修剪这些像素。该标志可在PF_Cmd_QUERY_DYNAMIC_FLAGS期间更改。请注意，尽管此标志可能导致更改extent_hint的大小，但它不会更改图像缓冲区大小。从6.0开始，掩码边界框外的像素将被清零。如果你的效果可以揭示这样的像素，告诉AE不要通过设置这个标志来丢弃这些RGB值。如果你的效果不总是显示这样的像素，请动态设置此位。要查看您的效果是否需要此位设置，请将明显小于图层的遮罩应用于实体，然后应用该效果并将其设置为其alpha修改状态。如果掩码的矩形边界框变为可见，则需要设置该位。 |
| PF_OutFlag2_PRESERVES_FULLY_OPAQUE_PIXELS| 保留这些像素！ |
| PF_OutFlag2_SUPPORTS_SMART_RENDER | 该效果使用SmartFX API。 |
| PF_OutFlag2_FLOAT_COLOR_AWARE | 该效果支持32-bpc浮点颜色表示。 注意：PF_OutFlag2_SUPPORTS_SMART_RENDER也必须设置。 |
| PF_OutFlag2_I_USE_COLORSPACE_ENUMERATION| 这是针对Premiere Pro中不同色彩空间进行优化的效果。 有关更多详细信息，请参阅Premiere Pro SDK。 |
| PF_OutFlag2_I_AM_DEPRECATED | 在PF_Cmd_GLOBAL_SETUP期间设置此效果可将效果放置在“效果”面板中的本地化“Obsolete”文件夹中。 与PF_OutFlag_I_AM_OBSOLETE比较。 |
| PF_OutFlag2_PPRO_DO_NOT_CLONE_SEQUENCE_DATA_FOR_RENDER | 在Premiere Pro中支持，而不是在After Effects中支持。 这会影响Premiere Pro如何使用多线程来驱动插件。|
| PF_OutFlag2_AUTOMATIC_WIDE_-TIME_INPUT |  在PF_Cmd_GLOBAL_SETUP期间设置。需要设置PF_OutFlag_WIDE_TIME_INPUT（允许您支持旧主机），但是会有效地覆盖该标志。设置后，所有参数签出都将被跟踪，以便主机了解过期依赖性，并且效率更高。例如，如果您只设置了旧的PF_OutFlag_WIDE_TIME_INPUT，则任何时候在效果上游的任何时间都会发生变化，您将被调用重新渲染。有了这个标志集，如果一个给定的帧17已经从时间0-17检出了东西，那么AE将知道帧18+的任何变化都不会影响该缓存帧。请注意，如果您使用此新标志，则不得在序列数据（或其他任何地方）中缓存任何时间相关数据，除非在使用时间相关数据之前使用PF_GetCurrentState（）/ PF_AreStatesIdentical（）验证该缓存。这仅适用于SmartFX（设置PF_OutFlag2_SUPPORTS_SMART_RENDER的那些）。如果你还没有设置，After Effects会默默地把它当作PF_OutFlag_WIDE_TIME_INPUT。 |
| PF_OutFlag2_I_USE_COMP_TIMECODE |  在PF_Cmd_GLOBAL_SETUP期间设置。 这让AE知道如果合成开始时间和/或掉帧设置已被修改，它应该重新产生效果。 |
| PF_OutFlag2_DEPENDS_ON_UNREFERENCED_MASKS | CS6新增功能。如果您要查看路径参数未直接引用的路径，请设置此参数，例如 如果你打算在所有口罩上画一个中风。 这是必要的，因此After Effects知道在修改了掩码并使其看起来不被效果引用时使输出无效。 在PF_Cmd_GLOBAL_SETUP或PF_Cmd_QUERY_DYNAMIC_FLAGS期间设置。 |
| PF_OutFlag2_OUTPUT_IS_WATERMARKED |CS6新增功能。在PF_Cmd_GLOBAL_SETUP期间设置此项，如果您的输出将以某种方式加水印，使其不适合最终使用，可能是因为用户正在使用未经许可的演示版本。 例如，在PF_Cmd_QUERY_DYNAMIC_FLAGS期间的应用会话过程期间改变该状态是可以的。 浮动许可证状态发生变化。 实际上这种状态异步更改的插件作者必须小心使下一个渲染符合从PF_Cmd_QUERY_DYNAMIC_FLAGS返回的最后一个状态，否则竞争条件可能会导致缓存不正确的帧。 （如果您只是为了响应DO_DIALOG而改变这个，这是一个非问题。）|

## 参数
    参数是随时间变化的值的流; 源图像，滑块，角度，点，颜色，路径以及用户可以操纵的任何任意数据类型。 它们作为PF_ParamDefs的数组传递给插件，尽管数组中的值仅在某些选择器中有效。
    After Effects效果API的最佳方面之一是参数插值和管理。 在29.97 fps帧的四分之一期间快门角度改变多少？ 不是你的问题; 将其留给After Effects。
    使用PF_ADD_PARAM（）在PF_Cmd_PARAMS_SETUP期间描述您的插件参数。 您可能需要（约）38 kajillion的参数，或者您的用户愿意在要求退款之前进行筛选。 做出明智的选择。
    通过在注册PF_ParamDefs和AEFX_CLR_STRUCT（在AE_Macros.h中定义）之前清除PF_ParamDefs来避免无数问题。

### 表9：参数类型
| 参数类型 | 参数类型，PF_ParamDefUnion成员，参数值数据类型 | 描述 |
| :--------:| :----: | :----: |
| PF_Param_LAYER | PF_LayerDef ，ld ，A_long | 构图中的图像和音频图层。 所有效果自动至少有一个图层参数param [0]，它们应用到的图层。 当用作效果参数时，它们显示为一个下拉菜单，用户可以用它选择当前构图中的一个图层。 下拉菜单内容由After Effects生成。 注意：这是对包含像素和音频采样的图层的引用，而不是实际的像素和音频采样。|
| PF_Param_SLIDER | PF_SliderDef ，sd ，long | 不再使用|
|  PF_Param_FIX_SLIDER | PF_FixedSliderDef， fd， PF_Fixed | 已过时。 多年来，我们推广固定滑块。 我们现在推荐PF_Param_FLOAT_SLIDERs。 额外的精度有助于在许多情况下，并没有像以前那样昂贵。 另外，我们只是厌倦了低字节/高字节的恶意。 FIX_SLIDER比PF_Param_SLIDER提供更高的精度。 独立指定UI小数位数。 忽略PF_Fixed的低位字以获得积分结果。 |
| PF_Param_FLOAT_-SLIDER | PF_FloatSliderDef ，fs_d， PF_FPLong |  滑块代表数值。 FLOAT_SLIDER包含音频滤波器使用的相位，精度和曲线容差值。 指定最小值和最大值，用户可以移动滑块或键入数字来指定设置。 PF_Param_FLOAT_SLIDERs也响应音频过滤器中讨论的滑块标志。|
| PF_Param_ANGLE | PF_AngleDef ，ad ，PF_Fixed | 角度（固定点）度，精确到一小部分程度。 用户可以指定多次旋转，从而产生大于360的值。|
| PF_Param_CHECKBOX | PF_CheckBoxDef， bd， PF_Boolean | PF_ParamFlag_CANNOT_INTERP被强制打开所有复选框。 |
| PF_Param_COLOR | PF_ColorDef ，cd ，PF_Pixel | RGB值（不使用alpha）用户可以选择使用标准颜色选择器或使用吸管工具。 为了实现浮点精度，请使用PF Color Param Suite来检索值。 |
| PF_Param_POINT |  PF_PointDef ，td ，PF_Fixed | 一个二维点。 该点在目标图层空间中提供x和y值。 在CS5.5中的新增功能，为了获得浮点精度，请使用PF Point Param Suite来检索值。 遵循Dusty历史课程：在API规范版本12.1（After Effects 4.0）之前，该点的默认值在固定点为0到100之间，小数点在位16（即标准固定点）。 在固定点中指定（50,50）会生成图像的中心。 您为点控制返回的值是绝对像素，具有一定数量的定点精度。 因此，如果您将默认位置（50,50）作为默认位置，并且用户将效果应用于640 x 480层，则您将发送的默认值为固定点（320,240）。 在12.1之前指定API版本的插件仍然会得到旧的行为。|
|PF_Param_POPUP  | PF_PopupDef ，pd， A_long |  选择列表。 在包含（只读）弹出条目列表（“Entry1 | Entry2 | Entry3”）列表的namesptr中构建一个字符串。 After Effects复制数据并创建一个弹出式菜单。 一旦参数被添加，这些条目就不能被修改。 “（ - ”的条目将导致在先前和后续条目之间绘制分隔符。|
| PF_Param_ARBITRARY_DATA | PF_ArbitraryDef，arb_d，??? |自定义数据类型。 任意参数都包含一个ID（您可以在给定效果中使用多个自定义数据类型），一个默认值（因此After Effects知道您的数据类型应该以什么开始）以及实际参数的句柄。 在AE中，必须指定PF_PUI_TOPIC / PF_PUI_CONTROL或PF_PUI_NO_ECW。 在PPro 8.0及更高版本中，可以不设置这些标志，这样可以在效果控件的右侧看到参数的关键帧轨迹，而无需创建自定义控件。 |
| PF_Param_PATH | 路径参数是对应用于与效果相同的图层的蒙版的引用。 路径参数数据不能直接访问; 使用PF_PathQuerySuite和PF_PathDataSuite来管理和查询路径。 PF_PathDef.path_id包含用户选择的掩码的索引。 使用AEGP_GetLayerMaskByIndex可以获得相应的AEGP_MaskRefH。 |
|  PF_Param_GROUP_START，PF_Param_GROUP_END | (none) | 参数组（主题）将参数组织到集合中。 每个组都收到它自己的twirly，并将在相对于相邻参数或组的ECP中缩进。 一个组可以嵌套在另一个组中。 每个twirly可以由用户旋转打开或关闭，或通过效果以编程方式。 效果可能会选择让某些组以三次旋转打开的方式进行初始化，而其他方法则可以关闭三分钟旋转。 |
| PF_Param_BUTTON  |PF_Button，button_d，(no value) | CS5.5到After Effects的新功能。 一个简单的按钮。 使用参数监视来检测何时按下按钮。|
| PF_Param_POINT_3D | PF_Point3D，point3d_d，PF_FpLong (3) | CS5.5中的新增内容 在Premiere Pro中不受支持。 一个三维点。|

### 滑块范围问题？
    如果您的滑块似乎被禁用但未灰显，请检查valid_min，slider_min，valid_max和slider_max字段。 该参数是PF_Param_FIX_SLIDER吗？ 如果是这样，你是否将你的分钟和最大值转换为合理的固定值？ 如果您使用AE_Macros.h中提供的宏，他们期望收到整数; 通过固定点值不起作用。

### 点参数起源
    After Effects修改任何点参数以考虑原点偏移，由修改输出尺寸的“上游”效果引入。 即使ECP UI指示点参数的值是（0,0），偏移量也已经考虑在内。

## PF_PARAMDEF
    After Effects通过在每个选择器上生成一个PF_ParamDefs数组，以在当前时间描述插件的参数。 params数组中的值只在某些选择器中有效（这在选择器描述中有所标注）。
### PARAM ZERO
    第一个参数params [0]是应用效果的输入图像（PF_EffectWorld）。 所有参数类型都由PF_ParamDef表示。 使用联合，所以只有PF_ParamDef的相关部分需要（或应该）填充。
### 表10: PF_PARAMDEF
| 数据类型 | 名称 | 描述 |
| :--------:| :----: | :----: |
| A_long  | id | 此参数的ID。 如果您维护各个版本的参数ID，则可以在未来版本的插件中重新排序参数，而不会导致用户重新应用您的效果。  |
| PF_ChangeFlags | change_flags |   如果您更改了参数值，请进行设置。 仅在拖动（不是单击！）事件期间有效，PF_Cmd_USER_CHANGED_PARAM或PF_Cmd_UPDATE_PARAMS_UI。|
| PF_ParamUIFlags | ui_flags  |  在添加之前指定参数的UI行为; 在事件处理过程中只能设置PF_PUI_DISABLED。 |
| A_short | ui_width，ui_height |  参数用户界面的宽度和高度（仅适用于非标准参数）。|
| PF_ParamType | param_type  |  参数类型 |
| A_char[32] | name | 参数名称。 可以在事件处理期间进行更改。 是的，自After Effects 1.0以来，要求更长的参数名称。 想象一下，在31个人物中充分描述你的世界变化效果是语言挑战，如haiku。 |
| PF_ParamFlags | flags |   在添加之前指定参数的UI行为; 只有在事件处理过程中可以设置PF_ParamFlag_COLLAPSE_TWIRLY。 |
| PF_ParamDefUnion |  u |  所有可能的参数类型的联合。 只有param_type指定的类型包含有意义的数据。|

### 参数UI标志
    用这些标志控制参数的用户界面。 不要混淆UI标志和行为标志; 它们驻留在参数定义中的不同字段中，如果误用，会导致不可预知的行为。
### 表 11: 参数UI标志
| 标志 | 描述 |
| :--------:| :----: |
| PF_PUI_TOPIC |  如果您为参数的“主题”处理PF_Cmd_EVENTs，请设置此标志。 “主题”是效果控制窗口（ECW）中参数UI的部分，当对该参数旋转双箭头时仍然可以看到该部分。 如果您设置了该标志，则还必须在PF_Cmd_GLOBAL_SETUP时间设置PF_OutFlag_CUSTOM_UI。|
| PF_PUI_CONTROL | 如果您在ECP中处理控制区域的PF_Cmd_EVENTs（当您旋转参数的微调器时变得不可见的区域），请设置此标志。 如果您设置了该标志，则还必须在PF_Cmd_GLOBAL_SETUP时间设置PF_OutFlag_CUSTOM_UI。 查看活动了解更多详情。|
| PF_PUI_STD_CONTROL_ONLY |  如果仅需要标准控件，请设置此标志 - 没有数据流将与此参数关联，因此在时间轴面板中不会有关键帧可用。 您可能想要用标准控件来控制序列数据中的某些内容。 或者在您的arb数据或者comp窗口中的自定义UI中，或者对多个其他控件进行分组设置。 该标志不能与PF_Param_CUSTOM，PF_Param_NO_DATA，PF_Param_LAYER PF_Param_ARBITRARY_DATA，PF_Param_PATH一起使用。 如果你设置了这个标志，你还必须设置PF_ParamFlag_SUPERVISE（否则你永远不会发现值的变化，并且该设置永远不会用于任何事情）。 该标志不需要设置PF_OutFlag_CUSTOM_UI标志。 如果您想要PF_Param_ARBITRARY_DATA的标准控件，只需使用支持的参数类型PF_PUI_STD_CONTROL_ONLY添加一个（或更多），然后在处理PF_Cmd_USER_CHANGED_PARAM时可以修改您的ARB数据。 |
| PF_PUI_NO_ECW_UI |  如果您不希望UI出现在效果控制窗口中，请设置此标志。 推测，您正在通过其他方法设置参数的值（例如，在comp窗口中的自定义UI，或者在PF_Cmd_USER_CHANGED_PARAM处理与PF_ParamFlag_SUPERVISE设置不同的参数时）。 在AE中，这不会影响时间轴中的关键帧可见性。 在PPro中，它会删除整行，所以你不会看到关键帧。|
| PF_PUI_ECW_SEPARATOR | 不在After Effects中使用，但在Premiere中使用。 如果你想在效果控制窗口中的这个参数上方画一条粗线，设置这个标志。 这提供了这样的参数可以可视化分组，如果需要（不添加组）。 该标志可以在运行时通过PF_UpdateParamUI（）方法更改。 |
| PF_PUI_DISABLED |  禁用（变灰）参数，通常是响应PF_Cmd_USER_CHANGED_PARAM。|
| PF_PUI_DONT_ERASE_TOPIC | After Effects不会擦除参数主题。 |
| PF_PUI_DONT_ERASE_CONTROL |  After Effects不会擦除参数控制。|
| PF_PUI_RADIO_BUTTON | 不在After Effects中使用，但在Premiere中使用。 将参数显示为一个单选按钮组。 仅对PF_Param_POPUP有效。 |
| PF_PUI_INVISIBLE | 首先在Premiere中受支持，现在在After Effects CS6及更高版本中受支持。 这隐藏了效果控件和时间轴中的参数UI。 仅限Premiere：该标志是动态的，并且在PF_UpdateParamUI回调期间可以切换参数可见性。|

    除了这些标志之外，还可以使用AEGP_GetDynamicStreamFlags隐藏或显示效果参数。
### 参数标志
    行为标志和UI标志描述参数的不同质量。 在PF_Cmd_PARAM_SETUP期间添加参数前进行设置。 注意事件期间可能设置的标志。
### 表 12: 参数标志 
| 标志 | 含义 |
| :--------:| :----: |
| PF_ParamFlag_CANNOT_TIME_VARY | 参数不随时间变化; 时间轴面板中不会提供关键帧控件。|
| PF_ParamFlag_CANNOT_INTERP | 值不是代数插值的。 您仍然可以使用不连续（保持）插值。 用于打开或关闭参数。 加速渲染。 |
| PF_ParamFlag_COLLAPSE_TWIRLY |  在PF_Cmd_USER_CHANGED_PARAM期间设置此标志。 处理PF_Cmd_UPDATE_PARAMS_UI和PF_Cmd_USER_CHANGED_PARAM消息时，现在可以设置和清除此位，以便随意旋转参数和组。|
| PF_ParamFlag_SUPERVISE |  设置为接收此参数的PF_Cmd_USER_CHANGED_PARAM消息。 有关更多信息，请参阅参数监控。|
| PF_ParamFlag_START_COLLAPSED  | 控制主题微调器的旋转状态。 可以在参数监视期间更改，而不仅仅是在PF_Cmd_PARAM_SETUP期间。 除非设置了PF_OutFlag2_PARAM_GROUP_START_COLLAPSED，否则该标志将不会被遵守。 |
| PF_ParamFlag_USE_VALUE_FOR_OLD_PROJECTS |这只会影响使用较旧版本效果保存的项目的加载，后者会在稍后添加参数。 设置时，PF_ADD_PARAM（）中设置的PF_ParamDef.value字段将用于初始化缺少的参数，但当新应用或重置效果时，dephault字段仍将用于参数的初始值。 当你希望参数默认为一个值，但需要设置其他值以保留旧项目的渲染行为时，这非常有用。 |
| PF_ParamFlag_LAYER_PARAM_IS_TRACKMATTE | 仅适用于Premiere Pro：仅适用于图层参数。 指示将图层参数用作应用滤镜的轨迹遮罩。 在After Effects中忽略。|
| PF_ParamFlag_EXCLUDE_FROM_HAVE_INPUTS_CHANGED | 只有在效果设置PF_OutFlag2_AUTOMATIC_WIDE_TIME_INPUT并且将调用PF_AreStatesIdentical或PF_HaveInputsChangedOverTimeSpan时才相关。|
| PF_ParamFlag_SKIP_REVEAL_WHEN_UNHIDDEN | CS6新增功能 如果此参数未隐藏，则此标志将指示After Effects不旋转打开任何父项，并且不会在“效果控件”面板和“时间轴”面板中将参数滚动到视图中。 After Effects在绘制笔触时内部使用此行为，以免泄露参数分散用户注意力。 但是，在另一种情况下，打开时间重新映射时，会显示该参数。 所以我们为您提供对您自己的效果参数的相同控制。 |

### PF_VALUEDISPLAYFLAGS
    在PF_ParamDefUnion中，PF_FloatSliderDef和PF_FixedSliderDef都有一个成员变量PF_ValueDisplayFlags，它允许它们响应用户的像素值显示首选项（它们在信息选项板中设置）。 如果设置此参数，参数值将显示为0-1,0-255,0-32768或0.0到1.0，具体取决于首选项。 您还可以设置第一位（PF_ValueDisplayFlag_PERCENT）以将百分号附加到参数的显示值。

    我们知道你绝对不会做这样的事情，但是如果你创建一个以百分比形式显示的参数，不要让用户通过允许0到100之外的任何范围来混淆。百分比意味着“出于一百”。

## PF_EFFECTWORLD / PF_LAYERDEF
    After Effects使用PF_EffectWorlds表示图像，也称为PF_LayerDefs。
### 表13: PF_EFFECTWORLD结构
| 项 | 描述 |
| :--------:| :----: |
| world_flags | 目前，唯一的标志是：PF_WorldFlag_DEEP - 如果世界是16-bpc PF_WorldFlag_WRITEABLE则设置 - 表示允许您更改世界的图像数据。 通常效果不能改变输入图像数据; 只有输出。|
| data | 指向图像数据的指针，存储为PF_PixelPtr。 不要直接访问; 使用访问器宏。 After Effects中的图像数据始终按照从低位字节到高位字节包含Alpha，Red，Green和Blue的顺序字组织。|
| rowbytes | 图像像素块中每行的长度（以字节为单位）。 像素块包含高度线，每条宽度像素后跟一些填充字节。 宽度像素（四倍，因为每个像素长度为四个字节）加上可选的额外填充加起来为行字节。 使用此值遍历图像数据。 行末尾的平台特定填充使遍历整个缓冲区变得不明智。 相反，使用高度和rowbytes找到每一行的开始。 注：该值不会根据字段渲染是否处于活动状态而变化。 注意：具有相同尺寸的输入和输出世界可以使用不同的rowbytes值。 |
| width,height | 像素缓冲区的宽度和高度。|
| extent_hint  | 包含图层中所有不透明（非零阿尔法）像素的最小矩形。 这定义了需要输出的区域。 如果您的插件随扩展程度而变化（如扩散抖动），请忽略此操作并每次渲染全帧。 |
| pix_aspect_ratio |  像素长宽比表示为PF_Rational。 注：效果可以将此值用于检出图层，但必须对其应用的图层使用PF_InData.pixel_aspect_ratio。 抱歉。|
| platform_ref |  不再在CS5中使用。 平台特定的参考信息。 在Windows上，这包含一个不透明的值。 在Mac OS下，PF_GET_PLATFORM_REFS从PF_EffectWorld提供一个CGrafPtr和一个GDeviceHandle。 注：在PF_Cmd_GLOBAL_SETUP期间无法获取platform_ref，因为还没有任何输出上下文。 请耐心。 |

### ROWBYTES IN PF_EFFECTWORLDS
    不要以为你可以使用（width * sizeof（current_pixel_type））+ 4或其他什么来访问PF_EffectWorld的下一个扫描线; 改为使用PF_EffectWorld的rowbytes。 切勿在PF_EffectWorld的指定区域之外写入; 这可能会损坏不属于您的缓存图像缓冲区。

    要测试您的效果是否符合PF_EffectWorld> rowbytes，请在效果后应用Grow Bounds效果。 输出缓冲区将有比输入更大的行数（尽管它仍然具有相同的逻辑大小）。

### 字节对齐
    PF_EffectWorld中的像素不保证是16字节对齐的。效果可能会得到PF_EffectWorld较大的子区域。 Apple的用于像素处理优化的示例代码的用户已被警告。
### 深色
    除了每通道8位颜色外，After Effects还支持16位和32位浮点每通道颜色。 效果将永远不会接受具有不同比特深度的输入和输出世界，也不会接收比他们声称能够处理的比特深度更高的世界。

### 用于不透明（数据类型）像素的访问宏（ACCESSOR MACROS）
    使用以下宏访问（不透明）PF_PixelPtrs中的数据。 简单地将一种类型的指针转换为另一种类型的指针是不安全的！ 为了使它工作，需要一个演员阵容，没有什么能够阻止你投射错误。 我们可能会在稍后的时间更改它的实现（当时你会感谢我们强制这个抽象级别）。
### TABLE 14: PF_PIXELPTR 访问宏
|宏 | 目的|
| :--------:| :----: |
| PF_GET_PIXEL_DATA16 |  获取指定世界中的16-bpc像素的指针。 如果世界不是16-bpc，返回的像素指针将为NULL。 第二个参数是可选的; 如果它不是NULL，则返回的像素将是传入像素中值的解释，就像它在指定的PF_EffectWorld中一样。PF_GET_PIXEL_DATA16 (PF_EffectWorld *wP, PF_PixelPtr pP0, PF_Pixel16 **outPP); |
| PF_GET_PIXEL_DATA8 |  在指定的世界中获取指向8-bpc像素的指针。 如果世界不是8-bpc，则返回的像素指针将为NULL。 第二个参数是可选的; 如果它不是NULL，则返回的像素将是传入像素中值的解释，就像它在指定的PF_EffectWorld中一样。 PF_GET_PIXEL_DATA8 (PF_EffectWorld *wP, PF_PixelPtr pP0, PF_Pixel8 **outPP);|

    将PF_GET_PIXEL_DATA16和PF_GET_PIXEL_DATA8视为安全（ahem）铸造例程。 所需的代码实际上非常简单，可以从PF_EffectWorld输出中获取PF_Pixel16 *。

PF_EffectWorld：
{
PF_Pixel16 *deep_pixelP = NULL;
PF_Err err = PF_Err_NONE;
err = PF_GET_PIXEL_DATA16(output, NULL, &deep_pixelP);
}

    如果世界没有深度像素，则返回deep_pixelP为NULL。 第二个参数不经常使用，应该作为NULL传递; 传递未包含在PF_EffectWorld中的PF_PixelPtr以将其强制转换为PF_EffectWorld的深度）。

## ERRORS
总是，总是（永远！）从main（）返回一个PF_Err。 插件必须将所有错误传回After Effects。 除非您已经处理过它们，否则将错误（通过回调和PICA套件返回给您）传递给After Effects是非常重要的。 警惕返回正确的错误代码，并处理你分配的任何内存。我们很认真。
### 表 15: 错误代码
|错误 | 含义|
| :--------:| :----: |
|PF_Err_NONE |  成功。|
|PF_Err_OUT_OF_MEMORY  | 内存分配失败。 请注意，RAM预览会导致此情况，因此After Effects将会期望从您的插件接收此错误。|
|PF_Err_INTERNAL_STRUCT_DAMAGED |  使用数据结构的问题。|
|PF_Err_INVALID_INDEX | 查找/使用数组成员的问题。|
|PF_Err_UNRECOGNIZED_PARAM_TYPE | 参数数据的问题。|
|PF_Err_INVALID_CALLBACK| 通过指针访问函数的问题。|
|PF_Err_BAD_CALLBACK_PARAM | 使用传递给回调的参数的问题。|
|PF_Interrupt_CANCEL | 用户取消了渲染。|
|PF_Err_CANNOT_PARSE_KEYFRAME_TEXT  |当将剪贴板解析为关键帧数据时发生问题时，从PF_Arbitrary_SCAN_FUNC中将其返回。|

### 错误报告政策
    After Effects具有用于错误处理的一致策略; 遵守它。

    如果您在插件代码中遇到错误，请立即将其报告给用户，然后再从插件返回到After Effects。 After Effects将插件执行期间遇到的操作系统错误视为您的错误。 如果您从我们的回调函数中返回错误代码，请将其传回After Effects; 我们已经报道过它。 After Effects中不会报告内存不足错误。 在RAM预览期间，以及After Effects以-noui模式运行时，错误报告始终被抑制。
    
    要报告插件中的错误，请设置PF_OutFlag_DISPLAY_ERROR_MESSAGE，并在PF_OutData> return_msg中描述错误。 这样做会将您的错误输入到渲染日志中，并防止渲染引擎或脚本驱动的渲染系统挂起。

### 深入!
    现在你已经对效果插件有了基本的了解，并准备开始尝试一些真实的代码。 继续前进，开始吧！
    
    在获得了插件设置的基础知识之后，您可能会遇到一些关于可重用代码，高级功能以及如何优化代码以使其更快的问题。 为此，After Effects通过函数套件公开了其大量的内部功能。通过依靠效用函数的After Effects代码，您应该能够快速实现图像处理算法。 这将在下一章讨论。
  
