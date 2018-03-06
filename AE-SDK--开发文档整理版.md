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

表 3: 入口点函数参数  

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

表 4: 命令选择器

表4-1 全局选择器:所有插件都必须响应这些选择器。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_ABOUT  |Display a dialog describing the plug-in. Populate out_data>return_msg and After Effects will display it in a simple modal dialog. Include your plugin’s version information in the dialog. On Mac OS, the current resource file will be set to your effects module during this selector.| 
| PF_Cmd_GLOBAL_SETUP | Set any required flags and PF_OutData fields (including out_data>my_version) to describe your plug-in’s behavior.|
| PF_Cmd_GLOBAL_SETDOWN | Free all global data (only required if you allocated some).|
| PF_Cmd_PARAM_SETUP | Describe your parameters and register them using PF_ADD_PARAM. Also, register custom user interface elements. Set PF_OutData>num_params to match your parameter count. |

表4-2 序列选择器：控制序列数据处理。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_SEQUENCE_SETUP | Allocate and initialize any sequence-specific data. Sent when the effect is first applied. PF_InData is initialized at this time. |
| PF_Cmd_SEQUENCE_RESETUP | Re-create (usually unflatten) sequence data. Sent after sequence data is read from disk, during pre-composition, or when the effect is copied; After Effects flattens sequence data before duplication. During duplication, PF_Cmd_SEQUENCE_RESETUP is sent for both the old and new sequences. Don’t expect a PF_Cmd_SEQUENCE_FLATTEN between PF_Cmd_SEQUENCE_RESETUPs. |
| PF_Cmd_SEQUENCE_FLATTEN | Sent when saving and when duplicating the sequence. Flatten sequence data containing pointers or handles so it can be written to disk. This will saved with the project file. Free the unflat data and set the out_data>sequence_data to point to the new flattened data. Flat data must be correctly byte-ordered for file storage. As of 6.0, if an effect’s sequence data has recently been flattened, the effect may be deleted without receiving an additional PF_Cmd_SEQUENCE_SETDOWN. In this case, After Effects will dispose of your flat sequence data. |
| PF_Cmd_SEQUENCE_SETDOWN | Free all sequence data. |

表4-3 帧选择器：通过您的插件渲染的每个帧（或一组音频样本）传递。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_FRAME_SETUP | Allocate any frame-specific data. This is sent immediately before each frame is rendered, to allow for frame-specific setup data. If your effect changes the size of its output buffer, specify the new output height, width, and relative origin. All parameters except the input layer are valid. If you set width and height to 0, After Effects ignores your response to the following PF_Cmd_RENDER. NOTE: If PF_Outflag_I_EXPAND_BUFFER is set, you will receive this selector (and PF_Cmd_FRAME_SETDOWN) twice, once without PF_Cmd_RENDER between them. This is so we know whether or not the given layer will be visible. Frame data dates from the days when machines might have 8MB of RAM. Given the calling sequence (above), it’s much more efficient to just allocate during PF_Cmd_RENDER.  |
| PF_Cmd_RENDER | Render the effect into the output, based on the input frame and any parameters. This render call can only support 8-bit or 16-bit per channel rendering. 32-bit per channel rendering must be handled in PF_Cmd_SMART_RENDER. All fields in PF_InData are valid. If your response to this selector is interrupted (your calls to PF_ABORT or PF_PROGRESS returns an error code), your results will not be used. You cannot delete frame_data during this selector; you must wait until PF_Cmd_FRAME_SETDOWN. |
| PF_Cmd_FRAME_SETDOWN | Free any frame data allocated during PF_Cmd_FRAME_SETUP. |
| PF_Cmd_AUDIO_SETUP | Sent before every audio render. Request a time span of input audio. Allocate and initialize any sequence-specific data. If your effect requires input from a time span other than the output time span, update the _startsampL_ and _endsampL_ field in PF_OutData. |
| PF_Cmd_AUDIO_RENDER | Populate PF_OutData.dest_snd with effect-ed audio. All fields in PF_InData are valid. If your response to this selector is interrupted (your calls to PF_ABORT or PF_PROGRESS returns an error code), your results will not be used.|
| PF_Cmd_AUDIO_SETDOWN | Free memory allocated during PF_Cmd_AUDIO_SETUP. |
| PF_Cmd_SMART_PRE_RENDER  | SmartFX only. Identify the area(s) of input the effect will need to produce its output, based on whatever criteria the effect implements. |
| PF_Cmd_SMART_RENDER  |SmartFX only. Perform rendering and provide output for the area(s) the effect was asked to render.  |

表4-4 消息传递：AE和插件之间的通信通道。

