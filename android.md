# 1 Android Studio

不用多说，这是一个专门用来开发安卓app的程序
它在新建项目那里提供了一些模板辅助初始开发

## 1.1 模板

1. Empty Activity, 这个模板只有一个页面，展示``Hello Android!``
   
   ## 1.2 项目名
   
   安卓的项目名允许空格，比如说`Greeting Card`

## 1.2 资源管理器

以防你不知道，这个IDE附带了一个资源管理器，你可以在这里到导入资源，比如说图片资源
仙人指路`View > Tool Windows > Resource Manager`

# 2 UI相关

## 2.1 注解

### 2.1.1 @Composable
如果函数上面有`@Composable`,说明这个函数是被Jetpack Compose使用专门用来生成UI的
特点

1. 这些函数可以在`setContent` 函数内使用，或者被其他Composable函数内使用

2. 这些函数名的首字母必须大写

3. 这些函数没有返回值

4. 每一个函数都应该有可选的一个类型是Modifier的参数，用来增强或者装饰Composable
   
   ### 2.1.2 @Preview
   
   在这个函数上写这个注解，可以让Android Studio 在不需要启动App的情况下，预览这个函数生成的UI。
   示例
   
   ```
   @Preview(showBackground = true)  
   @Composable  
   fun GreetingPreview1() {  
    GreetingCardTheme {  
        Greeting("Link")  
    }  
   }
   ```
   
   它接受一个参数showBackground，指定预览的UI要不要显示UI背景
   这个单纯只是用来开发显示用，实际上运行时不需要这个

## 2.2 容器

在安卓开发里，容器代表UI的一部分
常用的容器有

### 2.2.1 Surface

这个容器可以修改背景和边距

> 它的命名参考了现实的`表面`，比如说桌子的表面，你可以在上面放置东西，桌子表面也可以有自己的颜色

使用实例

```
@Composable  
fun Greeting(name: String, modifier: Modifier = Modifier) {  
    Surface(color = Color.Red) {  
        Text(  
            text = "Hi, my name is $name!", modifier = modifier  
        )  
    }
```

里面的Surface包含了Text，这样就可以修改Text的背景颜色为红色，当然你也可以不需要任何容器，直接去掉Surface即可

### 2.2.2 Box

Box容器内可以允许其他UI元素相互重叠，还可以调整里面的对齐方式

代码示例

```
Box(modifier = modifier) {
        Image(
            painter = image,
            contentDescription = null
        )
        GreetingText(message,from,modifier.fillMaxSize().padding(8.dp),)
    }
```

这么写的话，Box首先把图片放上去，然后是文字，因为文字是最后一行，所以最后的展示效果就是文字在图片上方。

### 2.2.3 Spacer
这个容器可以交叉放在Column或者Row的作用域间隔，用来创建一个空白空间（其实用padding也可以做到）
```
Column(modifier = Modifier.padding(33.dp)) {  
    Contact(modifier = modifier,stringResource(R.string.phone))  
    Spacer(modifier = Modifier.height(6.dp))  
    Contact(modifier = modifier,stringResource(R.string.social_media))  
    Spacer(modifier = Modifier.height(6.dp))  
    Contact(modifier = modifier,stringResource(R.string.email))  
}
```

### 2.2.4 LazyColumn
类似于Column，它也是用于实现垂直布局的，但是Column里面的Chindren是固定的，而LazyColumn的数据则是可扩展的，提供一个数组，再指定一下这个数组每一个元素应该如何展示。
示例代码如下
```
@Composable  
fun AffirmationList(affirmationList: List<Affirmation>, modifier: Modifier = Modifier) {  
    LazyColumn(modifier = modifier) {  
        items(affirmationList) { item ->  //items是专属于LazyColumn内的函数
            AffirmationCard(  
                affirmation = item,  
            )  
        }  
    }}
@Composable  
fun AffirmationCard(modifier: Modifier = Modifier, affirmation: Affirmation) {  
    Card(modifier = modifier) {  
        Column() {  
            Image(  
                painter = painterResource(affirmation.imageResourceID),  
                contentDescription = stringResource(affirmation.stringResourceID),
            )  
            Text(  
                text = stringResource(affirmation.stringResourceID)
            )  
        }  
    }}    
    
```
以上代码只是为了实现一个最简单的LazyColumn，没有任何装饰。
需要注意的是
1. LazyColumn的lambdas里面可以调用items函数来指定元素如何布局，这里的items函数算是专属于LazyColumn的函数
2. 这里的数组内的每一个item，都展示为一个卡片Card，卡片内部是一个垂直排列的Column，里面是图片和文字。
3.  LazyColumn的verticalArrangement可以指定每一个元素之间的布局。比如说`Arrangement.spacedBy(10.dp)`就是每一个元素之间间隔10单位
### 2.2.5 Card
其实有点像Column，也是垂直布局，不过它自带卡片外观，默认边角就是Round的，也自带颜色（浅灰）。
使用实例
```
Card(modifier = modifier) {  
    Column {  
        Image(  
            painter = painterResource(affirmation.imageResourceId),  
            contentDescription = stringResource(affirmation.stringResourceId),  
            modifier = Modifier  
                .fillMaxWidth()  
                .height(194.dp),  
            contentScale = ContentScale.Crop  
        )  
        Text(  
            text = LocalContext.current.getString(affirmation.stringResourceId),  
            modifier = Modifier.padding(16.dp),  
            style = MaterialTheme.typography.headlineSmall  
        )  
    }  
}
```
### 2.2.6 LazyVerticalGrid
这个是一个网格类型的瀑布流布局
用法类似于LazyColumn，但是前者一行只展示一个，这个一行是允许展示多个的。
代码示例
```
LazyVerticalGrid(  
    columns = GridCells.Fixed(2),  
    modifier = modifier  
        .statusBarsPadding()  
        .fillMaxSize(),  
    verticalArrangement = Arrangement.spacedBy(8.dp),  
    horizontalArrangement = Arrangement.spacedBy(8.dp)  
) {  
    items(DataSource.topics) { item ->  
        Topic(item)  
    }  
}
```
如上所述，这个瀑布列每行展示2个元素，用户可以滑动到下面查看更多元素
### 2.2.7 可点击图标
通过`IconButton`实现，代码如下
```
IconButton(onClick = onClick, modifier = modifier) {  
    Icon(  
        imageVector =  Icons.Filled.ExpandLess,  
        contentDescription = null,  
        tint = MaterialTheme.colorScheme.secondary  
    )  
}
```
1. `Icons.Filled.ExpandLess`是展示更少的图标
图标的导入可能需要依赖，如果没有的话需要导入
```
implementation("androidx.compose.material:material-icons-extended")
```

### 2.2.8 输入框
在Compose里，用于输入框的composable是TextField
代码示例如下
```
@Composable  
fun EditNumberField(modifier: Modifier = Modifier) {  
    var amountInput by remember{ mutableStateOf("")}  
    TextField(  
        value = amountInput,  
        onValueChange = { amountInput = it },  
        modifier = modifier,  
        label = {Text(text = stringResource(R.string.bill_amount))},  
        singleLine = true,  
        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)  
    )  
  
}
```
一般是需要一个state来记录输入框的内容，这样当值改变时，TextField会再执行一遍，从而回显用户输入的那个值
TextField还接受其他参数
1. label： 接受lambda表达式，里面放compsable，就可以在输入框上面显示它的label
2. singleLine: 默认输入框是允许换行的，指定该参数为true可以把输入框变成单行的
3. keyboardOptions：指定配套的键盘默认是什么类型

