# 目录
*	[您想做什么样的聊天机器人？](#您想做什么样的聊天机器人)
	* [对话场景](#对话场景)
*	[通过`对话场景`来制作聊天机器人](#通过对话场景来制作聊天机器人)
	* [制作对话卡片](#制作对话卡片)
	* [创建一个爬虫场景](#创建一个爬虫场景)
	* [制作一个再次提问卡片](#制作一个再次提问卡片)
*	[`回答前执行的函数`的应用](#回答前执行的函数的应用)
	* [保存变量](#保存变量)
	* [使用保存过的变量](#使用保存过的变量)
	* [进行爬虫](#进行爬虫)

## 您想做什么样的聊天机器人？
PlayChat对话的基本单位是一个用户的问题和一个聊天机器人的回答，通过这样的方式来进行连续性的对话。在PlayChat上制作聊天机器人主要可以通过2种方法。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/9.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/9.png" title="클릭"/></a>  

### 对话场景
这是一种使用PlayChat提供的对话场景图来制作聊天机器人的方法。在使用对话场景时可以不仅仅局限于一对一的问答方式，而同时可以实现具有特定流程和特定功能的对话(爬虫，验证手机号码，连接外部服务器等)。    
[![Video Label](http://img.youtube.com/vi/DhFCZkb-zVM/0.jpg)](https://youtu.be/DhFCZkb-zVM?t=0s)

>小提示
>* 可以同时使用对话集和对话场景来制作聊天机器人，通过这样的方式能制作出表现更自然，实用性更强的聊天机器人。
>* 您最好是根据想要通过聊天机器人来达到什么样的目的来决定是基于对话集制作聊天机器人，还是基于对话场景来制作聊天机器人。


## 用对话集来制作聊天机器人
下面我们一起来试着制作一个使用了**对话场景**的简单的**爬虫聊天机器人**，爬虫聊天机器人可以从特定的网页上将数据提取出来。

使用对话场景来制作聊天机器人时需要以用户输入和聊天机器人回答为一个基本单元，对话场景是卡片的集合，其中卡片将用户输入和聊天机器人回答连接到一起。可以让聊天机器人学习多个对话场景。

### 制作聊天机器人
按照以下步骤制作聊天机器人。

1. 如果您还没有PlayChat账号，请先进行注册。如果您已经有了PlayChat账号，请登录。
2. 在"聊天机器人管理"画面选择"创建聊天机器人"->"空白机器人"。
3. 输入需要填写的项。
4. 点击"保存"按钮。

创建完一个新的聊天机器人后，新的聊天机器人将会以卡片的形式显示在聊天机器人管理画面，然后单击选择创建好的聊天机器人进行开发。

### 制作对话卡片

对话场景是由用户输入和聊天机器人回答组成的卡片组成。使用高级模式的时候，卡片可以添加回答前执行的函数。

按照以下步骤创建卡片。  
[![Watch the video](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/video/playyoutube1.png)](https://youtu.be/44QP-8ooqto)

1. 从页面左侧菜单中选择"开发"->"对话场景"。
2. 点击开始卡片右边的添加按钮，在卡片名称中输入"爬虫开始卡片"。卡片名称是当前卡片的名称，用来识别卡片。
3. 用户输入栏中输入用户可能会问的问题，由于现在制作的是爬虫聊天机器人，所以我们在用户输入栏中输入针对爬虫的问题。输入越多的问题，聊天机器人就越能理解问题，也就能回答越多用户的提问。
将下边的输入填写到用户输入中，在想输入多个用户输入时，可以点击用户输入栏右侧的"+"按钮。
	* 爬虫
	* 开始爬虫
	* 爬虫功能
4. 聊天机器人回答栏中输入聊天机器人回答，通过聊天机器人回答来问想要爬的网页地址是什么。在想输入多个聊天机器人回答时可以点击聊天机器人回答栏下方的"+"按钮。
	* 你想爬取什么网站?
	* 告诉我你想爬取的网站的地址。

	 有多个聊天机器人回答的情况时，聊天机器人在回答的时候会随机回答其中之一。
5. 点击"保存"按钮。

> 测试
>1.	现在聊天机器人已经理解了您输入的问题，并随时准备回答用户的相关问题。您可以在试着在页面右侧的测试对话窗口输入之前保存的问题，聊天机器人会回答已经准备好的问题。
>2.	页面底部是一个实时对话分析窗口，主要是对以用户输入和聊天机器人回答为基本单元的卡片进行对话分析。
>    * 用户输入分析 - 对聊天机器人用户的输入值进行自然语言处理并显示结果。
>    * 意图分析 - 显示和聊天机器人用户输入值相匹配的意图。
>    * 实体分析 - 显示和聊天机器人用户输入值相匹配的实体。
>    * 聊天机器人回答分析 - 显示和聊天机器人用户输入值相匹配的卡片的聊天机器人回答回复的情况。



### 创建一个爬虫场景

对话场景时卡片的集合。像在开始卡片添加爬虫开始卡片一样，可以为特定的卡片添加子女卡片或兄弟卡片。当很多个卡片被连接在一起就形成了一个树状图，这样被连接在一起的卡片们被称为对话场景。  
[![Watch the video](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/video/playyoutube1.png)](https://youtu.be/lwenTu4GezA)          

> 为什么需要使用对话场景?
我们首先从爬虫聊天机器人的用户开始思考 1) 想要爬的网站 和 2) 获取用户想在这个网站上获取的数据 3) 进行爬虫。
>
>1. 获得想要爬的网站的地址。
>2. 通过用户的输入获取这个网站的选择器。
>3. 进行爬虫。
>    * 当爬虫结果没有问题时，聊天机器人就会回复结果。
>    * 当没有爬虫结果时，回到让用户重新输入网页地址的卡片，或者是回到让用户重新输入网页数据的卡片。
>
>只要按照上述步骤进行就可以实现爬虫功能。对于这个情况，实际上可以只通过一张卡片来实现所有的功能，但是对于初学者有些困难，不是太直观。因为**一个卡片只实现一个功能**时会比较简单和客观。将分别有着获取爬虫网站地址的功能和获取选择器的功能，以及执行爬虫的功能的三个卡片连接到一起来制作爬虫场景是非常方便和直观的。即，最好是为了达到什么样的功能而去制作什么样的流程。通过添加子女卡片可以创建对话场景。



按照以下步骤创建爬虫场景。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/17.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/17.png" title="클릭"/></a>  
1. 创建一个爬虫开始卡片的子女卡片"输入网站地址"卡片。
	* 卡片名称 - 输入网站地址
	* 用户输入 - $url
	* 聊天机器人回答 - 请输入您想要爬取的网站的选择器。

	在用户输入中输入"$"时，输入指南就会出现了。选择$url，$(格式)的情况是用户输入只和特定格式的输入相匹配。$url格式是在收集网站地址和类似格式的值时使用。

2. 创建一个输入网站地址卡片的子女卡片"输入选择器"卡片。
	* 卡片名称 - 输入选择器
	* 用户输入 - if(true)
	* 聊天机器人回答 - 您要开始进行爬虫吗？

	在用户输入中输入if()时，输入模式会发生改变，这里我们输入if(true)。当用户输入为if(条件)时表示此时卡片的执行和用户的输入值没有关系。当其中的条件为true时，表示此卡片无条件执行（在其他兄弟卡片不匹配的情况下）。

	选择器(Selector)是一个用作选择网页上特定元素的表达式，您在后面将会看到对选择器用法更多的说明。

3. 创建一个输入选择器卡片的子女卡片"进行爬虫"卡片。
	* 卡片名称 - 进行爬虫
	* 用户输入 - 开始
	* 聊天机器人回答 - 爬虫结果如下。

> 测试
根据场景在测试窗口进行测试对话。
>1. 开始爬虫 - 输入"开始爬虫"时，聊天机器人会回复让用户输入想要爬的网页地址。
>2. 输入网页地址 - 正确输入网页地址时，聊天机器人会回复让用户输入网页的选择器。
>3. 输入选择器 - 输入了选择器时，聊天机器人会问用户是否进行爬虫。
>4. 进行爬虫 - 当输入"开始"时，聊天机器人会回复给用户爬虫结果。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/18.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/18.png" title="클릭"/></a>  

现在基本上完成了能实现爬虫功能的对话场景，那么接下来让我们一起去看看当用户输入的网页地址不正确时，让用户重新输入的方法。

###  制作一个再次提问卡片
在"输入网站地址"卡片的用户输入中使用"$url"形式来接收网站地址，但是当用户输入的网页地址不是正确时，将会回复"对不起，我不是很理解您说的话"。如果想让聊天机器人更自然的提醒用户重新输入，那么就需要让用户重新输入的功能。  
[![Watch the video](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/video/playyoutube1.png)](https://youtu.be/K_VSr11x8o4)            

按照以下的步骤创建一个让用户重新输入网站地址的卡片。
1. 创建一个输入网站地址卡片的"重新输入网站地址"卡片。
	*	卡片名称 - 重新输入网站地址
	*	用户输入 - if(true)
	*	聊天机器人回答 - 请重新输入正确格式的网站地址。
2. 在聊天机器人回答中选择控制对话流动 -> 再次提问。
3. 点击"保存"按钮。    
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/19.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/19.png" title="클릭"/></a>  

卡片的执行是从最上面的子女卡片开始依次往下判断是否匹配的，因此当用户输入的值和最上面的子女卡片的用户输入值不匹配时，就开始判断下一个子女卡片是否匹配。重新输入网页地址卡片的用户输入是if(true)，所以无论用户输入是什么这个卡片都能执行。因此当用户输入值不符合网页地址时，用户输入的网页地址不符合输入网站地址的用户输入"$url"，因此会和接下来的子女卡片进行匹配。
当重新输入网站地址卡片执行时，聊天机器人回答"请重新输入正确格式的网站地址。"。这时，由于控制对话流动是被设置成再次提问的，所以对话走会回到重新输入网站地址卡片的父母卡片处。只有当用户输入的网站地址正确时，才会执行输入网站地址，若输入人的网站地址不正确就会执行重新输入网络地址卡片。

> 测试
在测试对话窗口根据对话场景图和聊天机器人试着对话一下，再输入了"爬虫"以后，输入一个格式不正确的网站地址，然后重新输入正确的网站地址。    
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/20.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/20.png" title="클릭"/></a>  


### 完成
到目前为止我们已经学习了**用对话场景来制作聊天机器人**。用对话场景制作的聊天机器人是将需要的对话卡片连接在一起，然后制作出需要的对话构造。但是，实际想要对网站进行爬虫需要使用到回答前执行的函数。
在下面的介绍中我们将一起去看看实际爬虫功能(回答前执行的函数的应用)是怎么实现的。


## 回答前执行的函数的应用
回答前执行的函数是在需要用到外部服务器支援(网站信息，天气信息，电影信息等)时用到，或者是需要用到代码编程部分时会用到。例如，为了让聊天机器人可以进行网站爬虫，需要收集到相应的网站地址和选择器。下面让我们试着去实现这个功能。  
[![Watch the video](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/video/playyoutube1.png)](https://youtu.be/os-xEqSxn9w)

### 保存变量
如果要进行网站爬虫，必须要把用户输入的网站地址和选择器保存起来。为了将用户输入的特定值保存起来，就需要用到回答前执行的函数。

按照以下步骤创建回答前执行的函数(saveUrl)。    
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/21.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/21.png" title="클릭"/></a>  
1. 双击输入网站地址卡片来打开输入网站地址卡片的修改窗口。
2. 在回答前执行的函数中输入"saveUrl"后点击添加。
3. 进入到**函数功能实现区**页面，在saveUrl的action函数中添加
`context.session.url = dialog.userInput.text;`
即，在saveUrl中输入下面的代码即可。
	```javscript
	bot.setTask('saveUrl', 
	{
		action: function (dialog, context, callback)
		{
			context.session.url = dialog.userInput.text;
			callback();
		}
	});
	```
4. 点击"保存"按钮。

现在就可以将用户的输入值(`dialog.userInput.text`)保存到函数功能实现区的`context.session.url`中了。如果要用到这里保存了的值时可以使用`context.session.url`。

最后按照下面的步骤来创建能保存选择器的函数(saveSelector)。
1. 双击输入选择器开面来打开输入选择器卡片的修改窗口。
2. 在回答前执行的函数中输入"saveSelector"后点击添加。
3. 进入到**函数功能实现区**页面，在saveSelector的action函数中添加
`context.session.selector = dialog.userInput.text;`
即，在saveSelector中输入下面的代码即可。
	```javscript
	bot.setTask('saveSelector', 
	{
		action: function (dialog, context, callback)
		{
			context.session.selector = dialog.userInput.text;
			callback();
		}
	});
	```
4. 点击"保存"按钮。

现在就可以将用户的输入值(`dialog.userInput.text`)保存到函数功能实现区的`context.session.selector`中了。如果要用到这里保存了的值时可以使用`context.session.selector`。

> 测试
>1. 在测试对话窗口输入"爬虫"。
>2. 输入想要进行爬虫的网站地址，以"https://"开头，并加上www.的地址。
>3. 输入在想要进行爬虫的网站中选择的选择器。
>    * 选择器(Selector)是一个用作选择网页上特定元素的表达式(这里只是讲到了选择器在Chrome浏览器上的用法)。
>    * 在选定的网页上，先选择想要进行爬取的元素，然后右击鼠标点击检查按钮。
>    * 开发者工具出现在浏览器画面的右侧，刚才选择了的元素在开发者工具页面中被标识了出来。
>    * 将鼠标移动到被标识的地方然后右击鼠标选择"复制"-> "复制选择器"后，选择的元素的选择器(Selector)就被复制好了。

### 使用保存过的变量
现在我们将在聊天机器人回答中使用存储在`context.session.url`和`context.session.selector`中的变数量。    
[![Watch the video](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/video/playyoutube1.png)](https://youtu.be/WX-4EMZ_61A)            

按照下面的步骤来修改"输入选择器"卡片。
1. 双击"输入选择器"卡片来打开输入选择器卡片的修改窗口。
2. 在聊天机器人回答中输入下面的内容。
url : +context.session.url+
selector : +context.session.selector+
您要开始爬虫吗？
3. 点击"保存"按钮。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/22.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/22.png" title="클릭"/></a>  
+变量+是调用函数功能实现区中的变量的格式，在++之间加入要调用的变量名称。

>测试
>1. 输入"爬虫"。
>2. 输入想要进行爬虫的网页地址。
>3. 输入想要爬取内容的选择器。
>4. 聊天机器人会回复url和选择器。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/23.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/23.png" title="클릭"/></a>  

### 进行爬虫
现在我们来创建一个使用从用户处收集来的网站地址(url)和选择器来进行爬虫的回答前执行的函数。  
[![Watch the video](https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/video/playyoutube1.png)](https://youtu.be/QLcXH2Vn7Wg)

按照以下步骤修改进行爬虫卡片。
1. 双击"进行爬虫"卡片来打开进行爬虫卡片的修改窗口。
2. 在回答前执行的函数中输入"executeCrawling"后点击添加。
3. 进入到**函数功能实现区**页面，在sexecuteCrawling函数中输入以下内容。
	```javscript
	bot.setTask('executeCrawling', 
	{
		action: function (dialog, context, callback)
				{
				    var request = require('request');
				    var cheerio = require('cheerio');
					
				    var url = context.session.url;
				    var selector = context.session.selector;
				    request(url, function (err, response, body) 
							  {
							      if(err)
							      {
								context.session.result = err.message;
						              }
							      else
						              {
								var $ = cheerio.load(body);
							        var result = $(selector).text();
							        context.session.result = result;
							      }
						              callback();
							  }
				    );
				}
	});
	```
4. 在聊天机器人回答中输入以下内容。
下面是爬虫的结果。
结果 : +context.session.result+
5. 点击"保存"按钮。

>测试
>1. 在测试对话窗口中输入"爬虫"。
>2. 输入想要进行爬虫的网站地址，以"https://"开头，并加上www.的地址。
>3. 输入在想要进行爬虫的网站中选择的选择器。
>4. 输入"开始"。
>5. 聊天机器人将会回复您之前选择的对应网站的元素内容。  
<a href="https://raw.githubusercontent.com/moneybrain-ai/PlayChat-Docs/master/start_image/24.png" target="_blank"><img src="https://github.com/moneybrain-ai/PlayChat-Docs/blob/master/start_image/24.png" title="클릭"/></a>  

### 完成
目前我们已经学习了**回答前执行的函数的应用**，为了让聊天机器人可以对实际的网站进行爬虫，我们只做了能存储用户输入值的函数和能执行爬虫的函数。
如果您想查看更为自详细的内容，可以参考概要部分的资料。  