| 选择器 | 响应 |
| :--------:| :----: |
| PF_Cmd_EVENT  | This selector makes use of the extra parameter; the type of event to be handled is indicated by the e_type field, a member of the structure pointed to by extra. See Effect UI & Events. |
| PF_Cmd_USER_CHANGED_PARAM | The user changed a parameter value. You will receive this command only if you’ve set the PF_ParamFlag_SUPERVISE flag. You modify the parameter to control values, or make one parameter’s value affect others. A parameter can be modified by different actions. in_data.current_time is set to the time of the frame that the user is looking at in the UI (internally, the current time of the comp converted into layer time) while they are changing the param that triggered the PF_Cmd_USER_CHANGED_PARAM. It’s also the time of a keyframe that is added automatically (if there isn’t one already, and the stopwatch is enabled). This is usually the same as the value passed for the PF_Cmd_RENDER that follows immediately after (unless caps lock is down), but not necessarily – there could be other comp windows open that cause a render at a different time in response to the changed param. |
| PF_Cmd_UPDATE_PARAMS_UI | The effect controls palette (ECP) needs to be updated. This might occur after opening the ECP or moving to a new time within the composition. You can modify parameter characteristics (enabling or disabling them, for example) by calling PF_UpdateParamUI(). Only cosmetic changes may be made in response to this command. Don’t change parameter values while responding to PF_Cmd_UPDATE_PARAMS_UI; do so during PF_Cmd_USER_CHANGED_PARAM instead. This command will only be sent regularly if PF_OutFlag_SEND_UPDATE_PARAMS_UI was set in the PiPL, and during PF_Cmd_GLOBAL_SETUP. NOTE: Never check out parameters during this selector. Recursive badness is almost guaranteed to result. |
| PF_Cmd_DO_DIALOG | Display an options dialog. this is sent when the Options button is clicked (or a menu command has been selected). This selector will only be sent if the effect has previously indicated that it has a dialog (by setting the global PF_OutFlag_I_DO_DIALOG flag in response to PF_Cmd_GLOBAL_SETUP). in version 3.x, the params passed with PF_Cmd_DO_DIALOG were invalid. This is no longer the case; plug-ins can access nonlayer parameters, check out parameters at other times, and perform UI updates during PF_Cmd_DO_DIALOG.They still may not change the parameter’s values. |
| PF_Cmd_ARBITRARY_CALLBACK | Manage your arbitrary data type. You’ll only receive this if you’ve registered a custom data type parameter. The extra parameter indicates which handler function is being called. Custom data types are discussed further in Implementation.  |
| PF_Cmd_GET_EXTERNAL_DEPENDENCIES | Only sent if PF_OutFlag_I_HAVE_EXTERNAL_DEPENDENC IES was set during PF_Cmd_GLOBAL_SETUP. Populate a string handle (in the PF_ExtDependenciesExtra pointed to by extra) with a description of your plug-in’s dependencies, making sure to allocate space for the terminating NULL character. Return just a NULL pointer for the string handle if there are no dependencies to report. If the check type is PF_DepCheckType_ALL_DEPENDENCIES, report everything that might be required for your plug-in to render. Report only missing items (or a null string if nothing’s missing) if the check type is PF_DepCheckType_MISSING_DEPENDENCIES. |
| PF_Cmd_COMPLETELY_GENERAL | Respond to an AEGP. The extra parameter points to whatever parameter the AEGP sent. AEGPs can only communicate with effects which respond to this selector. |
| PF_Cmd_QUERY_DYNAMIC_FLAGS | New in 5.0. Sent only to plug-ins which have specified PF_OutFlag2_SUPPORTS_QUERY_DYNAMIC_F LAGS in PF_OutFlags2, in their PiPL and during PF_Cmd_GLOBAL_SETUP. With all of the dynamic flags, if you will ever change them during this command, you must have set the flag on during PF_Cmd_GLOBAL_SETUP. This selector will be sent at arbitrary times. In response, the effect should access its (non-layer) parameters, and decide whether any of the flags that support PF_Cmd_QUERY_DYNAMIC_FLAGS should be set, such as: PF_OutFlag_WIDE_TIME_INPUT, PF_OutFlag_NON_PARAM_VARY, PF_OutFlag_PIX_INDEPENDENT, PF_OutFlag_I_USE_SHUTTER_ANGLE, PF_OutFlag2_I_USE_3D_CAMERA, PF_OutFlag2_I_USE_3D_LIGHTS, PF_OutFlag2_DOESNT_NEED_EMPTY_PIXELS, PF_OutFlag2_REVEALS_ZERO_ALPHA, PF_OutFlag2_DEPENDS_ON_UNREFERENCED, _MASKS, PF_OutFlag2_OUTPUT_IS_WATERMARKED. After Effects uses this information for caching and optimization purposes, so try to respond as quickly as possible. |

### 差别是什么？

PF _ Cmd _ USER _ CHANGED _ PARAM 和 PF _ Cmd _ UPDATE _ PARAMS _ UI有微妙的差别。效果需要区分用户是真的改变一个参数值(PF_Cmd_USER_CHANGED_PARAM),还是只是在时间线上擦除(PF_Cmd_UPDATE_PARAMS_UI, 在插件首次载入时被发送)。

## PF_InData

AE的沟通系统，工程，层和音频信息会使用PF_InData。在将每个命令选择器发送到插件之前，对该结构进行更新。只对特定的PF_Cmds有效的领域会被注释。另外，不要担心；虽然PF_InData是惊人的大，你不需要记住每个成员的目的；你将只在有时使用一些领域。

### 表 5: PF_InData