**带边框的输入框**
OutlinedTextField
### 2.2.9 scaffold
这个容器允许接受一些composable作为参数，用于
1. `topBar`: 就是一个bar，显示在最上方，让你的app风格牛逼起来
2. ,`bottomBar`： 同上，但是位置是下
3. `floatingActionButton`：一个游荡在右下角的按钮，用于给关键APP搞些操作
最后它的lambdas表达式接受一个`PaddingValues` 参数，你应该把他引到到你APP的顶级容器中。
代码示例
```
@Composable
fun ScaffoldExample() {
    var presses by remember { mutableIntStateOf(0) }

    Scaffold(
        topBar = {
            TopAppBar(
                colors = topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer,
                    titleContentColor = MaterialTheme.colorScheme.primary,
                ),
                title = {
                    Text("Top app bar")
                }
            )
        },
        bottomBar = { ....},
        floatingActionButton = {....}
    ) { innerPadding ->  
    LazyColumn(contentPadding = innerPadding) { 
		    ...
    }}
}
```
1. 其中innerPadding是Scaffold提前帮你计算后的，去掉TopAppBar等UI占用的空间后，留给LazyColumn的空间
2. contentPadding控制了LazyColumn显示内容的padding，而modifier.padding修改的是整个LazyColumn的padding
#### 2.2.9.1 术语解释
##### 2.2.9.1.1 **Edge to Edge**
在安卓14（api<=34）, APP的UI默认不会绘制到系统UI的区域里，比如说状态栏，以及屏幕上方的那个前置摄像头区域。
那么反过来，在安卓15以及之上，app UI就可以绘制到系统UI区域，但是是位于系统UI下方，这种方式就叫`Edge to Edge`
虽然这样带来了无缝的用户体验，但是有些UI是不能展示在系统UI下方的，你需要做点处理
##### 2.2.9.1.2 **inset**
用于描述UI的大小以及位置·
它有四个方向的尺寸维度，top, left, right, and bottom，描述这个UI距离手机屏幕边缘多远
> 其实严格叫法是app's windows, 当app是全屏显示时，约等于手机屏幕吧

