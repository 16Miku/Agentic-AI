



# [Reflection to improve outputs of a task 反思以改进任务输出](https://learn.deeplearning.ai/courses/agentic-ai/lesson/shknq1/reflection-to-improve-outputs-of-a-task)


## 人类的反思

![alt text](images/Snipaste_2025-10-22_21-40-15.png)

写邮件，先输入prompt用LLM输出email-v1，再用新的prompt让LLM对email-v1进行反思和修改，输出优化后的email-v2。这种模式可以复制到别的过程中。


## Agentic AI的反思


![alt text](images/Snipaste_2025-10-22_21-40-32.png)



类比：
用直接生成模型model1生成code-v1，再用推理模型model2对code-v1检查bugs和进行优化改进，输出优化后的code-v2。





## 带有外界反馈的 Agentic AI 反思


![alt text](images/Snipaste_2025-10-22_21-40-47.png)

用直接生成模型model1生成code-v1，执行code-v1,得到输出结果outputs或报错信息errors，再用推理模型model2读取code-v1和outputs/errors，进行优化改进，输出优化后的code-v2。


## 总结

**Reflection不是总能保证LLM的100%正确，但是通常可以提高性能。需要记住的设计思路是，当你可以将新的外部信息和反馈摄入到Reflection过程中时，Reflection会更有力。**



# [Why not just direct generation? 为什么不直接生成呢？](https://learn.deeplearning.ai/courses/agentic-ai/lesson/uz37v2/why-not-just-direct-generation?)






## Direct Generation



![alt text](images/Snipaste_2025-10-22_23-18-30.png)

示例
- 直接让LLM生成一篇关于黑洞的文章。
- 直接让LLM生成一个计算年度复利的python函数。



## Zero,one,and few-shot prompting

![alt text](images/Snipaste_2025-10-22_23-18-40.png)


- zero-shot prompting：在提示词中不包含任何期望的输入输出示例（零样本提示）

- one-shot Prompting：在提示词中包含一对期望的输入输出示例

- two-shot Prompting：在提示词中包含两对期望的输入输出示例

- few-shot Prompting：在提示词中包含多对期望的输入输出示例



## Reflection has been tested


![alt text](images/Snipaste_2025-10-22_23-18-52.png)




多项研究表明，Reflection在各种任务上可以提高direct generation的性能。同一个模型的相邻条形图对比，浅色条形图表示零样本提示，深色条形图表示使用了Reflection。从图中可以看出，使用Reflection后，效果更好。





## Tasks where reflection works better

![alt text](images/Snipaste_2025-10-23_00-41-03.png)


1. 示例1
生成结构化数据，比如HTML表格时，输出可能出现格式错误。所以需要验证HTML代码是否正确的反思提示词。这在HTML代码较为复杂时会比较有用，比如大量嵌套的json数据结构。

2. 示例2
生成复杂指令时，比如如何泡一杯完美的茶，LLM可能缺少步骤，此时需要用到反思来检查一系列指令步骤的一致性和完整性，来判断有无错误。



3. 示例3
用LLM生成域名。可能出现生成的域名无意义或发音困难的问题。所以用反思提示词来再次检查域名是否有任何有问题的内涵或有问题的意义，或者域名是否难以发音。




## Tips for writing reflection prpmpts


![alt text](images/Snipaste_2025-10-23_00-41-17.png)




反思提示词技巧：
1. 明确指出你希望LLM审查或反思LLM输出的初版草稿。
2. 明确制定一套清晰的评判标准，可以更好地引导LLM对你最关心的标准进行反思和评估。
3. 多阅读别人的优秀提示词可以学到很多。比如从一些开源软件中学习提示词。






# 