| 名称 | 描述 |
| :--------:| :----: |
| inter  | Callbacks used for user interaction, adding parameters, checking whether the user has interrupted the effect, displaying a progress bar, and obtaining source frames and parameter values at times other than the current time being rendered. This very useful function suite is described in Interaction Callback Functions. |
| utils | Graphical and mathematical callbacks. This pointer is defined at all times. |
| effect_ref | Opaque data that must be passed to most of the various callback routines. After Effects uses this to identify your plug-in. |
| quality | The current quality setting, either PF_Quality_HI or PF_Quality_LO. Effects should perform faster in LO, and more accurately in HI. The graphics utility callbacks perform differently between LO and HI quality; so should your effect! This field is defined during all frame and sequence selectors. |
| version | Effects specification version, Indicate the version you need to run successfully during PF_Cmd_GLOBAL_SETUP. |
| serial_num | The serial number of the invoking application. |
| appl_id | The identifier of the invoking application. If your plug-in is running in After Effects, appl_id contains the application creator code ‘FXTC’. If it is running in Premiere Pro, it will be ‘PrMr’. Use this to test whether your plug-in, licensed for use with one application, is being used with another.  |
| num_params | Input parameter count. |
| what_cpu | Under Mac OS this contains the Gestalt value for CPU type (see Inside Macintosh, volume 6). Undefined on Windows. |
| what_fpu | Under Mac OS this contains the Gestalt value for FPU type. Undefined on Windows. |
| current_time | The time of the current frame being rendered, valid during PF_Cmd_RENDER. This is the current time in the layer, not in any composition. If a layer starts at other than time 0 or is time-stretched, layer time and composition time are distinct. The current frame number is current_time divided by time_step. The current time in seconds is current_time divided by time_scale. To handle time stretching, composition frame rate changes, and time remapping, After Effects may ask effects to render at non-integral times (between two frames). Be prepared for this; don’t assume that you’ll only be asked for frames on frame boundaries. NOTE: As of CS3 (8.0), effects may be asked to render at negative current times. Deal! |
| time_step | The duration of the current source frame being rendered. In several situations with nested compositions, this source frame duration may be different than the time span between frames in the layer (local_time_step). This value can be converted to seconds by dividing by time_scale. When calculating other source frame times, such as for PF_CHECKOUT_PARAM, use this value rather than local_time_step. Can be negative if the layer is time-reversed. Can vary from one frame to the next if time remapping is applied on a nested composition. Can differ from local_time_step when source material is stretched or remapped in a nested composition. For example, this could occur when an inner composition is nested within an outer composition with a different frame rate, or time remapping is applied to the outer composition. This value will be 0 during PF_Cmd_SEQUENCE_SETUP if it is not constant for all frames. It will be set correctly during PF_Cmd_FRAME_SETUP and PF_Cmd_FRAME_SETDOWN selectors. WARNING: This can be zero, so check it before you divide. |
| total_time | Duration of the layer. If the layer is time-stretched longer than 100%, the value will be adjusted accordingly; but if the layer is time-stretched shorter, the value will not be affected. If time remapping is enabled, this value will be the duration of the composition. This value can be converted to seconds by dividing by time_scale. |
| local_time_step | Time difference between frames in the layer. Affected by any time stretch applied to a layer. Can be negative if the layer is time-reversed. Unlike time_step, this value is constant from one frame to the next. This value can be converted to seconds by dividing by time_scale. For a step value that is constant over the entire frame range of the layer, use local_time_step, which is based on the composition’s framerate and layer stretch. |
| time_scale | The units per second that current_time, time_step, local_time_step and total_time are in. If time_scale is 30, then the units of current_time, time_step, local_time_step and total_time are in 30ths of a second. The time_step might then be 3, indicating that the sequence is actually being rendered at 10 frames per second. total_time might be 105, indicating that the sequence is 3.5 seconds long. |
| field | Valid only if PF_OutFlag_PIX_INDEPENDENT was set during PF_Cmd_GLOBAL_SETUP. Check this field to see if you can process just the upper or lower field.  |
| shutter_angle | Motion blur shutter angle. Values range from 0 to 1, which represents 360 degrees. Will be zero unless motion blur is enabled and checked for the target layer. shutter_angle == 180 means the time interval between current_time and current_time + 1/2 time_step. Valid only if PF_OutFlag_I_USE_SHUTTER_ANGLE was set during PF_Cmd_GLOBAL_SETUP. See the section on Motion Blur for details on how to implement motion blur in your effect. |
| width,height| Dimensions of the source layer, which are not necessarily the same as the width and height fields in the input image parameter. Buffer resizing effects can cause this difference. Not affected by downsampling.  |
| extent_hint | The intersection of the visible portions of the input and output layers; encloses the composition rectangle transformed into layer coordinates. Iterating over only this rectangle of pixels can speed your effect dramatically. See notes later in this chapter regarding proper usage. |
| output_origin_x ,output_origin_y | The origin of the output buffer in the input buffer. Non-zero only when the effect changes the origin. |
| downsample_x,downsample_y | Point control parameters and layer parameter dimensions are automatically adjusted to compensate for a user telling After Effects to render only every nth pixel. Effects need the downsampling factors to interpret scalar parameters representing pixel distances in the image (like sliders). For example, a blur of 4 pixels should be interpreted as a blur of 2 pixels if the downsample factor is 1/2 in each direction (downsample factors are represented as ratios.) Valid only during  PF_Cmd_SEQUENCE_SETUP, PF_Cmd_SEQUENCE_RESETUP, PF_Cmd_FRAME_SETUP and PF_Cmd_FRAME_RENDER. |
| pixel_aspect_ratio| Pixel aspect ratio (width over height). |
| in_flags | Unused.  |
| global_data,sequence_data,frame_data | Data stored by your plug-in during other selectors. Locked and unlocked by After Effects before and after calling the plug-in. |
| start_sampL | Starting sample number, relative to the start of the audio layer. |
| dur_sampL | Duration of audio, expressed as the number of samples. Audio-specific. |
| total_sampL |  Samples in the audio layer; equivalent to total_time expressed in samples.  |
| src_snd | PF_SoundWorld describing the input sound. Audio-specific. |
| pica_basicP | Pointer to the PICA Basic suite, used to acquire other suites.  |
| pre_effect_source_origin_x,pre_effect_source_origin_y | Origin of the source image in the input buffer. Valid only when sent with a frame selector. Non-zero only if one or more effects that preceded this effect on the same layer resized the output buffer and moved the origin. Check for both the resize and the new origin to determine output area. This is useful for effects which have implicit spatial operations (other than point controls), like flipping a file around an image’s center. NOTE: Checked-out point parameters are adjusted for the pre-effect origin at the current time, not the time being checked out. |
| shutter_phase | Offset from frame time to shutter open time as a percentage of a frame duration.  |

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
| my_version | Set this flag (using the PF_VERSION macro) to the version of your plug-in code. After Effects uses this data to decide which of duplicate effects to load. |
| name | Unused. |
| global_data | Handle which will be returned to you in PF_InData with every call. Use After Effects’ memory allocation functions. |
| num_params | After Effects checks this field against the number of calls made to PF_ADD_PARAM, as well as the implicit input layer. |
| sequence_data | Allocatable upon receiving PF_Cmd_SEQUENCE_SETUP, this handle will be passed back to you in PF_InData during all subsequent calls. |
| flat_sdata_size |  Unused (After Effects knows the size, because you used its allocation functions to get the memory in the first place). |
| frame_data |  Handle you (might have) allocated during PF_Cmd_FRAME_SETUP. This is never written to disk; it was used to pass information from your PF_Cmd_FRAME_SETUP response to your PF_Cmd_RENDER or PF_Cmd_FRAME_SETDOWN (which you must do if you resize the output buffer). Otherwise, this memory is rarely used. |
| width, height, origin |  Set during PF_Cmd_FRAME_SETUP if the output image size differs from the input. width and height are the size of the output buffer, and origin is the point the input should map to in the output. To create a 5- pixel drop shadow up and left, set origin to (5, 5). |
| out_flags  | Send messages to After Effects. OR together multiple values. |
| return_msg |  After Effects displays any C string you put here (checked and cleared after every command selector). |
| start_sampL,dur_sampL,dest_snd | Used only for audio commands |
| out_flags2  | Send messages to After Effects. OR together multiple values.|  