举例
`systemBars` 像素尺寸为：
- **`top` = `96px`**：从窗口最顶部往下 `96px` 的区域被顶部 **Status bar**（状态栏，显示时间、通知图标等）占用。
- **`left` = `0px`**：窗口左边没有系统栏延伸进来。
- **`right` = `0px`**：窗口右边没有系统栏延伸进来。
- **`bottom` = `72px`**：从窗口最底部往上 `72px` 的区域被底部 **Navigation bar**（导航栏/手势条）占用。
理论上，每一个系统UI都有自己的Inset,所以你会有这些鬼东西
- [`WindowInsets.statusBars`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary#\(androidx.compose.foundation.layout.WindowInsets.Companion\).statusBars\(\))：就是手机顶部显示电量信号等的状态栏
- [`WindowInsets.navigationBars`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary#\(androidx.compose.foundation.layout.WindowInsets.Companion\).navigationBars\(\))：就是手机下面的导航虚拟键，用于退回，或者返回主菜单等
- and so on
太多了，你肯定不想一个个写，所以安卓那边总结成下面这3个inset
1. [`WindowInsets.safeDrawing`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary#\(androidx.compose.foundation.layout.WindowInsets.Companion\).safeDrawing\(\)): 保护app的UI不会被系统UI所覆盖
2. [`WindowInsets.safeGestures`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary#\(androidx.compose.foundation.layout.WindowInsets.Companion\).safeGestures\(\))：暂时鬼知道是什么
3. [`WindowInsets.safeContent`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary#\(androidx.compose.foundation.layout.WindowInsets.Companion\).safeContent\(\))：等于WindowInsets.safeDrawing+WindowInsets.safeGestures





### 2.2.10 装饰

#### 2.2.10.1 padding

这个装饰可以修改内边距，也就是当前容器和parent容器之间的距离。
看上去就好像中间填充了一层，所以叫padding
使用示例

```
@Composable  
fun Greeting(name: String, modifier: Modifier = Modifier) {  
    Surface(color = Color.Red) {  
        Text(  
            text = "Hi, my name is $name!", modifier = modifier.padding(12.dp)  
        )  
    }  
}
```

这里的12是把上下左右的内边距全部设置为12了，如果你想分别指定上下左右的内边据，可以这么搞

```
 Text(
            text = from,
            fontSize = 36.sp,
            modifier = Modifier
                .padding(
                    start = 16.dp,
                    top = 16.dp,
                    end = 16.dp,
                    bottom = 16.dp
                )        
        )
```

**利用padding把app的UI和手机自己的UI隔离开来**
```
val layoutDirection = LocalLayoutDirection.current
Surface(  
    modifier = Modifier  
        .fillMaxSize()  
        .statusBarsPadding()  
        .padding(  
            start = WindowInsets.safeDrawing.asPaddingValues()  
                .calculateStartPadding(layoutDirection),  
            end = WindowInsets.safeDrawing.asPaddingValues()  
                .calculateEndPadding(layoutDirection),  
        )  
)
```
1. `statusBarsPadding` 和手机的状态栏ui隔离开来
2. 计算屏幕左右可用的app UI,用padding隔离开来
3. LocalLayoutDirection.current 取当前屏幕方向，一般我们是从左到右读的，有些区域习惯从右到左
4. 
#### 2.2.10.2 style
虽然Text可以分别指定文字的高度，颜色等，但为了样式统一，也可以指定style参数，统一一次性指定文字的高度颜色等。
代码示例
```
Text(  
    text = stringResource(affirmation.stringResourceID),  
    modifier = Modifier.padding(16.dp),  
    style = MaterialTheme.typography.headlineSmall  
)
```
不过`MaterialTheme.typography.headlineSmall`只是规定了文字的大小为小标题而已。



### 2.2.11 布局

UI布局基于`containment`,译为包含关系，意味着component里面可以包含一个或者多个`component`被包含的在术语里被称为`Childred`起到包含作用的那个`component`就被称为`parent`在安卓开发中，有几类的作为`parent`的`component` 比较常见

1. Box
2. Column
3. Row：里面的UI元素以行方式呈现上面的`component` 函数都接受`composable` 函数来作为它们的参数，这样子那些参数`composable`的布局就固定了

要了解布局，首先了解什么是Alignment(对齐)和Arrangement（布局）

一般来说。Alignment的决定一个组件在容器内的位置，Arrangement则是多个组件情况下应该排列组合。

不过具体到容器里，Alignment管的是Children在主轴怎么排，而Arrangement管的是Children在交叉轴怎么排

而主轴和交叉轴要在具体的容器里，你才知道是哪个

#### 2.2.11.1 Column

##### 2.2.11.1.1 arrangement

对于Column来说，它的Children是竖直排的，所以竖直方向就是Column的主轴

代码示例

```
 Column(
        verticalArrangement = Arrangement.Top, // take a look at this!
        modifier = modifier
    ) {
        Text(
            text = message,
            fontSize = 100.sp,
            lineHeight = 116.sp,
        )
        Text(
            text = from,
            fontSize = 36.sp,
            modifier = Modifier

        )
    }
```

这样子，Column那两个Text元素就会移动到Column容器的最顶端

它可以选择

1. verticalArrangement = Arrangement.Center  放在中间

2. verticalArrangement = Arrangement.Bottom 放在最低端

##### 2.2.11.1.2 alignment

一旦column决定了Children在垂直轴的位置，接下来的水平轴位置就要靠alignment来决定了。

比如都是最低端，有的可以靠左放，有的可以放中间，有的可以放右边。

代码示例

```
Column(
        verticalArrangement = Arrangement.Bottom,
        horizontalAlignment = Alignment.Start, // look at here
        modifier = modifier
    ) {
        Text(
            text = message,
            fontSize = 36.sp,
            lineHeight = 116.sp,
            modifier = Modifier
        )
        Text(
            text = from,
            fontSize = 36.sp,
            modifier = Modifier

        )
    }
```

这样Children的位置就是底部靠左放，你还可以选择

1. Alignment.CenterHorizontally 底部中间

2. horizontalAlignment = Alignment.End 底部靠右边
   
   

#### 2.2.11.2 Row

既然你已经知道了Column，那么Row就很简单了。

Arrangement管主轴，也就是横向怎么排

Alignment管交叉轴，也就是竖直怎么排

代码示例

```
 Row(
        horizontalArrangement = Arrangement.Start,    //水平方向的靠左边
        verticalAlignment = Alignment.CenterVertically, //竖直方向的中间位置 
        modifier = modifier
    ) {
        Text(
            text = message,
            fontSize = 10.sp,
            modifier = Modifier
        )
        Text(
            text = from,
            fontSize = 10.sp,
            modifier = Modifier

        )
    }
```

#### 2.2.11.3 box

box没有什么主轴交叉轴，决定box内children的布局就是它的一个参数contentAlignment

示例

```
    Box(
        contentAlignment = Alignment.BottomEnd, //children放置在最底下，然后靠右边
        modifier = modifier
    ) {
        Text(
            text = message,
            fontSize = 10.sp,
            modifier = Modifier
        )
        Text(
            text = from,
            fontSize = 10.sp,
            modifier = Modifier

        )
    }
```













容器内Children的布局通过参数来决定，有些容器带有参数比如说`verticalArrangement`
可以给它赋值，这样就可以决定Children在UI的位置，前提是容器比Children要大
示例

```
Column (modifier = modifier.padding(8.dp),verticalArrangement  =  Arrangement.Center,) {  
    Text(text = message,)  
    Text(text = from,)  
}
```

如上，Arrangement.Center参数决定了Column容器的所有Text会居中

#### 2.2.11.4 wrapContentSize
这个可以指定容器大小应当正好能包住容器内容。
示例
```
Column(
    modifier = Modifier
        .fillMaxSize()
        .wrapContentSize(Alignment.Center)
)
```

这个是一个比较经典性的写法，首先是把Parent容器提供的空间全部占满，再把容器空间收缩到能刚好包住内容。然后放在中间。

但是反过来反而是错误的写法

```好孩子不要学
Column(
    modifier = Modifier
        .wrapContentSize(Alignment.Center)
        .fillMaxSize()
)
```
首先是把容器大小收缩到刚好包住容器，然后又把Parent提供的空间全部占满，这样的话`wrapContentSize(Alignment.Center)`就是无效的，因为最后都是把空间占满


### 2.2.12 对齐

对齐Align也算是跟位置有关，它调整的是Children在垂直方向的

Text示例

```
Column (verticalArrangement  =  Arrangement.Center,) {  
    Text(text = message, textAlign = TextAlign.Center)  
    Text(text = from,
        modifier = modifier.padding(6.dp).  
        align(alignment = Alignment.End))  
}
```

具体细分到某个Text,还可以继续指定它的位置，虽然Text大体都在居中，但你想当微操大师，居中再向右一点点，可以这么写

`textAlign = TextAlign.Center` 和  `align(alignment = Alignment.End)` 决定了文字的布局

### 2.2.13 在容器里保存状态
从设计上来讲，容器是无状态的，因为它就是一个函数，它存不了任何值。
但是如果业务需要的话。。。
比如说Button这个compsable的onClick事件逻辑需要保存上次事件执行的结果。并根据这个结果对UI做一点变动。
那么函数也可以用黑魔法来保存值，甚至当值变动时，**Recomposition**，也就是执行相关的composable函数来重新渲染UI.
这就引出了我们今天的主角 `remember` 委托类
代码示例
```
@Composable  
fun DiceWithButtonAndImage(  
    modifier: Modifier =  Modifier  
) {  
    var result by remember { mutableIntStateOf(1) } 
    val imageResource = when (result) {  
        1 -> R.drawable.dice_1  
        2 -> R.drawable.dice_2  
        3 -> R.drawable.dice_3  
        4 -> R.drawable.dice_4  
        5 -> R.drawable.dice_5  
        else -> R.drawable.dice_6  
    }  
    Column(modifier = modifier) {  
        Image(painter = painterResource(imageResource), contentDescription = result.toString())   
        Button(onClick = { result = (1..6).random() }) {  
            Text(text = stringResource(R.string.roll))  
        }  
    }  
}
```
这样每次onClick执行，result的值发生变化，就会触发Recomposition，也就是重新调用DiceWithButtonAndImage函数，从而将Image显示出来。
当然实际并不是完全执行DiceWithButtonAndImage，Android会只执行数据发生变化的逻辑
这里需要关注的是`mutableIntStateOf`


#### 2.2.13.1 mutableStateOf
`mutableIntStateOf`或者`mutableStateOf`创建了一个状态，这样的状态可以被Compos跟踪，这样当它的值修改时，Compose会重新执行相关的Composables.
相关代码
```
@Composable  
fun EditNumberField(modifier: Modifier = Modifier) {  
    var amountInput = mutableStateOf("0")  
    TextField(  
        value = amountInput.value,  
        onValueChange = { amountInput.value = it },  
        modifier = modifier  
    )  
  
}
```
这样，当onValueChange执行时， amountInput.value被重新赋值，这就触发了一次Recomposition，EditNumberField会再执行一遍，然而，由于容器的无状态，amountInput再次被初始化为0
#### 2.2.13.2 rememberSaveable
一般的remember委托类只能记住在`recompositions`过程中的状态。
当Activity被销毁再重建的时候，被remember的状态会丢失。
所以这个时候就可以切换使用`rememberSaveable`,使用方式和`remember`一样。
代码示例
```
var revenue by rememberSaveable { mutableStateOf(0) }
```
当然这样做会加性能开销

#### 2.2.13.3 状态提升(hoist)
有时候你需要在composable之间分享变量。
这个时候原本变量作用域只在其中一个composable的，就需要提取出去外面，让另一个composable也能读取到这个变量
这个过程就叫做状态提升（`state hosting`）。
比如说，你有一个输入框的composable
```
@Composable  
fun EditNumberField(modifier: Modifier = Modifier) {  
    var amountInput by remember{ mutableStateOf("")}  
    var amount = amountInput.toDoubleOrNull()?:0.0  
    val tip = calculateTip(amount)  
    TextField(  
        value = amountInput,  
        onValueChange = { amountInput = it },  
        modifier = modifier,  
        label = {Text(text = stringResource(R.string.bill_amount))},  
        singleLine = true,  
        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)  
    )  
}
```
这个composable可以处理用户输入，但是输入后的数据处理没法也不应该也放在EditNumberField。
所以这个时候就可以考虑把必须的参数抽取出来，变成参数，同时也将该composable变成无状态的
```
@Composable  
fun EditNumberField(modifier: Modifier = Modifier,value: String,onValueChange:(String)->Unit) {  
    TextField(  
        value = value,  
        onValueChange = onValueChange,  
        modifier = modifier,  
        label = {Text(text = stringResource(R.string.bill_amount))},  
        singleLine = true,  
        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number)  
    )  
}

```
到时在外面就可以这么调用
```
var amountInput by remember{ mutableStateOf("")}  
val amount = amountInput.toDoubleOrNull()?:0.0  
val tip = calculateTip(amount)
EditNumberField(modifier = Modifier  
    .padding(bottom = 32.dp)  
    .fillMaxWidth(), value = amountInput,{amountInput = it})  
Text(  
    text = stringResource(R.string.tip_amount, tip),  
    style = MaterialTheme.typography.displaySmall  
)
```
> 虽然叫什么state hosting这么高大上，其实就是代码重构罢了，本身并不是什么高级或者独特内容

## 2.3 大小

安卓使用两种衡量单位

1. `dp`, 也就是[_density-independent pixels_ (DP)](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/package-summary#\(kotlin.Int\).dp\(\)),

2. `sp`, 也就是 [_scalable pixels_ (SP)](https://developer.android.com/reference/kotlin/androidx/compose/ui/unit/package-summary#\(kotlin.Float\).sp\(\)) ，这个单位的大小会随着手机设置的字体大小变化而变化

### 2.3.1 sp

代码示例
    @Composable
    fun GreetingText(message: String, modifier: Modifier = Modifier) {
     Text(
         text = message,
         fontSize = 100.sp,
         lineHeight = 116.sp,
     )

### 2.3.2 weight

modifier有一个函数名叫Weight，它是一个拓展函数，一般只在Coumn和Row的作用域才起到作用

> 关于这个语法，请参考带接收者的lambda表达式

它执行后生成一个新配置好的modifier，可以把这个新的modifier传给该容器子元素composable

它在不同作用域起到的作用也不同，下面是两种它可以生效的作用域

#### 2.3.2.1 column

当你放置column后，你就可以在column的content（本质是一段lambda代码）内用modifier指定每个children分配的高度

伪代码代码示例

```
 Column(modifier = modifier) {
        Row(modifier = modifier.weight(1.0f,true)){
            Composable(
               ...
            )
            Composable(
                ...
            )
        }
        Row(modifier = modifier.weight(1.0f,true)) {
            Composable(
                ...
            )
            Composable(
               ...
            )
        }
    }
```

虽然看起来有点抽象，明明modifier.weight是作为传给Row，为什么反而调整的是高度分配，因为它是放在Column作用域内。

因为Column里面只有两个Row子容器，设置weight全都是1意味着Column里面的高度被两个Row平均分配

其中第二个参数是，子容器是否应该吃掉parent给它分配的所有空间，

1. true的话就是我踏马吃吃吃

2. false就是虽然你分配给我那么多空间，但是我只占用内容需要的空间

#### 2.3.2.2 Row

类似于Column，Row作用域内调节的就是子容器们分配的宽度了。

代码示例

```
Row(modifier = modifier,
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.Center){
            Composable(
                name = stringResource(R.string.text),
                description = stringResource(R.string.text_description),
                modifier = modifier.weight(1.0f, true),
                color = 0xFFEADDFF
            )
            Composable(
                name = stringResource(R.string.image),
                description = stringResource(R.string.text_description),
                modifier = modifier.weight(1.0f, true),
                color = 0xFFD0BCFF
            )
        }
```

这个Row里面有两个composable子容器，对应的weight都是1，也就是说parent给子容器分配的宽度都是均等的。
**黑魔法：使用weight来对齐原生**
假设你有单行的瀑布列，每行的最左边塞了一些UI去显示，还有一个小UI你想把它放在最右边，从而实现每行的这个小UI向最右边对齐。
那么你可以在左边的UI和目标UI中间塞一个Spacer，weight设置为1.
代码示例
```
Row(  
    modifier = Modifier  
        ....
) {  
    DogIcon(dog.imageResourceId)  
    DogInformation(dog.name, dog.age)  
    Spacer(modifier = Modifier.weight(1f)) // Take a look at here
    DogItemButton(  
        ...
    )  
}
```
因为weight的本质是，先计算没设置weight的UI控件的大小（一般它们只占用必要的大小）
再把剩余的空间分配给有设置weight的控件
因为只有Spacer设置了weight，所以它占满所有空余空间，这样就把DogItemButton挤到了最右边，实现了对齐

#### 2.3.2.3 fillMaxHeight

在告诉你这个玩意是啥之前，先说说之前经历写Quadrant的一个BUG.

这个程序最终展示的是一个四宫格，每一个四宫格上面居中排列文字。

我的分析是这样的

1. 从上到下看，可以把整个页面看作是一个Column，里面是两个Children，从上到下排列

2. 给两个Children分配weight为1，就是说，Column把它的所有空间，上下平均分配给的Children，形象点比较就是汉字`日`

3. 具体到每个Children，其实它们的类型是Row，形象点比较就是𫩏

4. 这些Children里面又存了Children（Column包含的文本），分别再设置它的weight为1，就是说Row给里面的Children分配了均等的宽度

好像这样就行了，但实际运行后发现最后的Column包含的文本并没占满整个父容器分配给它的高度，宽度倒是满足了

其实原因是row给children分配的是宽度，没指定分配高度，在row执行域里面，可以用modifier调用fillMaxHeight/fillMaxWidth来让那部分没指定的，全部占用掉

### 2.3.3 size 和sizeIn
很多容器的modifier都支持size和和sizeIn函数来指定容器大小。
但这里两个函数是有区别的
1. `size`：固定大小就是这么多，如果容器内容比较多的话，部分内容无法完全显示
2. `sizeIn`：弹性设置最大和最小高度和宽度，这样如果内容不够显示，会自动扩充容量，如果内容很少，则强制大小为`minHeight`和`minWidth`,这样在外观看来就比较统一。




## 2.4 资源

### 2.4.1 导入

在安卓系统里，你可以在资源管理者里面导入图片资源，也可以导入Drawables
注意：由于安卓设备众多，同样的一块面积，有些设备含更多的像素，有些含更小的像素，为了避免图片显示异常，你必须在导入资产之前考虑`Density`
resize：不要轻易rezie图片，如果resize之后图片超出了安卓系统能处理的范围，系统立马就抛出一个内存溢出然后死给你看，所以，如果图片资产是用来作为背景或者照片显示使用，你应该用`drawable`来导入它们

### 2.4.2 引用

Android编译器会为你的资源自动生成一个R类文件，通过这个R类文件你就可以引用带具体的资源文件

比如说我想把图片加载进来

代码示例

```
val image = painterResource(R.drawable.androidparty)
```

其中

1. drawable就是res文件下面的子文件夹

2. androidparty就是对于的图片文件名 


### 2.4.3 图片

#### 2.4.3.1 应用

想在UI里面创建一个图片元素，需要用的函数是Image()

调用示例
    val image = painterResource(R.drawable.androidparty)
    Image(painter  = image, contentDescription = null)

其中第二个参数就是对这个图片的描述，到时无障碍功能阅读时，因为阅读无法把图片读出来，所以会用contentDescription来代替。

这里设置为Null，到时屏幕朗读到这里时，会跳过。

#### 2.4.3.2 缩放

首先来了解几个技术术语

1. scale： 缩放，原本意思是梯子->刻度->比例->动词化变成缩放

2. aspect ratio： 长宽比例

3. crop: 一般是等比缩放铺满屏幕后，多余的部分裁剪掉

在安卓提供的Image函数里面，就有一个contentScale参数用来指定图片的缩放方式

代码示例

```
 Image(
            painter = image,
            contentDescription = null,
            contentScale = ContentScale.Crop,

        )
```
但这个缩放设置不改变原有布局，只改变视觉大小。
所以如果设置的值超过了容器的大小，就会覆盖其他元素。
如果这不是你需要的，那么你得换另一个Size来调整图片的大小
#### 2.4.3.3 Size()
Similar to 缩放，它也可以用来调整图片的大小，但是布局也会随着改变。
这样改就不会占用到其他Composable的空间了
```
Icon(  
    painterResource(R.drawable.baseline_accessible_forward_24),  
    contentDescription = null,  
    modifier = Modifier.size(230.dp,230.dp)  
)
```
#### 2.4.3.4 透明度

在代码里，可以用alpha参数来指定图片的透明度

> 为什么叫alpha，其实是沿自一个经典的线性插值公式**结果颜色 = α × 前景色 + (1 - α) × 背景色**
> 
> 其中作者用了α来表示前景和背景混合的比例，被计算机用来指代透明度了

示例

```
  Image(
            painter = image,
            contentDescription = null,
            contentScale = ContentScale.Crop,
            alpha = 0.5f
        )
```

### 2.4.4 字符串

在代码里面写死字符串是坏习惯，所以建议把代码里的文字全部提取到一个文件里，放在`res/values/strings.xml`

这就是现在安卓开发推荐的代码标准。

在Android Studio那里，要做到这点也很简单。

选中代码中的文字，选择` **Extract String Resource**`

接下来给你的字符串命个名字，推荐是小写并且单词中间用下划线分开。

点击确定就完成了

原本代码可能是

```
GreetingImage(message = "Happy Birthday Sam!", from = "From Emma")
```

就会自动变成

```
GreetingImage(message =  stringResource(R.string.happy_birthday_text), from = stringResource(R.string.signature_text))
```

> 好像反而变长了...

同时会在res/value那里生成对应的字符串，大概酱紫

```
<resources>
    <string name="app_name">Birthday Greeting Card</string>
    <string name="happy_birthday_text">Happy Birthday Sam!</string>
    <string name="signature_text">From Emma</string>
</resources>
```

在字符串资源里也可以写占位符
比如
```
<string name="tip_amount">Tip Amount: %s</string>
```
到时这么调用
```
text = stringResource(R.string.tip_amount, "$0.00")
```
最后得到的结果是
```
Tip Amount: $0.00
```
### 2.4.5 尺寸配置文件
代码里面写死padding(13.dx)似乎不是一个好习惯。
那么好消息来了，你可以把13dx写在配置文件里面。
`res/value/dimens.xml`就是专门干这事的
这个文件的内容示例如下
```
<resources>  
    <dimen name="padding_small">8dp</dimen>  
    <dimen name="padding_medium">16dp</dimen>  
    <dimen name="image_size">64dp</dimen>  
</resources>
```
在代码里面是通过`dimensionResource`来引用的，代码示例如下
```
modifier = Modifier.padding(dimensionResource(R.dimen.padding_small)))
```
## 2.5 和数据类联动
```
data class Dog(  
    @param:DrawableRes val imageResourceId: Int,  
    @param:StringRes val name: Int,  
    val age: Int,  
    @param:StringRes val hobbies: Int  
)
```
对字段进行资源类注解可以让编译器获知这个字段应该是属于哪个资源ID。
当你对某个字段设置了不属于它的资源ID，编译器会报错。

## 2.6 主题
懒得一个个写component的颜色？
希望UI里面的控件颜色能统一。
那么试试Theme吧
### 2.6.1 颜色
可以用Theme给UI内的控件制定一个统一的颜色
#### 2.6.1.1 颜色的组成
在安卓中，颜色是通过十六进制位来表示的
比如说
`#FF800080`
其中
1. `FF`代表颜色的透明度，FF表示完全不透明，00表示完全透明，可忽略，默认就是FF
2. 第一个`80`表示红色
3. 第二个`00`表示绿色
4. 最后一个`80`表示蓝色
#### 2.6.1.2 术语
1. `primary`指向UI那些关键控件的颜色。
2. `secondary` 指向UI那些不那么突出的控件的颜色。
3. `tertiary`用于平衡`primary`和`secondary`颜色，或者用于强调
4. 带`on`的颜色，比如说`on primary`是指以primary颜色为背景色，在其之上的颜色，一般是用于文字，图片，边框等
#### 2.6.1.3 生成颜色主题
1. 打开该网站[Material Theme Builder](https://m3.material.io/theme-builder#/custom).
2. 在这里面，可以选择`Primary`,`Secondary`颜色等，点击后弹出颜色Picker，选择你喜欢的颜色点击应用
3. 找到Export按钮，点击后下载生成的代码文件，里面包含
	   - `Color.kt`
	   - `Theme.kt`
	   - `Type.kt`
4. 把这些生成的文件复制到你项目的`ui.theme`文件夹，比如说`app\src\main\java\com\example\woof\ui\theme`
**一些代码解释**
生成的文件里面，你可能会看下以下代码
```
@Composable  
fun WoofTheme(  
    darkTheme: Boolean = isSystemInDarkTheme(),  
    // Dynamic color is available on Android 12+  
    dynamicColor: Boolean = false,  
    content: @Composable () -> Unit  
) {  
    val colorScheme = when {  
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {  
            val context = LocalContext.current  
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)  
        }  
  
        darkTheme -> DarkColors  
        else -> LightColors  
    }
```
1. `darkTheme`参数 表示是否要应用黑暗主题，默认情况下是自动检测手机的
2. `dynamicColor`参数表示是否启用动态颜色，如果开启的话，UI的颜色还会随着用户手机设置内的Wallpaper的变化而变化
### 2.6.2 形状
UI的component是按照下面三类大小来分类的
1. small
2. medium
3. large
> 可能后面会再细分，这里就略了

你可以在`\ui\theme\Shape.kt` 分别对不同尺寸的component设定统一的形状。
如下代码所示
```
val Shapes = Shapes(  
    small = RoundedCornerShape(50.dp),  
    medium = RoundedCornerShape(bottomStart = 16.dp, topEnd = 16.dp)  
)
```
小控件直接就是变成圆形。
这里的Shape变量会被Theme代码引用到，比如说
```
fun WoofTheme(/* remaining code*/){
	/* remaining code ....*/
	MaterialTheme(  
    colorScheme = colorScheme,  
    shapes = Shapes,   //used here
    typography = Typography,  
    content = content  
)
}
```
这样shape才会在UI里面生效

不过有些控件可能无法被识别是`small`还是`medium`
所以你可以手动指定
```
Image(  
    modifier = modifier  
        .size(dimensionResource(R.dimen.image_size))  
        .padding(dimensionResource(R.dimen.padding_small))  
        .clip(MaterialTheme.shapes.small),  // 声明使用small的shape
    painter = painterResource(dogIcon),  
    contentScale = ContentScale.Crop,  
    contentDescription = null  
)
```
不过内置的控件，比如说`Card`就已经是写好是`medium`了，所以你不需要手动指定Card的shape
自动会生效shape.kt里面的代码
### 2.6.3 应用主题
确定三个`Color.kt`,`Theme.kt`,`Type.kt`文件没问题后，可以在`MainActivity.kt`的`setContent` 应用该主题
```
class MainActivity : ComponentActivity() {  
    override fun onCreate(savedInstanceState: Bundle?) {  
        super.onCreate(savedInstanceState)  
        setContent {  
            WoofTheme {  // used here
                // A surface container using the 'background' color from the theme 
                Surface(  
                    modifier = Modifier.fillMaxSize()  
                ) {  
                    WoofApp()  
                }  
            }        }    }  
}

```

这样APP内的按钮，输入框的颜色都由这个Theme来决定，当然你可以手动在代码里面指定color
## 2.7 字体样式
可以自定义字体格式，大小，是否加粗等细节到文本中
1. 首先建立字体资源文件夹，在res文件夹下面新增`font` 作为`Android resource directory`
2. 在字体网站，比如说[https://fonts.google.com/](https://fonts.google.com/).，下载你需要的字体。
3. 把需要的字体拖到新建的font这个文件夹里面，注意文件名必须是小写，中间用`_`隔开
4. 在`ui.theme`的`Type.kt`加载你下载的字体文件，示例代码
```
val AbrilFatface = FontFamily(Font(R.font.abril_fatface_regular))  
  
val Montserrat =  
    FontFamily(Font(R.font.montserrat_regular), Font(R.font.montserrat_bold, FontWeight.Bold))
```
以上加载了三个字体文件，分别是
- `montserrat_regular.ttf`
- `montserrat_bold.ttf`
- `montserrat_regular.ttf`
值得注意的是，虽然montserrat_bold.ttf是粗体，但是Compose不知道，所以你得声明它是粗体
`Font(R.font.montserrat_bold, FontWeight.Bold))`

加载字体后，接下来就是把字体分配给不同用途和大小的文字类型了
如下所示
```
val Typography = Typography(  
    displayLarge = TextStyle(  
        fontFamily = AbrilFatface,  
        fontWeight = FontWeight.Normal,  
        fontSize = 36.sp  
    ),  
    displayMedium = TextStyle(  
        fontFamily = Montserrat,  
        fontSize = 20.sp,  
        fontWeight = FontWeight.Bold  
    ),  
    labelSmall = TextStyle(  
        fontFamily = Montserrat,  
        fontSize = 14.sp,  
        fontWeight = FontWeight.Bold  
    ),  
    bodyLarge = TextStyle(  
        fontFamily = Montserrat,  
        fontSize = 14.sp,  
        fontWeight = FontWeight.Normal  
    )  
)
```
值得注意的是，Typography变量也被Theme里面代码引用到，所以才能对UI里面生效
```
MaterialTheme(  
        colorScheme = colorScheme,  
        shapes = Shapes,  
        typography = Typography,  
        content = content  
    )  
}
```

最后一步，就是在代码里面指定Text是哪种类型，从而生效对应的字体
示例代码
```
Text(  
    text = stringResource(dogName),  
    style = MaterialTheme.typography.displayMedium,  
    modifier = Modifier.padding(top = dimensionResource(R.dimen.padding_small))  
)  
Text(  
    text = stringResource(R.string.years_old, dogAge),  
    style = MaterialTheme.typography.bodyLarge  
)
```


## 2.8 动画
### 2.8.1 折叠动画
就是常见的点击向下箭头，展开更多信息，只不过展开是动画。
实现起来90%的代码跟动画都没关系。
基本上就是
1. 想象展开时的UI是这么样的，把需要展开的内容放在合适的空间
2. 用remember状态位去记录这个UI应该是隐藏的还是展开的，用`IF`来决定UI是隐藏还是显示
3. 状态位用一个类按钮控件去触发状态，用户点击与否来改写这个状态位
4. 最后修改上级容器的modifier，由于UI隐藏或者展示，上级容器的大小会随之改变，通过`animateContentSize`来动画这个改变过程
伪代码如下
```
{  
    Column(  
        modifier = Modifier.animateContentSize(  
            animationSpec = spring(  
                dampingRatio = Spring.DampingRatioNoBouncy,  
                stiffness = Spring.StiffnessMedium  
            )  
        )  
    ) {  
        Row() {  
            ...content...
            DogItemButton(  
                expanded = expanded,  
                onClick = { expanded = !expanded },  
                modifier = Modifier  
            )  
        }  
        if (expanded) {  
            DogHobby(  
                dog.hobbies, modifier = Modifier.padding()  
            )  
        }  
    }  
}
@Composable  
fun DogItemButton(expanded: Boolean, onClick: () -> Unit, modifier: Modifier = Modifier) {  
    IconButton(onClick = onClick, modifier = modifier) {  
        Icon(  
            imageVector = if (expanded) Icons.Filled.ExpandLess  
            else Icons.Filled.ExpandMore,  
            contentDescription = null,  
        )  
    }  
}
@Composable  
@Composable  
fun DogHobby(hobbyID: Int, modifier: Modifier = Modifier) {  
    Column(modifier = modifier) {  
        Text("content")  
    }  
}
```
其中动画的代码是
```
modifier = Modifier.animateContentSize(  
    animationSpec = spring(  
        dampingRatio = Spring.DampingRatioNoBouncy, stiffness = Spring.StiffnessMedium  
    )  
)
```
1. dampingRatio：指定展开和收回时是否需要弹跳动画，就像弹簧一样
2. stiffness：就像弹簧的软和硬，当弹簧比较硬时，收缩过程会很快，这个就是指定这个速度的
### 2.8.2 渐变动画
就以颜色的渐变为例子
> 但其实它能做到的不止是颜色

当收缩时，对应的item颜色变成其他的颜色，而展开的，就变成另外的颜色
要做到这一点
1. 用`animateColorAsState`委托来声明一个目标颜色，就是要变成哪个颜色
2. 把这个颜色赋值给目然容器背景颜色，也就是modifier的`.background(color)`
伪代码
```
val color by animateColorAsState(  
    targetValue = if (expanded)  
        MaterialTheme.colorScheme.tertiaryContainer  
    else MaterialTheme.colorScheme.primaryContainer,  
)
Column(  
    modifier = Modifier.background(color)  
)
```
这过程可能看不出动画效果，你可以延迟这个变化过程
```
val color by animateColorAsState(
    targetValue = if (expanded)
        MaterialTheme.colorScheme.tertiaryContainer
    else
        MaterialTheme.colorScheme.primaryContainer,
    animationSpec = tween(
        durationMillis = 5000  //5 秒颜色才变化
    )
)
```
color的渐变颜色读取是通过一个类委托实现的，这就是委托的好处撒



## 2.9 术语介绍
1. composables：UI组件，它可能是Column，也可能是Row,
2. Compose: 声明式UI框架，也就是用代码来写UI
3. Composition: 当composables执行时，生成的UI界面结构
4. recomposition: 当app里面的state发生变化，Compose用最新的state重新执行相关的composables，这个过程就是recomposition

## 2.10 对话框
对话框是一个弹出框，让用户决策或者输入一个额外信息，一般来说它不会占满全屏，而且用户需要把对话框完成才能继续
代码示例
```
@Composable
private fun FinalScoreDialog(
   onPlayAgain: () -> Unit,
   modifier: Modifier = Modifier
) {
   val activity = (LocalContext.current as Activity)

   AlertDialog(
       onDismissRequest = {
           // Dismiss the dialog when the user clicks outside the dialog or on the back
           // button. If you want to disable that functionality, simply use an empty
           // onDismissRequest.
       },
       title = { Text(stringResource(R.string.congratulations)) },
       text = { Text(stringResource(R.string.you_scored, 0)) },
       modifier = modifier,
       dismissButton = {
           TextButton(
               onClick = {
                   activity.finish()
               }
           ) {
               Text(text = stringResource(R.string.exit))
           }
       },
       confirmButton = {
           TextButton(
               onClick = {
                   onPlayAgain()
               }
           ) {
               Text(text = stringResource(R.string.play_again))
           }
       }
   )
}
```
# 3 app的架构
一般推荐app的架构是
1. UI层：负责展示，和安卓API强依赖
2. 数据层：负责数据存储加载等，不应该和安卓API强依赖
UI层和数据层之间需要单向通信

3. UI层<-------数据层(拿数据展示)。
4. 数据层<----UI层(接受指令)
具体在代码层面上，是这样的
- `MainActivity.kt`:  主要放跟Activity有关的代码
- UI包：主要放Composable函数
## 3.1 UI层
UI层又可以细分下去
1. UI elements: 渲染数据到屏幕上(accept data and expose events)
2. State holder: 存储UI数据，把数据暴露给UI，处理APP逻辑。一个常见的State holder 就是`viewModel`
所以UI=UI elements+ UI state
建议UI的state设置为不可变，这样连写都不行，自然不会有并发问题。
当然除非数据的来源就是UI
### 3.1.1 `viewModel`
有remember和MutableState的存在，为什么还需要viewModel?
因为`remember和MutableState`和UI代码强耦合，没法把UI和数据分离开来。
所以`viewModel`横空出世
`viewModel`的功能
1. 可接受UI生成的事件，如点击时间
2. 可暴露出数据给UI使用

引入步骤
1. 加依赖`implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.6.1")`
2. 在UI包里面新加类，继承自viewModel
```
class GameViewModel : ViewModel() {
}
```

3. 添加数据类用于存储UI状态,for example
```
data class GameUiState(
   val currentScrambledWord: String = ""
)
```
4. GameViewModel添加UI状态的观察属性
```
private val _uiState = MutableStateFlow(GameUiState())
val uiState: StateFlow<GameUiState> = _uiState.asStateFlow() //可暴露给UI层
```
特别说明的是，
1. StateFlow是一个存储数据的容器，但是这个容器是可被观察的，当该容器的`value`属性发生变动时，它就会发送信号给UI工作流通知UI使其进行Ui更新。
2. 如果数据是需要反映到UI上的，就添加到`data class`,如果只是逻辑判断，不需要显示，就内置在`ViewModel`内


3. 实际在UI上使用
```
@Composable
fun GameScreen(viewModel: GameViewModel = viewModel()) {
....
}
```
GameScreen就是整个Activity的UI，让它从入口就增加一个viewmodel的参数
6. 取到GameUiState实例。因为在viewmodel里面，`uiState`是被StateFlow包裹起来的，直接使用StateFlow也行，但是太麻烦了，每次都要用StateFlow来引用到GameUiState，所以
```
val gameUiState by viewModel.uiState.collectAsState()
```
直接取到gameUiState，同时`by`仍然保留它的跟踪功能
然后你就可以在UI代码里面使用UI状态了

1. 比如说UI展示，传给composabe函数
```
GameLayout(  
    modifier = Modifier,  
    gameUiState.currentScrambledWord, // here
)
```
然后在GameLayout函数里面的Text组件显示
```
Text(  
    text = currentScrambledWord,   //here
    style = typography.displayMedium  
)
```
同时由于currentScrambledWords被观察的，所以GameViewModel里面一旦修改了这个值Ui就能自动更新
2. 把事件委托给GameViewModel，比如说下面这段代码
```
GameLayout(  
    onUserGuessChange = { viewModel.updateUserGuess(it) },   
)
```
onUserGuessChange就是TextField的一个onValueChange
同时在GameViewModel补上这个updateUserGuess的逻辑
3. viewModel里面的`_uiState`对应的data class改变的话这么写
```
_uiState.update { currentValue->  
    currentValue.copy(  
        isGuessedWordWrong = false,  
        currentScrambledWord = pickRandomWordAndShuffle(),  
        score = updatedScope  
    )  
}
```
这样用到data class显示的Ui都会同步更新
为什么不把`_uiState`里面的`data class`成员变量直接赋值，而是要update然后copy?
1. data class的变量是val，不可变
2. MutableStateFlow跟踪的是`_uiState`，只有它重新给值了才会有UI重组


# 4 测试

## 4.1 本地测试
本地测试不涉及UI，它是可以直接运行在PC, 测试代码工作正常与否
要对一个函数进行本地测试
1. 检查是否有junit依赖，如没有，add it `testImplementation("junit:junit:4.13.2")`
2. 确认这个函数是否是公开的，如果是私有的，首先得改为公开，请删除`private` 替换为`internal`(module 内可见)
3. 写上注解`@VisibleForTesting` 表示该函数的公开只是为了测试方便
4. 构建测试用例结构，在src文件夹里面新建一个test/java文件夹，然后再新增一个包，包名要和被测试函数包名一致
5. 新建一个测试类文件，比如说`TipCalculatorTests`
6. 写测试代码
```
@Test  
fun calculateTip_20PercentNoRoundup(){  
    val amount = 10.00  
    val tipPercent = 20.00  
    val expectedTip = NumberFormat.getCurrencyInstance().format(2)  
    val actualTip  = calculateTip(amount,tipPercent,false)  
    assertEquals(expectedTip,actualTip)  
  
}
```
如上面所示，它就是检测calculateTip的计算结构对不对

### viewmodel测试
虽然viewModel主要服务于UI，但实际它和UI不依赖，所以对它的测试属于本地测试
编些测试代码示例
1. 在本地文件夹。也就是test/java新增一个包，比如说`om.example.android.unscramble.ui.test`并添加对应的测试类比如说`GameViewModelTest`
2. 在该测试类下面声明一个viewModel的示例，比如说
   `private val viewModel = GameViewModel()`
3. 编些测试代码，示例如下
```
@Test  
fun gameViewModel_CorrectWordGuessed_ScoreUpdatedAndErrorFlagUnset() {  
    var uiState = viewModel.uiState.value  
    val correctWord = getUnscrambledWord(uiState.currentScrambledWord)  
    viewModel.updateUserGuess(correctWord)  
    viewModel.checkUserGuess()  
    uiState = viewModel.uiState.value  
    assertFalse(uiState.isGuessedWordWrong)  
    assertEquals(SCORE_AFTER_FIRST_CORRECT_ANSWER, uiState.score)  
}
```
值得一提的是，viewModel这个变量可以一直被多个测试函数所引用，而不会出现相互影响的问题
因为Junit每次执行一个单元测试，都是新建一个新的测试类过来
## 4.2 instrumentation test
需要运行在手机或者模拟器上，然后模拟用户操作来测试功能
测试代码结构跟本地测试有点像
1. 在`src`下面新建文件夹`androidTest/java.`
2. 在`java`下面新建和应用包一样的包名 比如说`com.example.tiptime`
3. 在上面测试的包名内新建一个测试类，比如说`TipUITests`
4. 在类里面创建一个变量
```
@get:Rule  
val composeTestRule = createComposeRule()
```
5. 在类里面写测试函数
```
@Test  
fun calculate_20_percent_tip() {  
    composeTestRule.setContent {  
        TipTimeTheme() {  
            TipTimeLayout()  
        }  
    }    composeTestRule.onNodeWithText("Bill Amount").performTextInput("10")  
    composeTestRule.onNodeWithText("Tip Percentage").performTextInput("20")  
    val expectedTip = NumberFormat.getCurrencyInstance().format(2)  
    composeTestRule.onNodeWithText("Tip Amount: $expectedTip").assertExists("No node with this text was found")  
}
```
知识点
1. 看上去跟本地测试代码一样，都是写`@Test`注解,不同的是，这次测试代码是写在`androidTest/java.`的，所以默认就会被认为是`instrumentation test`
2. 测试代码前面和一般app的正常代码一样，都是要写`setContent`的内容
3. 不同的是，当写完`setContent`的内容，我们就可以写正式的代码，其中需要注意的
    - `composeTestRule.onNodeWithText`可以根据文本查找对应的Composable
    - `performTextInput`: 可以模拟用户输入
    - `assertExists`: 判断函数接收者对应的`composable`是否存在，首先用预期的文本查找`composbale`,如果程序正常，这个`composable`应该是能找到的，如果找不到就说明程序有Bug
## 4.3 测试目标
1. 成功测试，就是测试正确数据是否能返回预期结果
2. 错误测试，非法输入，错误是否能正常处理
3. 边界测试，程序接受的输入达到允许的边界（开头或者结束），测试边界功能是否正常
## 4.4 单元测试原则
1. 专一：一个单元测试应该只关注一个方法，或者一个类，或者一个功能，而不是同时测试多个方法
2. 确定性：无论执行多少遍单元测试，没有修改代码的情况下，测试结果应该是一致的
3. 可理解：你的代码是给人看的，不是给神看的，最好一眼就能看出来你在干什么
4. 自动化：一个成熟的单元测试应该要学会自己完成测试的所有内容，不需要其他人的介入
5. 单元测试函数命名规范，例如`gameViewModel_CorrectWordGuessed_ScoreUpdatedAndErrorFlagUnset`
   - `gameViewModel`: 测试的功能在哪个类下
   - `CorrectWordGuessed` 测试的输入或者trigger是啥
   - `ScoreUpdatedAndErrorFlagUnset`： 预期的结果是什么？
## 测试覆盖率
1. 在测试类所属的文件右键选择`**Run ‘GameViewModelTest' with Coverage**.`
2. 当完成时，IDE右边会显示覆盖结果，如果有些文件没有显示，注意看下过滤器
3. 找到你想要测试的功能类，看看覆盖率是不是100%，如果没有，可以双击该功能类，代码左侧会显示对应的代码是否已覆盖测试
   - 绿色表示已覆盖测试
   - 粉色表示还没有
   
没必要追求100%的完整覆盖率，但是很低的覆盖率也不可取，这意味着你的代码有些没有进行单元测试过
# 5 概念
## 5.1 Activity的生命周期
Activity的生命周期指的是Activity从创建到死亡（安卓回收这个Activity的资源）的周期
不像动植物的生命周期，你只能走一个方向。
Activity生命周期不归DNA管，它可以在不同生命周期的节点上**反复横跳**。
那么它有哪些节点呢？
![前景图|362](<pic/2678d691f608762a_960.png>)
注意
1. Started是Activity已经在屏幕上了，但是用户还不能与之交互
2. Resume才是用户真正能交互的阶段
> Activity创建后就会正常的进入Resume阶段，但其实并没有什么可以Resume的

3. Destroy意味Activity已经可能被终止，其原因可能多样，包括
   - 长时间Activity在后台，被安卓系统以节电为由斩杀
   - Activity代码里面写了自杀代码`finish()`并执行了
   - 用户强制关闭
   - 其他情况，最终解释权在安卓系统
   - 手机状态改变，比如说切换为**横屏模式**或者语言改变（这种情况会自动Destroy然后再create）
# 6 事件钩子
不同生命周期节点的切换安卓系统会回调不同的接口，比如上图的`onCreate`，
其他事件驱动的钩子如下所示

| 事件                 | 钩子（执行顺序从上到下）                              | 何意味                  |
| ------------------ | ----------------------------------------- | -------------------- |
| APP运行时按返回键返回主菜单    | 1.`onPause`2.`onStop`                     | Activity进入后台         |
| 返回主菜单后又重新进入APP     | 1. `onRestart` 2 `onStart`  3. `onResume` | Activity进入前台         |
| 打开分享（app失去焦点但内容显示） | `onPasue`                                 | Activity失去焦点但是内容还是显示 |
| 取消分享（点击分享外的app区域）  | `onResume()`                              | APP重新获得焦点            |
特殊说明
1. `onRestart()`不会在每次Created到Started切换都会调，实际上，它只有在onStop调用后，Activity又恢复时才调用，
2.  `onCreate`只在Activity创建时，执行一遍，类似的情况还有`onDestroy`
3. `onPause()`调用时意味着Activity已经在屏幕上**失去焦点**，保持里面的代码轻量，否则可能UI会卡死，比如说来电通知可能会延迟
4. `onStop()` Activity在屏幕上**不可见**
5. `onDestroy()`: 在`onStop`之后调用
   

## 6.1 日志
可以在安卓APP里面写日志，然后通过Logcat那边看输出。
一个通用的实践是，在Activity.kt的类上面写常量
`private const val TAG = "MainActivity"`
然后在你需要写日志的地方
`Log.d(TAG,"onStart Called")`
这样在Logcat的过滤框里，就可以用
`package:mine tag=:MainActivity`
来筛选对应的日志了

Log里面用后面的.{letter}来表示日志等级
1. d: debug 日期
2. e: errors
3. v: 详细的日期
4. w: 警告
5. i: 一般性信息


# 7 图标
谈谈app的图标
因为安卓设备的屏幕大小不一，屏幕密度的区别也不相同，所以你需要为不同屏幕密度准备不同的app图标
**图标存放位置**
`app\src\main\res\mipmap-xxx`
1. `xxx`就是标识符，表示几种屏幕密度，可选的是
   - `mdpi` - resources for medium-density screens (~160 dpi)
   - `hdpi` - resources for high-density screens (~240 dpi)
   - `xhdpi` - resources for extra-high-density screens (~320 dpi)
   - `xxhdpi` - resources for extra-extra-high-density screens (~480 dpi)
   - `xxxhdpi` - resources for extra-extra-extra-high-density screens (~640 dpi)
   - `nodpi` - resources that are not meant to be scaled, regardless of the screen's pixel density
   - `anydpi` - resources that scale to any density
不过手机厂商未必会规定的生产这些标准尺寸的屏幕，可能会比这里面的表大一点或者小一点，安卓会自动选择接近的尺寸然后缩放的
一般来说，这些文件夹都包含两种图标
1.  `ic_launcher.webp` 方形图标
2. `ic_launcher_round.webp` 圆形图标
**自适配图标**

从安卓8开始，也就是API26, 安卓就开始支持自适配图标。
这意味着你的app图标可以拆成两部分
1. `Foreground`,也就是这个图标最主要的部分()
![前景图](<pic/Foreground .PNG>)
2. Background，也就是这个图标的背景部分
![背景图](pic/Background.PNG)
安卓通过将这两个元素整合，从而生成app的图标。
![前景图](<pic/icon.PNG>)
整合的描述放在
`\app\src\main\res\mipmap-anydpi-v26`
> v-26表示只当API版本等于或者高于26时才会启用

注意Foreground和Background有要求
1. 必须是108 dpi x 108 dpi

里面的文件示例如下

```
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">  
    <background android:drawable="@drawable/ic_launcher_background"/>  
    <foreground android:drawable="@drawable/ic_launcher_foreground"/>  
    <monochrome android:drawable="@drawable/ic_launcher_foreground" />  
</adaptive-icon>
```

**安全区**
icon可能会被安卓系统裁剪，而处在安全区内的就不会被裁剪。
一般来说，这个安全区的范围是一个圆形，直径是 66 dpi，在Foreground里。

**制作自己的图标**
1. 假设你的项目是新的，res下面没有minmap相关的文件夹，drawable也没有`ic_launcher_background`之类的文件
2. 保证你已经有了Foreground和Background文件
3. 点击资源管理器，选择导入`Image Assert`
4. 在**Foreground Layer**和**Background Layer**的path里面选择好对应的文件
5. 调整Resize的bar，直到图标有用的内容都在安全区内
6. 保持其他不变
   - **Icon Type:** Launcher Icons (Adaptive and Legacy)
   - **Name:** `ic_launcher`
1. 后面都是点击下一步，直接生成minmap相关的文件夹，drawable也有`ic_launcher_background`之类的文件了

# 8 Gradle
## 8.1 添加测试依赖
有些依赖，你只想在测试阶段用，而不想apk打包时，也把这个依赖打包进去
那么你可以这么写
```
dependencies {
    ...
    testImplementation("junit:junit:4.13.2")
}
```

## 8.2 统一版本号
有些依赖是属于一个大集团的，那么你只需要指定这个大集团的版本号，大集团下面的依赖的版本号就用填，也不用维护大量的版本号
示例
```
implementation(platform("androidx.compose:compose-bom:2023.08.00"))
implementation("androidx.compose.material3:material3")  
implementation("androidx.compose.ui:ui")  
implementation("androidx.compose.ui:ui-graphics")  
implementation("androidx.compose.ui:ui-tooling-preview")
```
