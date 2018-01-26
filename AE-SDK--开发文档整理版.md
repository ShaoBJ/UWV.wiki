# Chap 2. Effect Basics
本章将提供您需要了解的所有信息，以了解基本效果插件的工作原理。这些细节对每个效果插件都很重要。当你完成这一章的时候，你将准备好有趣的东西；修改像素！

## Entry Point
后效应和效果插件之间的所有通信都是由后效应发起的，所有这些都是由主机（后效应）调用一个入口点函数来实现的。所有的效果插件，入口点函数必须具有以下特征:  
PF_Err main (  
PF_Cmd  cmd,  
PF_InData  *in_data,  
PF_OutData  *out_data,   
PF_ParamDef  *params[],   
PF_LayerDef  *output,  
void  *extra )  
以上的入口点函数的名称是“main”，但它可以是任何被PiPL资源指定的名称。  
在每次调用的入口点函数，后效应更新 PF_InData 和插件的参数数组 PF _ ParamDef [ ]（除注明外）。在从调用插件返回后，后效应检查 PF _ OutData 变化，在适当的时候，用 PF _ LayerDef 效果渲染。

表 3: ENTRY POINT FUNCTION PARAMETERS  

| Argument | Purpose |
| :--------:| :----: |
| cmd  |After Effects sets the command selector to tell the plug-in what to do.| 
| in _ data | Information about the application’s state and the data the plug-in is being told to act upon. Pointers to numerous interface and image manipulation functions are also provided.|
| out _ data | Pass back information to After Effects by setting fields within out_data.|
| params | An array of the plug-in’s parameters at the time provided in in_data>current_time. params[0] is the input image (a PF_EffectWorld) to which the effect should be applied. These values are only valid during certain selectors (this is noted in the selector descriptions). Parameters are discussed at length here.|
|output	|The output image, to be rendered by the effect plug-in and passed back to After Effects. Only valid during certain selectors.|
| extra	|The extra parameter varies with the command sent or (in the case of PF_Cmd_EVENT) the event type. Used primarily for event management and parameter supervision|