这些标志将能力和状态信息传达给After Effects。 在以前的版本中，它们也被用来发送基本消息，例如 刷新UI，发送错误消息。这些功能已经被功能套件取代，所有新的消息功能都将以这种格式出现。 但是，功能标志仍包含在PiPL中。 在更改时更新PiPL和源代码。 在After Effects会话期间，可以更改这些标志中的许多标志。 

### 表7: PF_OUTFLAGS  
| 标志 | 表明 |
| :--------:| :----: |
| PF_OutFlag_KEEP_RESOURCE_OPEN  | The plug-in’s resources must be available during all commands. During PF_Cmd_GLOBAL_SETUP, the plug-in’s resources are always open, but unavailable at all other times (except during PF_Cmd_ABOUT and PF_Cmd_DO_DIALOG), unless this flag has been set. Set if you need access to resources at any time other than during PF_Cmd_GLOBAL_SETUP. NOTE: We recommend the plug-in load and store the necessary resources in global data, rather than keeping the file’s resources open. |
| PF_OutFlag_WIDE_TIME_INPUT |  The effect checks out a parameter at a time other than current_time. If you use a parameter (including layer parameters) from another time, set this flag. Otherwise, After Effects won’t correctly invalidate cached frames used by your effect. Set during PF_Cmd_GLOBAL_SETUP. If you set this flag, we strongly recommend you also set PF_OutFlag2_AUTOMATIC_WIDE_ TIME_INPUT for better performance. |
| PF_OutFlag_NON_PARAM_VARY |  With this flag set, After Effects will not cache output when the effect is applied to a still. Otherwise, After Effects will cache your output to be used to render other frames, if possible. Set this flag if output varies based on something besides a parameter value. If the effect produces changing frames when applied to a still image and all parameters are constant, that's a sure sign that this bit should be set (e.g. Wave Warp). Particle effects, for example, will need this. Set during PF_Cmd_GLOBAL_SETUP. Can be overridden dynamically if needed during PF_Cmd_QUERY_DYNAMIC_FLAGS. Turn this off whenever possible to improve performance.|
| PF_OutFlag_RESERVED6 |  Unused. Formerly PF_OutFlag_SEND_PARAMS_UPDATE. Replaced by PF_OutFlag_REFRESH_UI. |
| PF_OutFlag_SEQUENCE_DATA_NEEDS_FLATTENING | Both After Effects and Premiere Pro assume this flag is set. Flattening is necessary when sequence data contains referencing items (pointers, handles), which must be flattened for storage and unflattened for use. See PF_Cmd_SEQUENCE_RESETUP. |
| PF_OutFlag_I_DO_DIALOG |  Effect displays a dialog in response to PF_Cmd_DO_DIALOG. Set during PF_Cmd_GLOBAL_SETUP, checked during PF_Cmd_SEQUENCE_SETUP. Note: the effect’s response to PF_OutFlag_I_DO_DIALOG is not undoable. You can use arbitrary data with a custom UI, should such changes become necessary. |
| PF_OutFlag_USE_OUTPUT_EXTENT | Effect honors the output extent_rect. Set during PF_Cmd_GLOBAL_SETUP. See details at the end of the chapter for proper usage. Note: Obsolete for SmartFX.|
| PF_OutFlag_SEND_DO_DIALOG | Effect must show dialog to function (added for compatibility with Photoshop plug-ins). After Effects sends PF_Cmd_DO_DIALOG after PF_Cmd_SEQUENCE_SETUP. Set during PF_Cmd_SEQUENCE_RESETUP, not during PF_Cmd_GLOBAL_SETUP |
| PF_OutFlag_DISPLAY_ERROR_MESSAGE |  Display the contents of return_msg in an error dialog. Whenever return_msg is non-NULL, After Effects displays the contents in a dialog, which will be an error dialog if this flag is set. Set after any command, and can be used during debugging. This is also a good way to implement nag messages for tryout versions. |
| PF_OutFlag_I_EXPAND_BUFFER |  Effect expands the output buffer. Set during PF_Cmd_GLOBAL_SETUP. Set this flag and PF_OutFlag_USE_OUTPUT_EXTENT to use the intersection of the output extent_rect and your new buffer size during PF_Cmd_FRAME_SETUP. Use pre_effect_source_origin fields to detect other transformations. Note: Only set this flag if you need to; it drastically reduces caching efficiency. Note: Obsolete for SmartFX. |
| PF_OutFlag_PIX_INDEPENDENT | A given pixel is independent of the pixels around it. Set during PF_Cmd_GLOBAL_SETUP or PF_Cmd_QUERY_DYNAMIC_FLAGS. As an example, color correction effects are typically pixel independent, distortions are not. NOTE: If your effect doesn’t use the color values of one pixel to affect those of adjacent pixels, set this outflag! It can provide dramatic performance improvements. |
| PF_OutFlag_I_WRITE_INPUT_BUFFER |  The effect writes into the input buffer. This is of limited use; while saving an allocation, it invalidates some pipeline caching. Set during PF_Cmd_GLOBAL_SETUP.|
| PF_OutFlag_I_SHRINK_BUFFER  | The effect shrinks its buffer based on the extent_rect in order to be more memory efficient. Set during PF_Cmd_GLOBAL_SETUP whenever possible. Note: Obsolete for SmartFX. |
| PF_OutFlag_WORKS_IN_PLACE,PF_OutFlag_SQUARE_PIX_ONLY  | Unused. |
|  PF_OutFlag_CUSTOM_UI | The effect has a custom user interface and requires PF_Cmd_EVENT messages. Set during PF_Cmd_GLOBAL_SETUP.|
| PF_OutFlag_RESERVED5 |  Unused. |
| PF_OutFlag_REFRESH_UI | Refresh the entire effect controls, composition, and layer windows. Set during PF_Cmd_EVENT, PF_Cmd_RENDER, and PF_Cmd_DO_DIALOG. If refreshing custom UI during PF_Cmd_EVENT, we recommend using the new redraw mechanism with finer granularity. |
| PF_OutFlag_NOP_RENDER | Set this flag during PF_Cmd_FRAME_SETUP to invalidate the current render.  |
| PF_OutFlag_I_USE_SHUTTER_ANGLE  | Indicates rendered images depend upon the value of shutter_angle. |
| PF_OutFlag_I_USE_AUDIO | Effect’s parameters depend on audio data, obtained using PF_CHECKOUT_LAYER_AUDIO. |
| PF_OutFlag_I_AM_OBSOLETE | Effect is available for use when working with an old project in which it was originally applied, but doesn’t appear in the effect menu.  |
| PF_OutFlag_FORCE_RERENDER | Effect made a change that requires a re-render. PF_ChangeFlag_CHANGED_VALUE also forces a re-render. |
| PF_OutFlag_PiPL_OVERRIDES_OUTDATA_OUTFLAGS | After Effects will use PiPL outflags, and ignore those set during PF_Cmd_GLOBAL_SETUP.  |
| PF_OutFlag_I_HAVE_EXTERNAL_DEPENDENCIES| Effect depends on an external file (or external font). If set, After Effects sends PF_Cmd_GET_EXTERNAL_DEPENDENCIES. |
| PF_OutFlag_DEEP_COLOR_AWARE | The effect handles 16-bpc color. |
| PF_OutFlag_SEND_UPDATE_PARAMS_UI | Set this flag during PF_Cmd_GLOBAL_SETUP to receive PF_Cmd_UPDATE_PARAMS_UI.  |
| PF_OutFlag_AUDIO_FLOAT_ONLY |  Effect requires audio data in PF_SIGNED_FLOAT format. After Effects will perform any required format conversion. You must also set either PF_OutFlag_AUDIO_EFFECT_TOO or PF_OutFlag_AUDIO_EFFECT_ONLY. |
| PF_OutFlag_AUDIO_IIR |  Set during PF_Cmd_GLOBAL_SETUP if the (audio) effect is an Infinite Impulse Response filter. This is true if output at a given time depends on output from previous times. When an IIR filter receives PF_Cmd_AUDIO_RENDER, the input audio time span is the same as the output audio time span (when they intersect with the output time span requested in PF_Cmd_AUDIO_SETUP). In response to PF_Cmd_AUDIO_SETUP, the filter can request audio from earlier times (as for delay effects). The filter can access parameters from that earlier time, and should cache them (along with interim audio) in sequence data. If the audio generated does not correspond to the requested output audio’s time, the output audio duration should be set to zero. The filter can update its delay line using the parameters and the input audio. Having cached its delay line, request more input audio during PF_Cmd_AUDIO_SETUP based on the last cached delay line. Use PF_HasParamChanged to determine whether or not your cache is valid. |
| PF_OutFlag_I_SYNTHESIZE_AUDIO | Set during PF_Cmd_GLOBAL_SETUP time if the effect generates audio, even when passed silence. You must also set either PF_OutFlag_AUDIO_EFFECT_TOO or PF_OutFlag_AUDIO_EFFECT_ONLY. |
| PF_OutFlag_AUDIO_EFFECT_TOO | Set during PF_Cmd_GLOBAL_SETUP if the effect alters audio.  |
| PF_OutFlag_AUDIO_EFFECT_ONLY  | Set during PF_Cmd_GLOBAL_SETUP if the effect alters only audio output. |

