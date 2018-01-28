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
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |
| 选择器 | 响应 |




  