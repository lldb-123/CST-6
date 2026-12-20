<div align="center">

# CST-6 · 大学计算机六级考试

**COLLEGE COMPUTER SCIENCE TEST — Band Six —**

第一套　·　130 分钟　·　55 道选择题 + 2 道主观题　·　出题人 lldb

**[下载试题册 PDF](https://raw.githubusercontent.com/lldb-123/CST-6/main/papers/01/CST-6-01.pdf)**　｜　[在线阅读](papers/01/exam.md)　｜　[逐页高清图](papers/01/pages/README.md)

</div>

> 全国大学计算机四、六级考试（CST）<br>
> 程序及问题均只播放一遍。未经监考教师允许，不得使用编译器。

如果考试只给你念一遍二叉树的前序和中序遍历，你能在下一题开始前选出后序遍历吗？

<p align="center">
  <a href="papers/01/pages/CST-6-01.png"><img src="papers/01/pages/CST-6-01.png" width="31%" alt="试题册封面与考生须知"></a>
  <a href="papers/01/pages/CST-6-03.png"><img src="papers/01/pages/CST-6-03.png" width="31%" alt="听力试题，二叉树与带权无向图"></a>
  <a href="papers/01/pages/CST-6-06.png"><img src="papers/01/pages/CST-6-06.png" width="31%" alt="十段 C 语言程序与结果匹配"></a>
</p>

## 开考前请先翻到封底

[PDF 试题册](papers/01/CST-6-01.pdf) 共 10 页，按 A4 长边双面打印，正好 5 张纸。像英语六级一样，**第一部分在封底**。用手机看时，可以直接打开按答题顺序排列的 [Markdown 试题册](papers/01/exam.md)。

| 考试顺序 | 时间 | PDF 页码 | 你要做什么 |
| --- | ---: | ---: | --- |
| 一、程序设计 | 30 分钟 | [10](papers/01/pages/CST-6-10.png) | 用 C 实现 LRU 缓存，统计未命中次数 |
| 二、听力 | 30 分钟 | 2–4 | 听程序、二叉树遍历、带权图、开发组对话和学术会议报告 |
| 三、程序阅读与综合理解 | 40 分钟 | 5–8 | 选词填空，匹配程序输出，阅读滑动窗口与并发评测程序 |
| 四、翻译 | 30 分钟 | [9](papers/01/pages/CST-6-09.png) | 把递归求树高的 C 函数翻译成 x86-64 汇编 |

准备两张白纸当答题卡。第一张写程序设计和听力，听力结束立即收走。第二张写阅读和翻译。**听力目前提供录音稿，暂无音频。** 可以找一位同学担任播音员，考生只看试题册上的选项。

<details>
<summary><b>播音员专用 · 听力录音稿</b></summary>

[打开听力录音稿](papers/01/listening.md)。稿中有试音、角色分配、逐字口播、25 道问题和建议停顿。代码块只供播音员核对，读到循环体也只念一遍。

</details>

<details>
<summary><b>交卷后展开 · 参考答案、解析和计分办法</b></summary>

[查看参考答案与解析](papers/01/answers.md)。含客观题速查表、逐题解析、LRU 参考程序、汇编译文和主观题给分细则。

原始满分为 100 分。总分乘以 7.1 后四舍五入，可折算为本卷的 710 分制娱乐分数。试试看能不能拿到 425 分。

</details>

## 从源码生成试题册

[LaTeX 源文件](papers/01/CST-6-01.tex)可独立编译。原版使用 Windows、TeX Live 和 XeLaTeX，依赖宋体、黑体、楷体、仿宋、微软雅黑、Times New Roman 和 Consolas。进入仓库根目录后执行以下命令，第二次编译用于生成完整的 PDF 书签。

```sh
cd papers/01
xelatex -halt-on-error CST-6-01.tex
xelatex -halt-on-error CST-6-01.tex
```

---

本项目是模仿大学英语六级考试形式创作的非官方娱乐模拟卷。听力中的公司、项目和会议实验数据均为虚构。如有侵权请立即联系。
