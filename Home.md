* Chisel 是一组增强的 LLDB 命令集合，用于辅助调试App。
* 安装：
* brew update
* brew install chisel

* touch ~/.lldbinit
* echo "command script import /usr/local/opt/chisel/libexec/fblldb.py" >> ~/.lldbinit
* 常用指令集：
* pclass       -- 打印出一个对象的继承关系
* pviews\pvc   -- 打印视图或视图控制器层级
* fv\fvc       -- 通过类名搜索当前内存中存在的view和viewController实例

* caflush      -- 重新渲染绘制界面
* flicker      -- 令指定view闪烁一下，以便于查找view的位置
* show\hide    -- 显示隐藏指定的控件
* mask\unmask  -- 为视图添加去除半透明蒙层，方便查看视图尺寸和位置
* border\unborder     -- 为视图添加去除边框，方便查看视图尺寸和位置
* alamborder\alamunborder   -- 开启关闭给存在约束不足的view加上border，方便查找哪些View存在问题
* slowanim\unslowanim     -- 开启关闭慢速动画，用于调试动画过程细节

* bmessage     -- 为指定的方法设置断点
* pdata        -- 打印指定的NSData对象，并可设置encoding转成NSString
* pinternals   -- 打印一个对象的内部结构
* pinvocation  -- 打印方法调用堆栈
* pivar        -- 打印对象成员变量
* pjson        -- 用JSON格式打印指定的NSDictionay或NSArray实例
* pkp          -- 通过-valueForKeyPath:打印key path对应的值
* presponder   -- 打印响应链
* ptv          -- 打印屏幕中显示的tableView，主要是与pcells联合使用
* pcells       -- 打印tableView中当前可见的cell
* taplog       -- 模拟一次设备点击，打印点击到的控件详情
* visualize    -- 使用Mac的预览打开一个 UIImage, CGImageRef, UIView, 或 CALayer
* ......

