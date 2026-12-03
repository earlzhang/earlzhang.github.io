+++
date = '2026-12-03T19:29:25+08:00'
draft = false
title = '如何让 Workbuddy、千问办公支持通用 Skill'
description = "千问办公不认通用的技能目录，只加载自己注册表里的 skill。让 Agent 把自建、常改的技能软链接进去，多个 Agent 就能共用同一份，改一处即同步，不必反复复制。"
tags = ["AI工具", "智能体", "效率工具"]
+++

Workbuddy 、千问办公等，无疑是目前国人最常用的 Agent 软件。

在易用性上，这类软件都做了加强，类似下图的专家、技能、连接器市场，都是**标配**，不需要自行寻找，从市场中就搜寻符合自己需要的就好。

<img src="https://earlmind.oss-cn-shanghai.aliyuncs.com/blog/20261203_192926_446_7ffa5e69_1796295600306000_75F56D21-E923-4E32-870C-94645AB405B7.png?x-oss-process=image/resize,w_1200/format,webp/quality,q_80" alt="1796295600306000_75F56D21-E923-4E32-870C-94645AB405B7" style="width:50%" />

对第一次接触这类工具的用户，这是很好的体验。

但你若此前用过各类标准的 Agent，尤其是那些遵循通用 Agent 目录规范的，就会遇到一个小问题——Workbuddy、千问办公无法自动导入这些 skill。

是的，根据通用规范，比如在 macOS 下，skill 会被安装在`.agents/skills`目录下，但并不会自动识别。

如何破局？

很简单的引导式操作。

比如千问办公，我问它，问的是 0.1x 的标准模型：

> 你能使用  .agent 中的skill 吗

千问办公是知道我在问什么的，它回答：

> 我的 Skill 工具只会加载注册在 ~/.qwenworkcn/skills/ 下的技能（以及插件技能）。你的 .agents/skills 是另一套运行时约定，不在这个注册表里，所以我看到的可用技能清单里没有它们：

然后它还会给出两种方案，一种是手动指定，另一种是把目录复制到 `~/.qwenworkcn/skills/`

如果你只需要一次性导入未来这个 skill，在其他 Agent 中不再做修改，那么后一种方法是可行的。但因为我的 skill 往往是基于自己的工作需求不断积累不断迭代，一旦是单纯的复制，那么另外一个 Agent 迭代之后，这里就需要重新复制，麻烦得很。

Workbuddy 下问 Deepseek V4.1 Flash，也是类似的回答，不过他给的答案中，包含了我想要的方式——“<u>软链接</u>”。

![1796296075243000_738EB94D-A52D-4F66-BAEC-9459DCD4C25F](https://earlmind.oss-cn-shanghai.aliyuncs.com/blog/20261203_192926_948_023a3b9f_tmp7lwj1uqv.png?x-oss-process=image/resize,w_1200/format,webp/quality,q_80)

软链接，是个电脑术语，简单说，软链接就是个快捷方式。原文件不动，只在另一个地方放一个小文件，里面记录原文件在哪。打开它等于打开原文件，改的是同一份内容。删掉快捷方式，原文件不受影响。

这种方式就意味着你把 skill 放在`.agents/skills`这个标准目录下面，然后再通过软链接放置在 workbuddy 和千问办公对应自有的 skill 目录下。未来无论你是用 workbuddy、千问办公还是其他支持标准 Agent 目录的软件去修改，彼此之间都能共享。

所以这时候你就可以对 Workbuddy 或者千问办公之类说：

> 你可以将 XXX、XXX、XXX 这几个 skill 软链接到你的技能目录吗

请注意，很多的 skill 如果是通用版的就不建议去做软链接，适合软链接的应该是你自己创建而且要高频更新的那种。

此外，我上面演示的目录都是 macOS 下的， Windows 下的目录会显示得不一样，但一样可以通过软链接的方式，具体的命令行就让 Agent 帮你操作就好。