### PF_OUTFLAGS2
  我们在After Effects 5.0中添加了第二套outflags; 部分是为了未来扩展的空间，另一部分是为了打破现有标志再利用的坏习惯。 与PF_OutFlags一样，在After Effects会话期间，可以更改这些标志中的很多标志。 当你做出改变时，不要忘记更新PiPL和你的源代码。

### 表8: PF_OUTFLAGS2

| 标志 | 表明 |
| :--------:| :----: |
| PF_OutFlag2_NONE | Nothing. |
| PF_OutFlag2_SUPPORTS_QUERY_DYNAMIC_FLAGS | The effect responds to PF_Cmd_QUERY_DYNAMIC_FLAGS. Must be set in the PiPL and during PF_Cmd_GLOBAL_SETUP. |
| PF_OutFlag2_I_USE_3D_CAMERA |  The effect accesses 3D camera information. |
| PF_OutFlag2_I_USE_3D_LIGHTS | The effect accesses 3D lighting information. |
| PF_OutFlag2_PARAM_GROUP_START_COLLAPSED_FLAG | This flag in itself doesn’t control the state of the param group twirlies. The initial collapse state of each individual parameter group is set during PF_Cmd_PARAM_SETUP, by setting the PF_ParamFlag_START_COLLAPSED flag in PF_ParamFlags. But those individual settings will not be honored unless the effect sets this bit. Otherwise, all parameter groups will be collapsed by default. Remember to set this flag in both the PiPL and here during PF_Cmd_GLOBAL_SETUP. |
| PF_OutFlag2_I_AM_THREADSAFE | Currently this does nothing. If this sounds interesting to you, you may be interested in PF_OutFlag2_PPRO_DO_NOT_CLONE_SEQUENCE_DATA_FOR_RENDER, described below.|
| PF_OutFlag2_CAN_COMBINE_WITH_DESTINATION | Originally added for Premiere usage, but no longer used. |
|  PF_OutFlag2_DOESNT_NEED_EMPTY_PIXELS | Added for render optimizations; shrinks the input buffer passed to the effect to exclude any empty pixels (where empty means "zero alpha" unless PF_OutFlag2_REVEALS_ZERO_ALPHA is set, in which case RGB must be zero as well). Set during PF_Cmd_GLOBAL_SETUP or PF_Cmd_QUERY_DYNAMIC_FLAGS. The origin of the trimmed buffer can be found in in_data>pre_effect_source_origin. Effects with both this flag and PF_OutFlag_I_EXPAND_BUFFER set may get called with a null input buffer if their input is completely empty, and must be able to handle this case without crashing. Note: this flag can cause the size of the output buffer to change. Note: Obsolete for SmartFX. |
| PF_OutFlag2_REVEALS_ZERO_ALPHA |  This is the one flag implementors need to pay most attention to since it represents a change in the default behavior. Set this flag if the effect can take pixels with zero alpha and reveal the RGB data in them (like our Set Channels effect). This tells After Effects not to trim such pixels when determining the input for the effect. This flag can be changed during PF_Cmd_QUERY_DYNAMIC_FLAGS. Note that, while this flag can cause changes to the size of the extent_hint, it will not change the image buffer size. As of 6.0, pixels outside the mask’s bounding box are zeroed. If your effect can reveal such pixels, tell AE not to throw away these RGB values by setting this flag. If your effect does not always reveal such pixels, set this bit dynamically. To see if your effect needs this bit set, apply a mask significantly smaller than the layer to a solid, then apply the effect and set it to its alpha-modifying state. If the rectangular bounding box of the mask becomes visible, this bit needs to be set. |
| PF_OutFlag2_PRESERVES_FULLY_OPAQUE_PIXELS| Preserve those pixels! |
| PF_OutFlag2_SUPPORTS_SMART_RENDER | The effect uses the SmartFX API. |
| PF_OutFlag2_FLOAT_COLOR_AWARE | The effect supports 32-bpc floating point color representation. NOTE: PF_OutFlag2_SUPPORTS_SMART_RENDER must also be set.  |
| PF_OutFlag2_I_USE_COLORSPACE_ENUMERATION| This is for effects which optimized for different color spaces in Premiere Pro. See the Premiere Pro SDK for more details. |
| PF_OutFlag2_I_AM_DEPRECATED | Setting this during PF_Cmd_GLOBAL_SETUP puts the effect in the localized “Obsolete” folder in the Effects panel. Compare to PF_OutFlag_I_AM_OBSOLETE. |
| PF_OutFlag2_PPRO_DO_NOT_CLONE_SEQUENCE_DATA_FOR_RENDER | Supported in Premiere Pro, and not in After Effects. This affects how Premiere Pro drives the plug-in using multithreading. |
| PF_OutFlag2_AUTOMATIC_WIDE_-TIME_INPUT |  Set during PF_Cmd_GLOBAL_SETUP. Requires setting of PF_OutFlag_WIDE_TIME_INPUT (which allows you to support old hosts), but effectively overrides that flag. When set, all parameter checkouts are tracked so over-time dependencies are known by the host, and much more efficient. For example, if you set only the old PF_OutFlag_WIDE_TIME_INPUT, anytime anything changes at any time upstream from your effect, you will be called to re-render. With this flag set, if a given frame 17 has checked out things from times 0-17, AE will know that any changes at frames 18+ will not affect that cached frame. Note that if you use this new flag, you must not cache any time-dependent data in your sequence data (or anywhere else), unless you also validate that cache using PF_GetCurrentState() / PF_AreStatesIdentical() before using the timedependent data. This only works for SmartFX (those that set PF_OutFlag2_SUPPORTS_SMART_RENDER). If you haven't set that, After Effects will silently treat this as PF_OutFlag_WIDE_TIME_INPUT instead. |
| PF_OutFlag2_I_USE_COMP_TIMECODE |  Set during PF_Cmd_GLOBAL_SETUP. This lets AE know it should rerender an effect if the composition start time and/ or drop-frame setting has been modified. |
| PF_OutFlag2_DEPENDS_ON_UNREFERENCED_MASKS | New in CS6. Set this if you are going to look at paths that aren't directly referenced by a path param, e.g. if you are going to draw a stroke on all masks. This is needed so After Effects knows to invalidate your output when a mask is modified that doesn't appear to be referenced by your effect. Set during PF_Cmd_GLOBAL_SETUP or PF_Cmd_QUERY_DYNAMIC_FLAGS. |
| PF_OutFlag2_OUTPUT_IS_WATERMARKED | New in CS6. Set this during PF_Cmd_GLOBAL_SETUP if your output is going to be watermarked in some way that makes it unsuitable for final use, probably because the user is using an unlicensed demo version. It is ok to change this state during the course of app session during PF_Cmd_QUERY_DYNAMIC_FLAGS, if e.g. a floating license status changes. Plug-in authors that actually do have this state changing asynchronously must be careful to have the next render match the last state returned from PF_Cmd_QUERY_DYNAMIC_FLAGS otherwise race conditions could cause incorrect frames to be cached. (This is a non-issue if you only change this in response to DO_DIALOG.) |

