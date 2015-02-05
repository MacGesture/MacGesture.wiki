# handle.lua

`handle.lua`是用于定制和扩充`MacGesture`的手势功能的`lua`脚本，0.2版本预置的配置文件如下
```lua
handle_table = {
    ["UR"] = function(gesture_str)  -- Right tab
        LibHandle.keyWithFlags(kVK_ANSI_RightBracket, xor(kCGEventFlagMaskShift,kCGEventFlagMaskCommand))
    end,
    ["UL"] = function(gesture_str)  -- Left tab
        LibHandle.keyWithFlags(kVK_ANSI_LeftBracket, xor(kCGEventFlagMaskShift,kCGEventFlagMaskCommand))
    end,
    ["DL"] = function(gesture_str)  -- Toggle maxize
        LibHandle.keyWithFlags(kVK_ANSI_F, xor(kCGEventFlagMaskCommand,kCGEventFlagMaskControl))
    end,
    ["DR"] = function(gesture_str)  -- Close tab
        LibHandle.keyWithFlags(kVK_ANSI_W, kCGEventFlagMaskCommand)
    end,
    ["R"] = function (gesture_str)  -- Go Forward
        LibHandle.keyWithFlags(kVK_RightArrow, kCGEventFlagMaskCommand)
    end,
    ["L"] = function (gesture_str)  -- Go Back
        LibHandle.keyWithFlags(kVK_LeftArrow, kCGEventFlagMaskCommand)
    end
}
function handleGesture(gesture_str)
    if handle_table[gesture_str] ~= nil then
        handle_table[gesture_str](gesture_str)
        return true
    end
    return false
end
```

在一个手势完成时，`handleGesture`将被调用，`gesture_str`为捕捉到的手势，例如`UR`代表`UP-RIGHT`（上-右），返回`true`表示手势被识别，返回`false`表示这不是一个手势。

`LibHandle`是预置的一个由`objective-c`写的动态链接库，可以从`lua`中调用，目前为止只有`keyWithFlags`一个函数，用于发送一个组合键，按键来自`Cocoa`的`CGKeyCode`和`CGEventFlags`类型，列表可以在[utils.lua](https://github.com/CodeFalling/MacGesture/blob/develop/LibHandle/LibHandle/utils.lua)中找到。

**例** 发送`command+shift+[`使用代码

```lua
LibHandle.keyWithFlags(kVK_ANSI_LeftBracket, xor(kCGEventFlagMaskShift,kCGEventFlagMaskCommand))
```

其中的`xor`是一个在`utils.lua`中实现的函数，用于异或运算。

需要更多功能欢迎提[Issue](https://github.com/CodeFalling/MacGesture/issues)或者发PR
