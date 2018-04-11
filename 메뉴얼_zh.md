## 目录
* [聊天机器人](#聊天机器人)
	* [制作](#制作)
	* [信息修改](#信息修改)
	* [复制](#复制)
	* [分享](#分享)
	* [删除](#删除)
* [对话场景](#对话场景)
	* [开发](#开发)
		* [卡片](#卡片)
		* [用户输入](#用户输入)
		* [回答前执行的函数](#回答前执行的函数)
		* [聊天机器人回答](#聊天机器人回答)
		* [快捷键](#快捷键)
	* [管理](#管理)
* [对话集](#对话集)
	* [开发](#开发)
		* [基本对话集](#基本对话集)
		* [添加对话集](#添加对话集)
	* [管理](#管理)
* [频道](#频道)
	* [Kakao Talk](#KakaoTalk)
	* [Facebook](#Facebook)
	* [Naver Talk Talk](#NaverTalkTalk)
	* [Line](#Line)
	* [微信](#微信)
* [运营](#运营)
	* [用户](#用户)
	* [对话](#对话)
* [分析](#分析)
	* [用户](#用户)
	* [时域](#时域)
	* [用户输入 \- 对话集](#用户输入-\--对话集)
	* [用户输入 \- 对话场景](#用户输入-\--对话场景)
	* [用户输入 \- 意图](#用户输入-\--意图)
	* [对话量](#对话量)
	* [对话量 \- 对话集](#对话量-\--对话集)
	* [对话量 \- 对话场景](#对话量-\--对话场景)
	* [对话路径](#对话路径)
	* [失败对话](#失败对话)
* [测试](#测试)
	* [对话窗口](#对话窗口)
	* [实时对话分析](#实时对话分析)

## 聊天机器人
您可以在聊天机器人管理页面对聊天机器人进行创建，编辑和删除。

### 制作

您可以按照以下步骤来创建聊天机器人。

1. 如果您还没有到“聊天机器人管理”页面，请打开Playchat后单击主页上的‘免费开始’按钮。    
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/1.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/1.png" title="클릭"/></a>    
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/2.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/2.png" title="클릭"/></a>     
2. 在"聊天机器人管理"页面点击创建新机器人按钮。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/3.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/3.png" title="클릭"/></a>  
3. 请选择空白机器人，功能指南机器人，业种别机器人中的一种来创建聊天机器人。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/4.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/4.png" title="클릭"/></a>  
4. 在“创建聊天机器人”页面中输入名称，说明，头像，语言来创建新的聊天机器人。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/5.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/5.png" title="클릭"/></a>  
    - 名称 : 不可与Playchat中的其他聊天机器人名重复的唯一名称，可用来识别聊天机器人，是其他人可以看到的部分。字数限制在30字以内。
    - 说明 : 填写聊天机器人的简要说明。字数限制在100字以内。
    - 头像 : 上传聊天机器人的头像。是向Playchat的其他用户展示的头像。
    - 语言 : 请从英语，中文，韩语中选择聊天机器人的语言环境。

生成的聊天机器人后会以卡片的形式出现在聊天机器人管理画面。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/6.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/6.png" title="클릭"/></a>  
>注意事项
>* 分类 - 可以从空白机器人，功能指南机器人，业种别机器人等三种机器人中选择一种来创建聊天机器人。
>   * 空白机器人
空白机器人是只有开始卡片的白纸状态聊天机器人。
>   * 功能指南机器人
功能指南机器人是用来简单说明在制作聊天机器人时，可以使用并会用到的功能（实体，意图等）。 您可以参考“制作聊天机器人”指南来使用。
>   * 样品聊天机器人
样品聊天机器人是为了让制作具有不同业务功能的聊天机器人变得简单，而针对不同业务创建了具有这个业务所需要的功能的聊天机器人。想制作聊天机器人，但是又不知道该怎么开始时可以通过修改已经制作好的样品聊天机器人的方式来创建新的聊天机器人。
>* 个数限制 - 在Playchat上能无限次的制作聊天机器人，所以快来多多创建您的聊天机器人吧。

### 信息修改
您如果想修改聊天机器人的姓名，说明，头像，语言等信息可以点击您想修改的聊天机器人卡片的右上角的按钮，然后在下拉菜单中点击选择修改。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/7.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/7.png" title="클릭"/></a>  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/8.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/8.png" title="클릭"/></a>  
1. 基本信息<br>
可以修改聊天机器人的姓名，说明，头像，语言等信息。

2. 选择<br>
* 是否使用聊天机器人
默认值为true，如果设置为false的话，聊天机器人将变得没有应答。
* 是否使用自动修改错别字
默认值为false，如果设置为true的话，聊天机器人将自动修改用户输入的错别字。例如，用户输入了'你哈'，聊天机器人将自动将其修改为'你好'。
3. 分享<br>
添加分享当前聊天机器人的会员。

### 分享
您可以通过聊天机器人卡片右上角的下拉菜单中的分享按钮将聊天机器人分享给他人。
*	想要分享聊天机器人的话，可以通过添加会员（已经在playchat上注册过的用户）的邮箱地址或者用户的姓名来进行分享。
*	可以设置是只读权限，还是可读/可修改模式。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/9.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/9.png" title="클릭"/></a>  
### 复制
您可以通过聊天机器人卡片右上角的下拉菜单中的复制按钮对聊天机器人进行克隆。
* 对聊天机器人进行复制时，包含聊天聊天机器人的实体，意图和回答前执行的函数一并被复制过去。

### 删除
您可以通过聊天机器人卡片右上角的下拉菜单中的删除按钮将当前聊天机器人删除。
*	请注意删除了的聊天机器人是不可以反悔的。    

## 对话场景
对话场景是一个树形场景图，是用户可以用来轻松开发聊天机器人的编辑工具。由对话场景，函数功能实现区的两个标签组成。可以通过点击页面左侧菜单中的"开发" -> "对话场景"来使用对话场景。

### 开发
#### 卡片
在对话场景页面您可以看到对话场景是由长方形的盒子连接而成，这个长方形的盒子被称为**卡片**。一个**卡片**由基本的卡片名称，用户输入，聊天机器人回答组成。如果您双击卡片的话，页面右侧将出现卡片的修改窗口。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/10.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/10.png" title="클릭"/></a>  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/11.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/11.png" title="클릭"/></a>  

 1. 卡片名称<br>
**卡片名称**指的是这个卡片的名字，不能与其他卡片名称重复，因为它用来识别卡片。卡片名称主要用在对话流动控制的控制功能上。

 2. 用户输入<br>
**用户输入**是指在执行当前卡片时需要的条件信息（预想的聊天机器人用户的输入）。例如**用户输入**是“您好”，当聊天机器人用户输入“您好”的瞬间，就会执行当前的卡片。即，聊天机器人会进行相应的回答。  

3. 聊天机器人回答<br>
**聊天机器人回答**是指在执行当前卡片时需要的条件信息（预想的聊天机器人用户的输入）。例如**用户输入**是“您好”，当聊天机器人用户输入“您好”的瞬间，就会执行当前的卡片。即，聊天机器人会进行相应的回答。

4. 父母卡片和子女卡片，以及兄弟卡片<br>
**父母卡片**和**子女卡片**是被用来表示直接连接在一起的卡片之间关系的用语。一张卡片可以有一张父母卡片和多张子女卡片。例如，开始卡片右边直接连接的所有卡片都是开始卡片的子女卡片，他们的父母卡片都是开始卡片。同时，拥有同一张父母卡片的卡片之间被互相称为兄弟卡片。基本上卡片之间遵循家族谱的名称。

5. 深度<br>
**深度**代表着卡片的世代。如对于开始卡片的世代，即深度是0，而开始卡片的子女卡片们的深度都是1。子女卡片比父母卡片的深度会增加1。

6. 光标<br>
 **光标**是用来标示聊天机器人等待用户输入时的当前卡片（或者最后执行到的卡片）的用语。例如开始卡片执行后，等待用户输入时，光标就在开始卡片上。
	* 当有用户输入时，光标就会移动。
	* 光标的移动可以被看做对话流动。
	* 对话流动（光标的移动）普通是从父母卡片像子女卡片移动。但是使用聊天机器人回答中的对话流动控制控制时，就可以实现直接跳到其他的对话。
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/12.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/12.png" title="클릭"/></a>  

7. 搜索，匹配和执行<br>
* **搜索**是查找聊天机器人用户输入的值和当前卡片的子女卡片的"用户输入"是否一致的行为。例如聊天机器人用户输入了"您好"时，查找"用户输入"是"您好"的子女卡片被称为**搜索**。
	* 搜索是按照顺序进行的，从最上面的子女卡片开始往下进行搜索。换句话说，是从第一个子女卡片的聊天机器人用户输入值开始进行匹配，不匹配时就开始判断第二个子女卡片是否匹配。因此请记住对于有着相同**用户输入**的子女卡片，会最先匹配靠上面的卡片。
	* 搜索时共同卡片比一般卡片更先进行匹配。光标的位置对其没有任何影响，先搜索共同卡片然后再搜索一般卡片。
* **匹配**是找到符合聊天机器人用户输入值的子女卡片。例如聊天机器人用户输入"您好"时，找到了"用户输入"是"您好"的子女卡片时被称为**匹配成功**。
* **执行**是聊天机器人用户的输入值和特定的卡片的用户输入匹配成功，然后聊天机器人进行回答。例如聊天机器人用户输入"您好"时，匹配成功的"用户输入"是"您好"的卡片会回答"聊天机器人回答"，这个卡片就被**执行成功**了。
	*	执行这了这个匹配的卡片后，光标会移动到这个卡片然后开始继续等待用户输入。
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/13.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/13.png" title="클릭"/></a>  

8. 对话流动<br>  
**对话流动**表示"聊天机器人用户输入" -> "搜索" -> "执行"的整个过程。

> 聊天机器人用户输入 -> 搜索(和子女卡片是否匹配) -> 执行(聊天机器人回答和光标移动) -> 聊天机器人用户输入-> ....

* 聊天机器人用户输入
* 搜索 - 搜索聊天机器人用户输入值和哪个子女卡片的用户输入一致。
* 执行 - 聊天机器人用户输入值和子女卡片的**用户输入**匹配时执行当前子女卡片后光标移动到当前卡片。当聊天机器人回答了聊天机器人回答后，就开始等待用户的输入。
(如果聊天机器人用户输入值和所有的子女卡片的**用户输入**都不匹配的话聊天机器人会回复'不好意思，我不是很理解您在说什么'，然后光标会移动到开始卡片处。这是因为聊天机器人用户输入值和子女卡片都不匹配。)

9. 共同卡片<br>
	**共同卡片**比所有卡片都先进行搜索。场景对话画面可以通过按共同卡片按钮看到共同卡片。例如，开始卡片和返回卡片不影响光标的位置，在对聊天机器人用户输入进行搜索时排在最优先的位置。
* 开始卡片
是用户最开始和聊天机器人开始对话时执行的卡片，是进行对话场景时回到初始画面时执行的卡片。
* 返回卡片
是当用户输入'返回'时，能回到前面已经执行过的上一个对话的卡片。是聊天机器人回答的控制对话流动中的'返回移动'以共同卡片的形式创建的卡片。
* 上一页卡片
在对话场景图中想移动到光标现在所在的卡片的父母卡片时输入'上一页'时即可。这个卡片是聊天机器人回答的控制对话流动中的'返回上一层对话的父母卡片'以共同卡片的形式创建的卡片。
* 没有回答卡片
当和用户输入没有匹配的卡片时会执行的卡片。聊天机器人会回答"对不起，我不是很理解您的意思。"。

10. 菜单<br>
卡片的右上方有一个编辑卡片的菜单按钮。
* 创建子女卡片
当前卡片作为父母卡片可以生成子女卡片，生成的子女卡片会在所有子女卡片的最下方。另外，点击卡片右侧的增加按钮后也会生成子女卡片。
* 向上移动和向下移动
兄弟卡片之间可以改变顺序。
* 剪切
删除当前卡片后将其存储到内存中。
* 复制
复制当前卡片存储到内存中。
* 粘贴
内存中存储的卡片以当前卡片的子女卡片生成。
* 克隆
生成和当前卡片作为兄弟卡片并和当前卡片完全相同的卡片。
* 删除
删除当前卡片。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/14.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/14.png" title="클릭"/></a>  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/15.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/15.png" title="클릭"/></a>  


#### 用户输入
1. 用户输入的构成<br>
用户输入的基本模式是关键字。用户输入也可以由关键字，意图，实体，正则表达式，关键字，意图，实体，正则表达式，样式，条件句等多种组合构成。
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/16.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/16.png" title="클릭"/></a>  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/17.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/17.png" title="클릭"/></a>  



* 关键字(Keyword)
	* 用户输入的基本模式是关键字方式。
	* **关键字方式**是在用户输入中保存**关键字**，当聊天机器人用户输入相应内容后执行相应卡片的方式。例如，如果在用户输入中输入的关键字是"夏天 上衣 棉"，用户输入相应的所有关键字(夏天 上衣 棉)时当前卡片才会执行。举其他例子的话当用户输入中输入的关键字是"夏天"，"上衣"，"棉"，用户只要输入其中任何一个关键字(夏天，上衣，棉)就可以执行当前卡片。
	* 关键字方式可能更适用**按钮型聊天机器人**这样比较简单的聊天机器人，而不太适合对话型聊天机器人或者高度化聊天机器人。例如,聊天机器人用户输入"请给我一件棉料的夏天的上衣"的话，当前聊天机器人可能就听不懂了。所以在多种表示方法被处理成同一种意义的情况，请使用**意图**而不是关键字。
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/18.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/18.png" title="클릭"/></a>  

	> 按钮型聊天机器人适用关键字! 对话型聊天机器人适用意图!

* 意图(#Intent)
	* Intent指的是**意图**的意思。
	* "查找上衣"和"搜索上衣"可以说是有着相同的意图，这时，两个句子可以用同一个意图来处理。因此当用户输入中输入意图，**拥有同一个意图的多个句子**就能够被一起处理了。例如，在上面的用户输入中创建一个搜索意图包含两个句子，这两个句子能被同一个意图处理。
	* 您可以通过查看左侧导航栏中的管理->打开意图便可以制作意图。或者是通过在卡片里的用户输入中输入'#'会出现选择意图或者增加新的意图的**输入指南**。
	* 请记住句子和意图之间**不是一对一**的，即，一个句子可以有几个不同的意图。例如，对于"我想要这个外套"的情况，它可以是搜索意图，也可以是购买意图。所以怎样的句子有着怎样的意图会随着对话的逻辑而变化。聊天机器人开发者应该要考虑意图的一贯性。
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image_zh/19.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image_zh/19.png" title="클릭"/></a>  

	> 让我们将多个句子通过一个意图来进行处理吧！
	* 如果在用户输入中将"@上衣"实体和"#搜索"意图写成AND条件时，当输入包含上衣实体又有着搜索意图的句子时，当前卡片就会执行。也就是说，一张卡片可以同时处理"我想找半袖"，"给我找半袖"，"找半袖"等多种表达。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/32.png)

	> 여러 명사를 하나의 엔터티로 처리하자!

* 正则表达式(/RegExr/)
	*	正则表达式指用于表示**具有特定规则的字符串**的格式。
	*	如果您想让用户输入手机号码，要怎么办才好呢？在**用户输入**中输入'010-1234-1234'的话，就只能匹配这样特定的手机号码。这样的话就不能保存所有的手机号码。因此我们需要"特定格式的数字"作为匹配的方法，这个时候就可以使用正则表达式(Regular Expression)来匹配输入值。
	*	和010-1234-1234一样的特定格式的正则表达式保存在用户输入里，当**用户输入相应格式的对话时卡片才会执行**。即，因为用户输入的是/^\d{3}-\d{3,4}-\d{4}$/，当用户输入为这个形式时才会执行这个卡片。
	*	想要在用户输入里输入正则表达式的话先输入'/'就可以。如果您对正则式还不是很熟悉，请参考<a href= "regexr.com">http://regexr.com</a>。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/33.png)

	> 只想匹配手机号，网页地址等特殊格式的输入值时，使用正则表达式即可!

* 样式($Type)
	*	样式是一种用于表达**具有特定规则的字符串**的类型。
	*	样式提供了与读取特定模式的正则表达式相同的功能。例如在用户输入中输入"$"可以看到已经生成的各种样式。其中选择mobile的话只有手机号才能被接受。这种样式具有基本上只接收特定模式的输入值的功能(即，**和正则表达式有着相同的功能**)。
	*	但是由于样式可以在函数功能实现区用代码中进行编写，比起正则表达式能处理更多的情况。例如，比较发送的手机验证号码和聊天机器人用户输入的是否一致，这是正则表达式所不能做的。因为正则表达式只可以收取4位验证号码，但不能确定是否与发送的验证号码一致。因此要在代码中匹配发送的号码和用户输入的值。这时就需要用样式。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/34.png)

* 条件句(IF)
	*	条件句是通过**聊天机器人用户输入值以外的条件值**来执行卡片的功能。
	*	用户输入大多是由关键字, 实体, 意图, 正则表达式, 样式构成，但也存在和用户输入值不相关时，卡片可以执行的情况。例如，用户姓名通过用户输入来收集的情况，使用了特殊值或者是特殊模式来控制输入值的匹配。这些都是不确定的值，因为全世界有各式各样的名字(当然，韩国式的名字有特定的格式是可以使用正则表达式或者样式），因此此时**用户输入值对卡片的执行没有影响**。这时候在用户输入中使用IF是比较好的选择。
	*	想要在用户输入中填写条件句的话先在高级模式下输入if后，再在()中输入条件句即可。**if(条件句)**
	*	条件表达式必须基于代码写入，条件句的结果值为true或者false中的一个。如果将用户输入设置为**if**(**true**)则在对卡片进行搜索时所有的输入值都能与其匹配。
	*	虽然条件句就像if(true)一样可以很简单的使用，但它可以让**函数功能实现区的变量**得到充分的利用。例如，判断是男性用户还是女性用户时可以以是否是女性用户为标准来判断，也可以以if(gender == 'male')的形式来判断。但是像gender这样的变数要提前设定才行(条件式是基于代码的)。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/35.png)


2. 添加/删除用户输入<br>
按+按钮后来增加用户输入，点击垃圾桶按钮后来删除用户输入。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/36.png)

3. 多个用户输入(OR条件)<br>
开始卡片的用户输入中是由3个用户输入(开始, 初始, start)组成。多个用户输入的情况，用户输入了**用户输入值中的任何一个值**时开始卡片都会执行。例如，输入"开始", "初始"或者"start"中的任何一个开始卡片都会执行(快在右侧对话框中试试吧)。

4. 用户输入的AND条件<br>
一个输入有着多个输入值的情况，当**输入所有聊天机器人用户输入值时，这个卡片才会执行**。例如，"开始"，"初始"，"start"是组成一个用户输入时，当聊天机器人用户输入'开始 初始 start'是这个卡片才会执行。

5. 用户输入的自然语言处理<br>
当有新的值被填写到用户输入里时您可以在输入框下方看到nlu的分析文字。nlu是Natural Language Understanding(自然语言理解)的缩写, 实时用户输入值转换成聊天机器人能理解的语言进行**自然语言处理**。 例如, 用户输入为'回到初始页面'时，nlu引擎会将其转换为'返回初始画面'。


#### 回答前执行的函数

回答前执行的函数是在当前卡片执行时，聊天机器人回答之前执行需要的功能函数。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/37.png)
是聊天机器人发短信，或者是听音乐，调节家居照明，和其他智能家居进行交流或者是访问数据库前需要执行的函数。因此回答前执行的函数使用了大量的JAVASCRIPT代码。
```javascript
bot.setTask("myTask",
{
    action: function(dialog, context, callback)
      {
       //功能实现区
          callback();
      }
});
```
上面的JAVASCRIPT代码显示了回答之前执行的函数的基本结构。

* 默认情况下以"bot.setTask(arg1, arg2);"的形式来创建函数。
* 第一个系数(arg1)放函数名，在这里放的是"myTask"的字符串。
* 第二个系数(arg2)放JSON格式的对象(Object)。默认结构是
	```javascript
	{
		action : function(dialog, context, callback){}
	}
	```
*  在功能实现区用JAVASCRIPT编写您想要展现的功能，同时可以使用Node.js library。


1. action函数<br>
action函数是由dialog, context, callback这3个参数来进行值得传递的。
* dialog
dialog是将当前卡片的执行和相关信息（卡片信息，聊天机器人用户输入，聊天机器人回答）以JSON的形式进行存储。即，分别放在dialog系数(JSON对象)的4个键中key(card, userInput, output, data)。
	```javascript
	    dialog = {
		    card : ... ,
		    userInput : ... ,
		    output: ... ,
		    data: ...
	    }
	```
	---
	* dialog.card
	```javascript
	    dialog = {
		    card : {
					    "name": "卡片名称",
					    "id": "default95",
					    "input": [
					        {
					            "text": {
					                "raw": "1",
					                "nlp": "1"
					            }
					        }
					    ],
					    "task": {
					        "name": "defaultTask"
					    },
					    "output": [
					        {
					            "kind": "Content",
					            "text": "聊天机器人回答测试",
					            "buttons": [
					                {
					                    "url": "",
					                    "text": "聊天机器人回答按钮"
					                }
					            ]
					        }
					    ]
				   },
		    userInput : ... ,
		    output: ... ,
		    data: ...
	    }
	```
	>* card存储着当前卡片和相关的信息。
	>* name是当前卡片的名字。
	>* id是当前卡片的识别符。
	>* input是与当前卡片的"用户输入"关联的值。
	>* task是当前卡片回答之前执行的函数（对象）。
	>* output是当前卡片存储的聊天机器人回答（数组）。
	---
	 * dialog.userInput
	```javascript
	    dialog = {
		    card : ... ,
		    userInput : {
					        "text": "1",
					        "nlp": [
					            {
					                "text": "1",
					                "pos": "Number",
					                "length": 1
					            }
					        ],
					        "nlpText": "1",
					        "types": {},
					        "entities": {},
					        "intents": []
					   },
		    output: ... ,
		    data: ...
	    }
	```
	>* userInput中存储着聊天机器人用户输入值和相关信息。
	>* text是聊天机器人用户的输入值。
	>* nlp是聊天机器人用户输入值的自然语言处理的结果值（数组）。
	>* nlpText是自然处理聊天机器人用户输入值后的结果(字符串)。
	>* types是聊天机器人用户输入值与样式匹配的值。
	>* entities是聊天机器人用户输入值和实体相关的值。
	>* intents是聊天机器人用户输入值和意图相关的值。
	---
	 * dialog.output
	```javascript
	    dialog = {
		    card : ... ,
		    userInput : ... ,
		    output: [
				        {
				            "kind": "Content",
				            "text": "聊天机器人回答测试",
				            "buttons": [
				                {
				                    "url": "",
				                    "text": "聊天机器人回答按钮"
				                }
				            ]
				        }
				   ],
		    data: ...
	    }
	```
	>* output是聊天机器人回答。
	>* 如果想修改output的话，可以通过代码修改聊天机器人回答。
	>* kind是当前回答的类型(Content和Action)。Content是默认的聊天机器人回答(text, image, button)，Action是控制对话流向的聊天机器人回答。
	>* text是聊天机器人的文字类回答。
	>* buttons是按钮型聊天机器人回答。
	---
	 * data
	```javascript
	    dialog = {
		    card : ... ,
		    userInput : ... ,
		    output: ... ,
		    data: {}
	    }
	```
	>* data是一个空的对象。
	>* 聊天机器人开发者把数据进行存储后在输出的时候使用其键值(Key)。
	>* 需要注意的一点是在聊天机器人更新的时候存储在`dialog.data['key'] = 'value';`中的值将自动消失。因此可以将即使聊天机器人更新后，消失不见的数据存储在`context.session['key'] = 'value';`中，同时，`context.session`中有的信息也会在服务器重新启动的时候被清除。因此希望不被清除的数据请存储到数据库中。
	---
	下面是dialog系数的整体构造。
	```javascript
	    dialog = {
				    "card" : {
							    "name": "卡片名称",
							    "id": "default95",
							    "input": [
									        {
									            "text": {
									                "raw": "1",
									                "nlp": "1"
									            }
									        }
									    ],
							    "task": {
									        "name": "defaultTask"
									    },
							    "output": [
									        {
									            "kind": "Content",
									            "text": "聊天机器人回答测试",
									            "buttons": [
									                {
									                    "url": "",
									                    "text": "聊天机器人回答按钮"
									                }
									            ]
									        }
									     ]
						     },
				    "userInput": {
							        "text": "1",
							        "nlp": [
									            {
									                "text": "1",
									                "pos": "Number",
									                "length": 1
									            }
									       ],
							        "nlpText": "1",
							        "types": {},
							        "entities": {},
							        "intents": []
							     },
			        "output": [
						        {
						            "kind": "Content",
						            "text": "聊天机器人回答测试",
						            "buttons": [
									                {
									                    "url": "",
									                    "text": "聊天机器人回答按钮"
									                }
									           ]
						        }
						     ],
				    "data": {}
			    }
	```

* context
context不仅仅存储当前卡片的执行和相关信息(dialog)，还以JSON的形态存储着聊天机器人和用户间的交流关联的信息。

	context系数(JSON对象)是有3个键值key(bot, user, session)组成。
	```javascript
	    context = {
				    bot : ... ,
				    user : ... ,
				    session: ...
				  }
	```
	---
	* context.bot
	```javascript
	    context = {
				    bot :	{
						        name: 'test_sample',
						        description: 'test_sample',
						        created: '2018-02-20T08:34:41.854Z',
						        language: 'ko',
						        options: {
									          use: true,
									          kakao: {},
									          globalSearch: [Object],
									          hybrid: [Object],
									          dialogsetMinMatchRate: 0.5,
									          intentMinMatchRate: 0.5,
									          useQuibble: false
								         },
						       dialogs: [ [Object], [Object], [Object], [Object] ],
						       commonDialogs: [ [Object], [Object], [Object], [Object] ],
						       tasks: { defaultTask: [Object]},
						       types: { email: [Object] },
			     			   intents: [],
			     			   entities: [],
						       entityContents: [],
						       dialogsets: []
					        },
				    user : ... ,
				    session: ...
				 }
	```
	>* bot存储着当前聊天机器人的信息。
    >* name是当前聊天机器人的名称。
    >* description是对当前聊天机器人的说明。
    >* created是当前聊天机器人的创建时间。
    >* language是指当前聊天机器人使用的语言。
    >* options是当前聊天机器人的相关设置。
    >* dialogs以JSON对象的形式存储着当前聊天机器人的场景对话。
    >* commonDialogs以JSON对象的形式存储着当前聊天机器人的共同场景对话。
    >* tasks存储着当前聊天机器人拥有的所有回答前执行的函数。
    >* types存储着当前聊天机器人拥有的所有样式。
    >* intents存储着当前聊天机器人拥有的所有意图。
    >* entities存储着当前聊天机器人拥有的所有实体。
    >* entityContents存储着当前聊天机器人拥有的所有实体内容。
    >* dialogsets存储着当前聊天机器人拥有的所有对话集。
	---
	* context.user
	```javascript
	    context = {
				    bot : ... ,
				    user : {
						      userKey: '5a4d91842b7a1e41079c0d9a',
						      channel: { name: 'socket' }
						   },
				    session: ...
			      }
	```
	>* user存储着当前聊天机器人用户的相关信息。
    >* userKey是当前聊天机器人用户的识别值。
    >* channel存储着当前聊天机器人用户和聊天机器人对话频道的相关信息。
	---
	* context.session
	```javascript
	    context = {
				    bot : ... ,
				    user : ... ,
				    session:  {
							     history: [ [Object], [Object] ],
							     dialogCursor: 'default95',
							     previousDialogCursor: 'startDialog'
							  }
			      }
	```
	>* session存储着聊天机器人和用户之间交流相关的数据，在特定的期间内保留数据。对话持续时间为5分钟，5分钟内用户和聊天机器人之间没有交流的情况代表着此对话过期。
    >* history是执行过的卡片按照顺序进行存储的目录。
    >* dialogCursor是现在光标所在卡片的id值。
    >* previousDialogCursor是在现在光标的基础之上，之前光标所在的卡片id值。
    >* 为了将数据保存一段时间可以使用`context.session['key'] = value;`。
	---
	下面是context系数整体结构。
	```javascript
	    context = {
				    bot :	{
						        name: 'test_sample',
						        description: 'test_sample',
						        created: '2018-02-20T08:34:41.854Z',
						        language: 'ko',
						        options: {
									          use: true,
									          kakao: {},
									          globalSearch: [Object],
									          hybrid: [Object],
									          dialogsetMinMatchRate: 0.5,
									          intentMinMatchRate: 0.5,
									          useQuibble: false
								         },
						       dialogs: [ [Object], [Object], [Object], [Object] ],
						       commonDialogs: [ [Object], [Object], [Object], [Object] ],
						       tasks: { defaultTask: [Object]},
						       types: { email: [Object] },
			     			   intents: [],
			     			   entities: [],
						       entityContents: [],
						       dialogsets: []
					        },
				    user : {
						      userKey: '5a4d91842b7a1e41079c0d9a',
						      channel: { name: 'socket' }
						   },
				    session: {
							     history: [ [Object], [Object] ],
							     dialogCursor: 'default95',
							     previousDialogCursor: 'startDialog'
							  }
				 }
	```
* callback
因为回答前执行的函数是以Asyn的方式构成的，所以一定要在实现了功能后通过callback呼出。callback是功能实现后声明和返回结果的函数。因此在功能实现后部分要执行`callback()`。
	* callback(arg1, arg2)
	callback()`函数可以传递两个系数。第一个系数(arg1)决定是否调回，可以是true或者是false。第二个系数(arg2)是在第一个系数是true的情况下，调回的值。例如输入`callback(true,'请重新输入。');`的情况，回答前执行的函数执行的话光标不移动，聊天机器人回答"请重新输入"。请参考更为详细的场景对话指南。

2. 复数action函数<br>
	在使用之前已经使用过的函数的同时，再增加功能函数内容的情况，可以在action函数设置复数函数。
	```javascript
	var preTask =
	{
		action: function (dialog, context, callback)
		{
			dialog.output[0].text += '\n哈哈哈2';
			callback();
	  	}
	};

	var postAction = function(dialog, context, callback)
	{
		callback();
	}

	bot.setTask('newTask',
	{
		action: [
	         	                preTask,	//回答前执行的函数
             	           		'myTask',   //之前使用过的回答前执行的函数。即，bot.setTask()函数。
             	           		postAction	//action函数
	           	]
	});
	```
* newTask是由action函数组成的数组。数组中的Task可以是(preTask)回答前执行的函数，或者是之前使用过的回答前执行的函数('myTask')，或者是action函数(postAction)。
	* 如上述将action函数指定为数组时，执行顺序是由数组的先后排列顺序决定的。即，preTask的action函数执行后，之前使用过的回答前执行的函数'myTask'的action函数执行后postAction再执行。
	* 在action函数是数组的情况下，请记住在使用之前使用过的回答前执行的函数('myTask')的同时必须要在之前使用回答前执行的函数(preTask)或者之后要执行的(postAction)函数。

> **例1 - 保存名字**

编写名为saveCustomerName的回答前执行的函数(task)。

    bot.setTask('saveCustomerName', {
	    action: function (dialog,context,callback) {

		    context.session.customerName = dialog.userInput.text;

		    callback();
		}
	});

* 在功能实现区我们可以看到Javascript的代码。`context.session.customerName`被存储成了`dialog.userInput.text`。聊天机器人用户输入值(`dialog.userInput.text`)被保存在了能保存一定时间的(`context.session.customerName`)中。

* 如果想把(`context.session.customerName`)通过聊天机器人回答出来可以用+变量名称+来表示。例如，这里+context.session.customerName+就可以把刚才保存过的值通过聊天机器人回答出来。

> **例2 - 请求外部服务器1(爬虫程序)**

为了让聊天机器人实现更多的功能我们可以使用外部服务器提供的资源。为了使用这些资源我们可以通过名叫crawling的爬虫函数来实现，同时为了请求外部服务器，我们会用到request.js和cheerio(Node.js Module)的模块。对应的"default.js"文件内容如下。

然后在crawling函数的功能实现区加入以下代码。


    var request = require('request');
	var cheerio = require('cheerio');
    var url = 'http://finance.naver.com/item/main.nhn?code=035720';

    request(url, function (err, response, body)
			     {
				      if(err)
				      {
					      console.log(err);
				      }
		              var $ = cheerio.load(body);
		              var selector = '#content > div.section.invest_trend > div:nth-child(2) > table > tbody > tr:nth-child(2) > td:nth-child(2) > em';
		              var result = $(selector).text();

		              context.session.crawlingResult = result;
		              callback();
				 }
	);

* 在聊天机器人回答中输入+context.session.crawlingResult+的话，相对应的爬虫结果就会被回答出来。


> **例3 - 请求外部服务器2(API)**

创建名为naverMovieSearch的执行函数，之后在函数的功能实现区编写以下程序。
```javascript
   var client_id = 'tXRaAWut2_2R5OkcLpLQ';
   var client_secret = 'TaU4yqU4fI';
   var api_url = 'https://openapi.naver.com/v1/search/movie.json';
   var options = {
       method: "GET",
       url: api_url,
       headers: {'X-Naver-Client-Id':client_id, 'X-Naver-Client-Secret': client_secret},
       qs:{ query: '事件'}
   };
   var request = require('request');
   request(options, function (err, response, body)
				    {
			           if(err)
			           {
			               console.log(err);
			           }
			     	   body = JSON.parse(body);

			           context.session.movieData = body;
			           callback();
			        }
   );
```
* 这是一个在Naver上搜索电影的函数。在 https://developers.naver.com 注册应用程序后会得到名为client_id和client_secret的值，然后再在API设置中添加'搜索'，之后可以通过"Documents ->  服务API -> 搜索 -> 电影"流程进去电影，然后可以参考调用API的文档。
* 从Naver上接收到的数据是JSON格式的，并以数组的形式存储着10个以上的电影信息。可以通过"###"规则来实现聊天机器人回答出数组形式的内容。您可以参考聊天机器人回答部分的说明。

#### 聊天机器人回答

1. 聊天机器人回答的组成<br>
开始卡片的聊天机器人回答默认值是聊天机器人的问候语和自我介绍。
	*	如果想让聊天机器人只回复文字时，则只需要在**文本**中输入文本即可。如果想让回答更生动地把品牌图片展现出来可以使用**图片**来实现。
	*	想让聊天机器人的用户在输入的时候更为方便则可以在卡片中添加**按钮**。对于按钮，可以只是文本信息，也可以在URL中输入特定的URL来实现**链接按钮**。
	*	**对话流动控制**是可以控制光标移动的功能。普通在父母卡片的光标会移动到子女卡片，但如果想让光标一定到任意卡片时可以使用**对话流动控制**。（请参考具体的例子。）
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/38.png)

2. 聊天机器人回答添加/删除<br>
按"+"按钮添加聊天机器人回答，按垃圾桶按钮删除聊天机器人回答。

3. 多个聊天机器人回答(OR条件)<br>
使用多个聊天机器人回答时，回答是从多个聊天自己人回答中随机选取后回答。例如，聊天机器人回答是"很高兴见到你！"和"见到你很高兴。"，当这个卡片执行时会随机出现"很高兴见到你！"和"见到你很高兴。"其中之一。

4. 存取变量<br>
**聊天机器人回答**可以设置成固定的回答，但更多时候我们可能需要根据不同的用户进行不同的回答。例如, 获得了用户姓名后可能就会需要时不时的提到客户的姓名。为了能很方便的多次用到用户的姓名，我们可以在对话卡片中将用户输入的值存到名为`context.session.customerName`的变量中。这样的话在需要用到这个变量值时只要在聊天机器人回答中输入`+变量名+`就行。例如，用户姓名卡片的聊天机器人回答中输入"您好，见到您很高兴。 `+context.session.customerName+`。然后当用户姓名卡片执行时就会看到相应的回答了。

* 对象(Object)
变量是对象时，就可以像Javascript中的.key一样在键值(key)中存取变量。
例如) +context.session.movieDataObject.date+

* 数组(Array)
变量是数组时，我们可以使用"###"来实现和for一样的功能。
例如，context.session.movieDataArray是一个数组，用#movieDataArray#的方式来使用movieDataArray数组，#movieDataArray#后面依次输入各个键名来读取键值。然后当完成一个数组后加上一个#来表示结束。总的来说就是#数组#各个键值#的结构。这时，各个键值可以用+key值+的结构来表示各个键值。同时，使用+index+来表示序号，这个值随着对象的数量而变化。


5. IF (根据条件进行回答)<br>
在用户输入中可以使用if的方法，同时在**聊天机器人回答**中也可以使用if功能，它是一个可以实现在对话卡片中根据条件来给出不同回答的功能。入门章节中简单的介绍了当聊天机器人的回答有一个以上时，会随机抽取后进行回答。但是当聊天机器人的回答有多个时，在IF中放入条件的话，聊天机器人将会根据条件来进行回答。
这样的构造就像选择各种聊天应用一样，就像从Kakao Talk, Facebook, Naver Talk Talk等聊天应用中选择不同的聊天运用来对话一样，当条件是`IF(context.user.channel.name == 'kakao')`时<br/>
或者`IF(context.user.channel.name == 'facebook')`时，<br/>
或者`IF(context.user.channel.name == 'navertalk')`时，<br/>
聊天机器人会根据条件来选择不同的应用来进行回答。

6. 对话流动控制<br>
场景对话的光标移动一般是从父母卡片流向子女卡片的，对话流动控制是控制光标移动的功能。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/40.png)
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/39.png)

* 对话移动
首先，我们能看到最开始有一个对话移动，对话移动后执行要移动到的卡片的回答前执行的函数，然后显示移动前卡片的回答文字内容，光标移动到移动后的卡片处。

* 重新提问
**重新提问**是当聊天机器人用户输入值和子女卡片都不相符合时，光标不移动，让聊天机器人回答重新输入的功能。例如，电话号卡片中聊天机器人的回答是"请输入号码"，当用户的手机号格式不对时，也就是用户的输入值和子女卡片都不相符时，聊天机器人会回答"对不起，我不是很理解您在说什么"。但是如果在手机号对话卡片的子女卡片最后加入一个重新输入卡片**用户输入**是if(true)，**聊天机器人回答**是**重新提问**的话，当用户输入值和子女卡片们都不相符时，前面添加的重新输入卡片就会执行，然后光标重新移动到手机号对话卡片处。然后重新输入卡片的回答文字就会出现。重新输入卡片的聊天机器人回答设置成"您输入的手机号格式不正确，请重新输入。"的话就能达到让用户重新输入电话号码的效果。和这个很相似的情况就是在收集地址信息的时候也可以用到if(true)这样的功能。总的来说就是一个让对话回到父母卡片的功能。

* 返回上一个对话
**返回上一个对话**是指当输入"返回"时，光标会移动到上一个执行的卡片处的功能。当输入"返回"时，由于*共同场景对话*的存在，一般会回到上一个执行的卡片处。这里要注意的是当执行了使用了"返回上一个对话"的功能的卡片时，返回当前卡片向前2级父母（祖父母）卡片处。

* 对话移动后匹配
**对话移动后搜索**是在对话移动后再在子女卡片中匹配的功能，当用户输入和当前子女卡片都不相符时，回答"对不起，我不是很理解您在说什么"。

* 对话倒回移动 / 倒回
**对话倒回移动**和对话移动有着相同的操作，但是如果想在对话移动后倒回到特定卡片时，可以使用这个功能。执行了对话倒回移动时，光标会移动到执行的卡片的父母卡片处。

#### 快捷键
1. 对话场景
* ← ↓ ↑ → : 卡片光标移动
* Ctrl + ↑ ↓ : 向上/向下移动卡片
* Enter : 打开卡片信息修改窗口
* Esc : 关闭卡片信息修改窗口
* Insert : 添加子女卡片
* Del : 删除卡片
* Space : 展开/收回子孙卡片

2. 卡片信息修改窗口
* Tab : 输入转换(用户输入，回答前执行的函数，聊天机器人回答输入转换，用户输入等有多个的情况时多个之间的移动)
* Ctrl+Enter : 卡片信息修改窗口保存

3.函数编辑区
*	Ctrl + F : 查找
*	Ctrl + G : 查找下一个
*	Ctrl + S : 保存

4. 共同
* ? : keyboard shortcut help

### 管理
1. 对话场景<br>
和对话场景管理相关的文件默认有2个(*.graph.js文件，*.js文件)。

* *.graph.js文件 - 是以JSON对象格式保存的场景对话框图文件。在场景对话管理中可以创建多个对话场景图文件。在有多个对话场景图文件的情况下，各个场景对话的开始卡片是合并的，可以设置场景之间优先顺序。
* *.js文件  - 是编写回答之前执行的函数的文件。可以在场景对话管理中创建多个回答前执行的函数的文件。

2. 实体<br>
是创建，修改，删除实体的页面。
* 单击"导入"按钮时，可以通过Excel文件来创建实体。
* 在上传Excel文件时请注意相关表格的格式。点击"导入"按钮后可以下载实体Excel样式。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/41.png)

3. 意图<br>
是创建，修改，删除意图的页面。
* 单击"导入"按钮时，可以通过Excel文件来创建意图。
* 在上传Excel文件时请注意相关表格的格式。点击"导入"按钮后可以下载意图Excel样式。

4. 任务<br>
是创建，修改，删除任务的页面。

## 对话集(DialogSet)
聊天机器人可以通过场景对话和对话集两种方式来制作，也可以同时使用。对话集是通过累积问答对来让聊天机器人进行学习的方式。通过对话集来制作聊天机器人时，聊天机器人用户输入特定的问题时，聊天机器人会给出类似度最高的问题的答案(Retreival方式)。

* 场景对话和对话集同时使用时，场景对话的答案更为优先。
* 对话集由默认对话和添加对话区分，添加问答到默认对话集后，就立即能使用，增加的对话集有连接和取消连接的功能。
* 主要由FAQ构成的聊天机器人就可以使用这个方法。

### 开发
1. 默认对话集<br>
编辑默认对话集可以点击左侧菜单中的"开发" -> "对话集"。输入问题和答案后，还可以输入问题的分类类别。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/42.png)

* 对话集的问题和答案分别都可以有多个。在问题有多个的情况下，多个问题之间是OR的关系，所以只要输入其中之一就可以得到回答。然后在回答有多个的情况下，当聊天机器人用户输入了相应的问题后，聊天机器人会随机回复多个回答中的一个。

2. 添加对话集<br>
想要添加对话集的话可以点击默认对话集右侧的"+"按钮，然后选择"新建"按钮就可以进行对话集的添加了。我们还可以通过左边菜单中的"管理" -> "对话集"中点击"新建"按钮来添加对话集。

* 我们可以在左边菜单中的"开发" -> "对话集"中来管理添加的对话集，通过点击"+"按钮来打开添加的对话集，并可对其内容进行修改。

### 管理

1.  上传对话集文件<br>
不用将问题和回答一个一个输入到聊天机器人中，而是通过.xlsx或者.csv文件把对话集上传(import)到聊天机器人。但是要注意的是这里只能是.xlsx或者.csv文件才行。

* 想要获得样式文件的话可以通过点击上传按钮后点击下载样式文件的方式来下载到样式文件。
* .xlsx文件的数据格式是：从第1列到第3列写问题答案的分类，第1列是大分类，第2列为中分类，第3列为小分类，但分类不是必填项。第4列是问题，第5列为针对当前问题的回答。问题和回答是必填项，因此要是问题和回答中有一个没有填写，聊天机器人针对这个问题就不能进行回答。
* 标题: 是对话集的标题，用来区别各个对话集。
* File: 是您要上传的对话集文件。
* 内容: 针对对话集的说明文字。

2.  添加对话集设置<br>
添加了对话集后，就可以在对话集管理画面中看到相应的对话集列表，但这并不表示当前对话集已经和聊天机器人进行了连接。想要使用添加的对话集的话，要在对话集管理画面中点击相应对话集后面的"使用"按钮才可以。如果之后想要断开这个对话集和聊天机器人的连接，就可以在此点击"使用"按钮来关闭连接。
可以通过在对话集管理画面中点击设置按钮来对添加的对话集的标题，内容进行修改，点击垃圾桶按钮来删除添加的对话集。

## 频道
目前Playchat支持Kakao Talk, Facebook, Naver Talk Talk, Line,微信等聊天软件。用户可以将开发的聊天机器人连接到想要连接的聊天软件上使用。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/43.png)

### Kakao Talk
想要把聊天机器人连接到Kakao Talk上可以按照以下步骤进行。

1.  申请一个Kakao yellow账号。(https://center-pf.kakao.com/login)
2.  创建一个新的plus朋友主页。
3.  点击左侧菜单的智能聊天按钮，然后点击API型下方的设置进入API设置画面。
4.  分别输入APP的名称，API的URL（可以在聊天机器人频道中的微信里获得），电话号码等。
5.  然后点击保存后，点击开始按钮，并在左侧菜单中的1对1聊天中设置主要的漏出权限。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/44.png)

### Facebook
Playchat提供和Facebook的自动连接服务，在频道画面点击Facebook下方的"连接"按钮将您想要连接的主页连接到聊天机器人上。(如果没有Facebook的主页，就需要提前进行申请才行)

### Naver Talk Talk
1.  打开Naver Talk Talk (partner.talk.naver.com)
2.   用团体账号或者是个人账号登录
3.   进入我的账号管理>点击创建新的Talk Talk
4.   在服务选项中先不要选择服务，点击以后再连接服务!
5.   创建测试账户时，选择个人，创建服务账户时选择企业或者是机关/团体，在输入代表的姓名，个人资料和联系人信息等后申请使用。
6.   申请的账号在审查状态，等审查完后您会收到审查状态变更短信。
7.   在我的账号管理里点击申请的账号进入当然账号主页。
8.   通过左侧菜单中聊天机器人API子菜单中的API设置菜单选择同意使用条款然后进行聊天机器人设置（需要输入申请测试时间）
9.   当NaverAPI可以使用后再输入Playchat提供的URL就可以连接上啦。

### Line
想要把聊天机器人连接到Line上可以按照以下步骤进行。

1. 先下载Line手机App。
2. 设置菜单 -> 账号 -> 选择邮箱。
3. 输入邮箱地址和密码后注册。
4. 打开[https://developers.line.me/](https://developers.line.me/)后，点击Start using Messaging API按钮。
5. 用步骤3注册的账号和密码登录。
6. 在通过认证后的画面中输入Provider的名字和邮箱地址。
7. 按照页面显示的顺序创建频道。
8. 在创建的频道中点击Configuration not yet complete按钮。
9. 在Messaging settings中将Use webhooks设置成enable。
10. 在Webhook URL中输入下面的Webhook URL。
11. 创建Channel access token后，在下面输入ChannelId, Channel Secret, Access Token后点击保存按钮。

## 运营
Playchat提供查看失败对话，学习失败对话，让聊天机器人能回答的更好而进行的运营管理功能。在运营 -> 用户菜单可以查看聊天机器人和用户之间的对话信息，在运营 -> 失败对话菜单中可以查看失败的对话和让聊天机器人对其进行学习。

### 用户
* 显示各个使用聊天机器人的用户的所在频道，ID，最后的对话时间，最开始对话的时间，对话个数以及查看详细对话的列表。

* 点击页面右上侧的高级搜索可以通过填写频道，ID，最后的对话时间，最开始对话的时间，对话个数对特定的用户进行搜索。

* 点击列表中某一项的查看详细对话按钮后相应用户和聊天机器人对话的记录可以通过右侧的对话框以对话的形式进行查看。

* 还可以对相应用户进行留言。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/45.png)

### 失败对话学习
在让聊天机器人学习失败对话时可以通过对话集，场景对话，意图这三种方式来进行。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/46.png)
1. 对话集
* 根据失败对话的频度进行排列。
* 推荐之前已经有的对话集中和失败对话的问题比较相似的对话问题。
* 在输入失败对话的回答时会给推荐以前已经有的对话集中类似的回答。
* 点击忽略按钮会将当前失败对话从失败对话列表中删除。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/47.png)

2. 场景对话
* 根据失败对话的频度进行排列。
* 失败对话发生在场景对话框图中的位置所在的卡片，和失败的用户输入值根据频度进行排列。
* 点击跳跃按钮会直接跳跃到失败对话发生的场景对话框图中的位置所在的卡片处，以便可以生成相应的子女卡片来解决失败的对话。
* 点击忽略按钮会将当前失败对话从失败对话列表中删除。
![image](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/48.png)

3. 意图
在意图分析对话学习中，将对话失败时使用到的意图进行了整理。(对话失败 : 执行默认Dialog)
表中的失败意图有着"推荐意图"的意思，点击右边的对话修改按钮会显示出失败的意图。在查看失败的意图中可以查看，添加和当前失败意图有着相同意义的推荐意图，以便更新意图。

## 分析
提供对Playchat中聊天机器人的基本分析，在网页中可以轻松进行查看。分析主要是对应用和对话的分析。

* 和用户相关的分析主要提供日用户量，频道别用户量，及将用户单位设置为时域的分析数据。
* 和用户相关的分析或和用户输入值相关的数据主要以对话集，场景对话，意图为基准来进行提供。
* 和对话相关的分析主要通过对话集，场景对话两方面分别来提供对话量和对话的具体内容的相关数据。
* 在提供和对话相关的分析时，还提供对对话流动的统计和失败对话相关的统计数据。
* 可以下载任何时间间隔的对用户和对话相关的统计Excel文件。

### 总结
总结页面主要显示了对聊天机器人使用情况统计中比较核心部分的数据。

* **实时用户**是最近5分钟内与当前聊天机器人进行对话的总用户数量。
* **最近30天的用户**是最近30天与当前聊天机器人进行对话的总用户数量。
* **对话量（近30天）**是最近30天当前聊天机器人进行对话的总数量。
* **累计用户量**是和当前聊天机器人对话过的用户的总数量。
* **累计对话量**是当前聊天机器人对话过的对话的总数量。对话数量是将一次用户输入和相应的聊天机器人的回答总算为一次对话量。
* **日对话量**是醉经30天以天为单位的对话数量。对话数量是将一次用户输入和相应的聊天机器人的回答总算为一次对话量。
* **用户在各频道上的分布**是最近30天以频道为单位用户的分布情况。
* **对话成功率**是最近30天对话成功（聊天机器人回答了准备好的问题的情况）和对话失败(执行没有回答卡片的情况)的比率。
* **最常用的输入前10**是最近30天按照聊天机器人用户输入值的频率进行排列的用户输入值。通过这个列表可以了解到聊天机器人用户们主要输入什么。
* **对话失败前10**是根据最近30天失败的对话(执行没有回答卡片的情况)的频率进行排列的失败对话列表。通过这个列表可以了解到和聊天机器人对话时，什么用户输入值造成的对话失败比较多。
* **场景对话使用前10**是最近30天场景对话的使用量情况。通过这个列表可以了解到用户在使用聊天机器人时使用比较多的场景对话时什么。

### 用户
在用户中可以查看到聊天机器人的日用户量，以及频道上用户的分布情况。
* 日用户统计的是各个频道上日用户量的分布，点击图表上各个频道名字的话，能从图表统计中去掉当前点击的频道的用户量。
* 频道用户统计的是各个频道上的用户分布情况。点击饼图中的任何一个频道名称的话会从统计中除去当前频道的用户分布。

### 时域
在时域中显示的是以时域为单位对聊天机器人日用户量的统计。
* 时域被设置为5分钟，在5分钟之内没有和聊天机器人进行对话时，将会把当前用户算进新的时域统计中。
* 日时域是在各个频道的日时域统计，点击图表上各个频道名字的话，能从图表统计中去掉当前点击的频道的对话统计。
* 以时域为单位的对话量是一个时域中和聊天机器人进行的对话数量，通过这个可以知道聊天机器人用户和聊天机器人对话时一次平均进行几轮对话。

### 用户输入 - 对话集
显示的是根据回答了对话集的回答时的用户输入值的频度进行排列的用户输入值。通过这个图表可以了解到什么问题和回答用的比较多和什么用户输入得到了相应的回答。

### 用户输入 - 对话场景
显示的是根据在执行场景对话框图中的卡片时的用户输入值的频度进行排列的用户输入值。通过这个图表可以了解到什么卡片使用的比较多以及对应片执行时用户输入值是什么。

### 用户输入 - 意图


### 对话量
对话量中可以看到对话量以成功的对话和失败的对话区分后在单位时间上的分布情况。同时还有根据频道的不同进行区分的图表。

* **不同时间段对话量（频道）**统计的是不同时间段各个频道上的对话，点击图表上各个频道名字的话，能从图表统计中去掉当前点击的频道的对话量。
* **不同时间段对话量（成功/失败）**统计的是不同时间段成功的对话和失败的对话，点击图表上成功或失败的话，能从图表统计中去掉当前点击部分的对话量。
* **不同频道上的对话比率**统计的是各个频道上的对话分布情况，点击饼图中的任何一个频道名称的话会从统计中除去当前频道的对话量分布。

### 对话量 - 对话集
显示的是根据当聊天机器人回答了对话集的答案时的聊天机器人的回答的频度进行排列的聊天机器人的回答，通过这个列表可以了解到聊天机器人向用户回复的比较多的回答是什么。

### 对话量 - 对话场景
显示的是根据场景对话卡片利用频度进行排列的场景对话卡片，通过这个列表可以了解到用户在使用场景卡片时聊天机器人向用户回复的比较多的回答是什么。

### 对话路径
显示了使用比较多的场景对话的对话流向（光标的移动）。

### 失败对话
显示了根据失败对话的用户输入值频度进行排列的用户输入值。

## 测试
开发了的聊天机器人可以在Playchat上进行实时的测试。通过测试可以确认聊天机器人是否是按照开发进行动作的，如果出现问题可以及时进行修正。聊天机器人的测试时可以通过对话窗口和日志窗口同时进行确认聊天机器人的状态。

### 对话窗口
聊天机器人页面右边的对话窗口一般都处于准备对话状态。在对话窗口可以测试和聊天机器人进行实际对话时不回答时的情况。当场景对话页面是打开的时候进行对话的话，现在正在执行的卡片将会被高亮标示。

* 点击对话窗口左边的圆形按钮的话是对聊天机器人进行更新，修改的场景对话将被应用。
* 点击对话窗口的右上方的X按钮的话可以将对话窗口隐藏起来。

### 实时对话分析
聊天机器人页面下方由实时对话分析窗口构成，可以实时查看在对话窗口和聊天机器人进行对话的时候，聊天机器人用户输入值相对应的意图和实体，然后还能查看对当前执行的函数和聊天机器人的回答的分析。
1. 用户输入分析
* 用户输入 : 聊天机器人用户输入的原来值。
* 自然语言处理 : 对聊天机器人用户输入的值进行自然语言处理后的结果值。
* 自然语言分析 : 对聊天机器人用户输入的值进行自然语言处理结果的具体内容（词性）。

2. 意图分析
显示匹配的意图的名称和匹配率，匹配率是0到1之间的值。

3. 实体分析
有和聊天机器人用户输入值相匹配的实体时，显示当前匹配的实体。

5. 回答前执行的函数

6. 聊天机器人回答分析
聊天机器人回答分析显示的是当执行的是对话集时，执行的是什么对话集，当执行的是场景对话时，执行的是什么卡片。






