## 参数
    参数是随时间变化的值的流; 源图像，滑块，角度，点，颜色，路径以及用户可以操纵的任何任意数据类型。 它们作为PF_ParamDefs的数组传递给插件，尽管数组中的值仅在某些选择器中有效。
    After Effects效果API的最佳方面之一是参数插值和管理。 在29.97 fps帧的四分之一期间快门角度改变多少？ 不是你的问题; 将其留给After Effects。
    使用PF_ADD_PARAM（）在PF_Cmd_PARAMS_SETUP期间描述您的插件参数。 您可能需要（约）38 kajillion的参数，或者您的用户愿意在要求退款之前进行筛选。 做出明智的选择。
    通过在注册PF_ParamDefs和AEFX_CLR_STRUCT（在AE_Macros.h中定义）之前清除PF_ParamDefs来避免无数问题。

### 表9：参数类型
| 参数类型 | 参数类型，PF_ParamDefUnion成员，参数值数据类型 | 描述 |
| :--------:| :----: | :----: |
| PF_Param_LAYER | PF_LayerDef ，ld ，A_long | Image and audio layers in the composition. All effects automatically have at least 1 layer parameter, param[0], the layer to which they are applied. When used as effect parameters, these appear as a pull-down menu with which the user selects a layer within the current composition. The pull-down menu contents are generated by After Effects. NOTE: This is a reference to a layer which contains pixels and audio samples, not actual pixels and audio samples.  |
| PF_Param_SLIDER | PF_SliderDef ，sd ，long | No longer used. |
|  PF_Param_FIX_SLIDER | PF_FixedSliderDef， fd， PF_Fixed | Deprecated. For many years, we promoted fixed sliders. We now recommend PF_Param_FLOAT_SLIDERs. The additional precision helps in many situations, and isn’t as expensive as it once was. Plus, we’re just tired of low byte / high byte silliness. FIX_SLIDERs provide higher precision than PF_Param_SLIDER. Specify the UI decimal places independently. Ignore the low word of the PF_Fixed to get integral results. |
| PF_Param_FLOAT_-SLIDER | PF_FloatSliderDef ，fs_d， PF_FPLong |  Sliders represent numerical values. FLOAT_SLIDERs contain values for phase, precision, and curve tolerance for use by audio filters. Specify a minimum and maximum value, and the user can move a slider or types a number to specify the setting. PF_Param_FLOAT_SLIDERs also respond to slider flags discussed in Audio Filters. |
| PF_Param_ANGLE | PF_AngleDef ，ad ，PF_Fixed |  Angles in (fixed point) degrees, accurate to small fractions of a degree. Users can specify multiple revolutions, resulting in values greater than 360. |
| PF_Param_CHECKBOX | PF_CheckBoxDef， bd， PF_Boolean | PF_ParamFlag_CANNOT_INTERP is forced on for all checkboxes. |
| PF_Param_COLOR | PF_ColorDef ，cd ，PF_Pixel |  RGB value (alpha is not used) that the user can choose either with the standard color picker or with an eye dropper tool. For floating point accuracy, use the PF Color Param Suite to retrieve the values. |
| PF_Param_POINT |  PF_PointDef ，td ，PF_Fixed | A two-dimensional point. The point provides x and y values in destination layer space. New in CS5.5, for floating point accuracy, use the PF Point Param Suite to retrieve the values. Dusty history lesson to follow: Prior to API specification version 12.1 (After Effects 4.0), the default value for the point was between 0 and 100 in fixed point with the radix point at bit 16 (i.e. standard fixed point). Specifying (50,50) in fixed point yields the center of the image. The value you are returned for a point control is in absolute pixels with some number of bits of fixed point accuracy. Thus, if you gave (50,50) as the default position and the user applied the effect to a 640 by 480 layer, the default value you would be sent would be (320, 240) in Fixed point. Plug-ins which specify API versions before 12.1 will still get the old behavior. |
|PF_Param_POPUP  | PF_PopupDef ，pd， A_long |  List of choices. Build a string in namesptr containing a list of (read-only) pop-up entries (“Entry1|Entry2|Entry3”). After Effects copies the data and creates a pop-up menu. These entries cannot be modified once the parameter is added. An entry of “(-” will result in a separator being drawn between previous and subsequent entries. |
| PF_Param_ARBITRARY_DATA | PF_ArbitraryDef，arb_d，??? | Custom data type. An arbitrary parameter contains an ID (you can use more than one custom data type in a given effect), a default value (so After Effects knows what your data type should start as), and a handle to your actual parameter. In AE, must specify either PF_PUI_TOPIC/PF_PUI_CONTROL or PF_PUI_NO_ECW. In PPro 8.0 and later, it's okay to set none of those flags, which allows you to see the parameter's keyframe track on the right side of Effect Controls without creating a custom control. |
| PF_Param_PATH |  PF_PathDef，path_d，PF_PathID | Path parameters are references to masks applied to the same layer as the effect. Path parameter data cannot be accessed directly; use PF_PathQuerySuite and PF_PathDataSuite to manage and inquire about paths. PF_PathDef.path_id contains the index of the mask selected by the user. A corresponding AEGP_MaskRefH can be obtained using AEGP_GetLayerMaskByIndex. |
|  PF_Param_GROUP_START，PF_Param_GROUP_END | (none) |  Parameter groups (topics) organize parameters into sets. Each group receives its own twirly and will be indented in the ECP relative to the neighboring parameters or groups. One group can be nested within another. Each twirly can be spun open or closed by the user, or programatically by the effect. The effect may choose to have certain groups initialized with the twirly spun open, and others with the twirly spun closed. |
| PF_Param_BUTTON  |PF_Button，button_d，(no value) | New in CS5.5 to After Effects. A simple push button. Use parameter supervision to detect when the button is pressed. |
| PF_Param_POINT_3D | PF_Point3D，point3d_d，PF_FpLong (3) |  New in CS5.5. Unsupported in Premiere Pro. A three-dimensional point.|

### 滑块范围问题？
    如果您的滑块似乎被禁用但未灰显，请检查valid_min，slider_min，valid_max和slider_max字段。 该参数是PF_Param_FIX_SLIDER吗？ 如果是这样，你是否将你的分钟和最大值转换为合理的固定值？ 如果您使用AE_Macros.h中提供的宏，他们期望收到整数; 通过固定点值不起作用。

### 点参数起源
    After Effects修改任何点参数以考虑原点偏移，由修改输出尺寸的“上游”效果引入。 即使ECP UI指示点参数的值是（0,0），偏移量也已经考虑在内。





  