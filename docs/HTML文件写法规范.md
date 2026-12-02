# HTML 文件写法规范

> 面向零基础。每条规则都写清"为什么"，配"错误写法 vs 正确写法"，最后给一个能直接跑起来的完整例子。
> 看完这一份，你就能独立写出一个结构清楚、不乱、别人也看得懂的网页。

---

## 第 0 步：先搞明白 HTML 是什么

用大白话说：

- **HTML = 网页的"骨架和内容"**。它决定"页面上有哪些东西"：一个标题、一段话、一张图、一个按钮。
- **CSS = 网页的"衣服和化妆"**。它决定"这些东西长什么样"：颜色、大小、位置、圆角。
- **JavaScript（简称 JS）= 网页的"动作和反应"**。它决定"点一下会发生什么"。

三者分工。HTML 里尽量不要塞样式和交互，就像盖房子不会把油漆刷在钢筋上。

一个 HTML 文件本质就是一个**纯文本文件**，只不过后缀是 `.html`。你用记事本写的 `.txt` 改个后缀也能变网页——所以它没有任何神秘之处，规则全靠约定。

---

## 第 1 步：从零写出第一个网页（5 分钟）

### 1. 新建文件

在文件夹里右键 → 新建 → 文本文档，把名字改成 `index.html`。

> 为什么叫 `index`？这是行业惯例，`index.html` 会被当作网站的默认首页。自己练习时叫什么都可以，但建议全用英文小写。

### 2. 用编辑器打开写内容

推荐 **VS Code**（免费）。不要用 Word，Word 会偷偷塞进去一堆格式代码，网页会坏掉。

### 3. 把下面内容粘进去，保存

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>我的第一个网页</title>
</head>
<body>
  <h1>你好，世界</h1>
  <p>这是我写的第一个网页。</p>
</body>
</html>
```

### 4. 双击这个文件

浏览器会打开它。如果显示"你好，世界"，恭喜，你已经会写 HTML 了。

### 5. 改完看不到变化？

按 `Ctrl + F5` 强制刷新。浏览器有缓存，普通刷新有时不生效，这是新手最容易怀疑人生的一步。

---

## 第 2 步：逐行看懂骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>页面标题</title>
  <meta name="description" content="一句话说明这页做什么">
  <link rel="stylesheet" href="css/main.css">
</head>
<body>
  <header>...</header>
  <main>...</section>
  </main>
  <footer>...</footer>
  <script src="js/main.js" defer></script>
</body>
</html>
```

逐行解释：

| 代码 | 作用 | 不写会怎样 |
| --- | --- | --- |
| `<!DOCTYPE html>` | 告诉浏览器"这是新版 HTML" | 浏览器进入兼容模式，某些效果会怪 |
| `<html lang="zh-CN">` | 页面语言是简体中文 | 浏览器翻译功能误判、朗读发音错 |
| `<head>` | 装"给浏览器看的信息"，用户看不见 | — |
| `<meta charset="utf-8">` | 声明文字编码 | **中文变乱码**，最高频事故 |
| `<meta name="viewport" ...>` | 手机上按真实宽度显示 | 手机上整页缩成一小块，字小到看不清 |
| `<title>` | 浏览器标签页上的名字 | 标签页显示文件名或 `Untitled` |
| `<meta name="description">` | 搜索引擎/分享时显示的一句话 | 分享链接时没有摘要 |
| `<link rel="stylesheet">` | 引入外部 CSS 文件 | 页面没有任何样式 |
| `<body>` | 装"用户看得见的内容" | 内容不显示 |

记住一句话：**`<head>` 里是给机器看的，`<body>` 里是给人看的。**

---

## 第 3 步：常用标签速查（附使用场景）

### 文字类

```html
<h1>一级标题</h1>          <!-- 一页只用一个，最重要的标题 -->
<h2>二级标题</h2>          <!-- 章节标题 -->
<h3>三级标题</h3>          <!-- 小节标题 -->
<p>这是一个段落。</p>       <!-- 一段话，最常用 -->
<strong>重要内容</strong>   <!-- 加粗，表示"重要" -->
<em>强调内容</em>           <!-- 斜体，表示"强调语气" -->
<br>                        <!-- 换行，只在不换不行时用 -->
```

**新手的两个高频误区：**

错误：用 `<br>` 来制造段落间距。

```html
<p>第一段</p>
<br><br><br>
<p>第二段</p>
```

正确：间距是"样式"的事，交给 CSS。

```html
<p>第一段</p>
<p>第二段</p>
```

```css
p { margin-bottom: 20px; }
```

错误：为了字号大就用 `<h1>` 一页堆五个。

正确：标题层级照内容逻辑走，字号用 CSS 改。

### 列表类

```html
<!-- 无序列表：并列关系，显示成圆点 -->
<ul>
  <li>苹果</li>
  <li>香蕉</li>
</ul>

<!-- 有序列表：有先后顺序，显示成 1. 2. 3. -->
<ol>
  <li>打开文件</li>
  <li>修改内容</li>
  <li>保存</li>
</ol>
```

判断标准：**这几项换顺序会不会影响意思？** 会 → `ol`，不会 → `ul`。

### 链接与图片

```html
<!-- 链接：a 是 anchor（锚）的缩写 -->
<a href="https://www.example.com">点我去示例网站</a>

<!-- 跳到本页某个位置 -->
<a href="#section-2">跳到第二章节</a>

<!-- 图片 -->
<img src="img/cat.jpg" alt="一只橘猫趴在窗台上" width="400">
```

三个必须知道的点：

1. **`alt` 必须有。** 图片加载失败时会显示这段文字；盲人用读屏软件也靠它。纯装饰图写 `alt=""`。
2. **`src` 是路径。** 写错了就是一张裂图，这是新手最常见的"图片显示不出来"原因。
3. **图片别写死宽高两个值。** 只写 `width`，高度自动等比缩放，否则会拉变形。

### 结构类（语义化标签）

```html
<header>网站头部：logo、导航</header>
<nav>导航菜单</nav>
<main>页面的主体内容，一个页面只有一个</main>
<section>一个内容区块，比如"关于我"</section>
<article>一篇独立完整的内容，比如一篇文章、一条帖子</article>
<aside>侧边栏、补充信息</aside>
<footer>页脚：版权、联系方式</footer>
```

这些标签**显示效果跟 `<div>` 一模一样**，区别在于"含义"。

错误：整页全是 div。

```html
<div>
  <div>我的网站</div>
  <div>首页 关于 联系</div>
</div>
<div>
  <div>最新文章</div>
</div>
```

正确：

```html
<header>
  <h1>我的网站</h1>
  <nav>首页 关于 联系</nav>
</header>
<main>
  <section>
    <h2>最新文章</h2>
  </section>
</main>
```

**为什么要语义化？** 三个实际好处：

- 搜索引擎能看懂哪部分是正文，收录更好；
- 读屏软件能跳读"直接去主体内容"；
- 三个月后你自己回头看，一眼知道每块是干嘛的。

### 表格（只在需要表格时用）

```html
<table>
  <thead>
    <tr><th>课程</th><th>成绩</th></tr>
  </thead>
  <tbody>
    <tr><td>高数</td><td>92</td></tr>
    <tr><td>英语</td><td>88</td></tr>
  </tbody>
</table>
```

不要在表格里塞布局（把表格当排版工具是 20 年前的做法，现在会被当成错误示范）。

---

## 第 4 步：属性怎么写

属性就是标签上的"设置项"，写在标签名后面：

```html
<img src="cat.jpg" alt="橘猫" class="photo" id="main-photo">
```

四条硬规矩：

1. **值一律用双引号包起来。** `alt="橘猫"`，不要 `alt=橘猫`。
2. **属性名小写。**
3. **`class` 可以写多个，用空格分隔**：`class="card card-large"`。`id` 全页只能有一个同名。
4. **`class` 用来给 CSS 定位，`id` 尽量少用**（`id` 权限太大，容易打架）。

补充一句：`class` 是"分类标签"，一个元素可以贴多个；`id` 是"身份证号"，全页唯一。

---

## 第 5 步：CSS 怎么写（三种放法）

### 放法一：外部文件（推荐）

新建 `css/main.css`，在 HTML 的 `<head>` 里引：

```html
<link rel="stylesheet" href="css/main.css">
```

```css
/* main.css */
body {
  font-family: system-ui, "Microsoft YaHei", sans-serif;
  line-height: 1.6;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}
```

优点：一个 CSS 管十个页面，改一处全站生效。

### 放法二：内部样式（单页临时用）

```html
<head>
  <style>
    h1 { color: #333; }
  </style>
</head>
```

### 放法三：行内样式（尽量别用）

```html
<p style="color: red;">红字</p>
```

行内样式优先级最高，改起来最麻烦，样式一多就失控。**除非是临时测试，否则不要写。**

### 选择器：怎么"选中"元素

```css
p { }            /* 选中所有段落 */
.card { }        /* 选中 class="card" 的元素，前面加点 */
#header { }      /* 选中 id="header" 的元素，前面加井号 */
.card p { }      /* 选中 .card 里面的所有段落，用空格表示"里面" */
.card:hover { }  /* 鼠标移上去时 */
```

### 盒模型：新手必须理解的一层

每个元素都是一个"盒子"，从里到外四层：

```text
内容 content
  ↑ padding 内边距（内容到边框的距离，盒子变大）
    ↑ border 边框
      ↑ margin 外边距（盒子和其他盒子的距离）
```

默认情况下 `padding` 会让盒子变大，尺寸算不清。所以每个项目开头都写这一句：

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

意思是"width 包含 padding 和 border"，量尺寸就直观了。

### 居中：最实用的两行

```css
/* 让整个内容区在页面中水平居中 */
.container {
  max-width: 900px;
  margin: 0 auto;   /* 上下 0，左右自动 → 水平居中 */
}
```

### 简单布局：flex

```css
.row {
  display: flex;          /* 变成弹性盒子 */
  gap: 16px;              /* 子元素之间留 16px 空隙 */
  align-items: center;    /* 垂直方向居中对齐 */
  justify-content: space-between;  /* 水平方向两端对齐 */
  flex-wrap: wrap;        /* 放不下就换行 */
}
```

`display: flex` 能解决 90% 的"怎么横着排"问题，比浮动（`float`）和绝对定位靠谱得多。**新手别一上来学 `float` 和 `position: absolute`，容易把页面搞塌。**

### 响应式：手机上别崩

```css
/* 默认写手机优先的样式，再用媒体查询放大 */
@media (min-width: 768px) {
  .row { gap: 24px; }
}
```

或者反向写法：

```css
@media (max-width: 768px) {
  .row { flex-direction: column; }  /* 手机上竖着排 */
}
```

测试方法：浏览器按 `F12` → 点左上角的手机图标 → 拖动宽度看效果。**375px 是 iPhone 常见宽度，重点测这个值。**

---

## 第 6 步：JS 怎么引入

```html
<body>
  ...内容...
  <script src="js/main.js" defer></script>
</body>
```

三个关键点：

1. **放在 `</body>` 前面。** 放 `<head>` 里会阻塞页面渲染，用户会看到白屏。
2. **加 `defer`。** 意思是"页面解析完再执行"，这样脚本里能拿到所有元素。
3. **不加 `defer` 时，脚本在 `<head>` 里跑会找不到元素**，因为元素还没生成。这就是新手"`null` 报错"的头号原因。

写法对比：

错误：

```html
<button onclick="alert('hi')">点我</button>
```

正确：

```html
<button id="btn">点我</button>
<script>
  const btn = document.getElementById('btn');
  btn.addEventListener('click', () => {
    alert('hi');
  });
</script>
```

为什么不用 `onclick`？因为一个元素只能绑一个 `onclick`，而 `addEventListener` 能绑多个，还能随时解绑，改代码也不用翻 HTML。

---

## 第 7 步：路径怎么写

路径写错 = 图片裂、样式丢、脚本不跑。分三种：

| 写法 | 含义 | 例子 |
| --- | --- | --- |
| `img/cat.jpg` | 相对当前 HTML 文件，往下的 `img` 文件夹 | 同目录的子文件夹 |
| `./img/cat.jpg` | 同上，`./` 表示"当前目录"，写不写都行 | 推荐写，更明确 |
| `../img/cat.jpg` | 往**上**退一层，再进 `img` | HTML 在子文件夹里时 |
| `/img/cat.jpg` | 从网站根目录开始 | 只在有服务器时可靠 |
| `https://...` | 完整网址 | 引用别人的图片 |

**排错口诀**：图片不出来 → 先看浏览器控制台（`F12` → Console）有没有 404，再看路径大小写。**Linux 服务器区分大小写，Windows 不区分**，本地好好的传上去就裂，很多时候就是 `Cat.jpg` 写成了 `cat.jpg`。

### 双击打开 vs 起服务器

- 双击打开时地址是 `file:///C:/...`，这是"本地文件模式"。
- 这个模式下，**模块化 `import`、`fetch` 读取本地文件、部分字体和跨域请求会被浏览器直接拦掉**，报 CORS 错误。
- 这时在文件夹里开个终端，跑：

```bash
python -m http.server 8000
```

然后浏览器访问 `http://localhost:8000`。需要跑接口、模块化代码时，一律用这个方式。

---

## 第 8 步：新手最常踩的 10 个坑

| # | 错误做法 | 为什么错 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 不写 `<meta charset="utf-8">` | 中文全变乱码 | 第一行就写 |
| 2 | 用 Word 编辑 `.html` | 混入大量不可见格式代码 | 用 VS Code / 记事本 |
| 3 | 标签不闭合，`<p>` 套 `<p>` | 浏览器自动"猜"结构，结果和你想的不一样 | 成对写，写完立刻检查 |
| 4 | 用 `<br>` 堆间距 | 间距应由 CSS 控制 | 用 `margin` / `gap` |
| 5 | 一页多个 `<h1>` | 破坏标题层级，SEO 和读屏都受影响 | 只留一个 `<h1>` |
| 6 | 图片没写 `alt` | 加载失败一片空白，无障碍不达标 | 每张图都写 |
| 7 | 行内 `style=` 满天飞 | 改一处要翻十个文件 | 统一进 CSS |
| 8 | 用 `float` 做布局 | 需要大量清除浮动，容易塌 | 用 `flex` / `grid` |
| 9 | `<script>` 放 `<head>` 且不加 `defer` | 找不到 DOM，报 `null` | 放尾部 + `defer` |
| 10 | 改完不刷新 / 只看缓存 | 以为代码没生效 | `Ctrl + F5` 强刷 |

---

## 第 9 步：一个完整可运行的小例子

把下面三个文件放在同一个文件夹里，双击 `index.html` 就能看到效果。

### 目录结构

```text
my-page/
├── index.html
├── css/
│   └── main.css
└── js/
    └── main.js
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>我的个人主页</title>
  <meta name="description" content="一个用 HTML 写的个人介绍页">
  <link rel="stylesheet" href="css/main.css">
</head>
<body>
  <header class="site-header">
    <h1>小明的主页</h1>
    <nav>
      <a href="#about">关于</a>
      <a href="#works">作品</a>
      <a href="#contact">联系</a>
    </nav>
  </header>

  <main>
    <section id="about">
      <h2>关于我</h2>
      <p>物联网专业大三学生，喜欢折腾键盘和写点小代码。</p>
      <img src="img/avatar.jpg" alt="我的头像" class="avatar">
    </section>

    <section id="works">
      <h2>作品</h2>
      <ul class="work-list">
        <li>温湿度监测小系统</li>
        <li>宿舍自习室占用查询页</li>
        <li>键帽配色生成器</li>
      </ul>
    </section>

    <section id="contact">
      <h2>联系</h2>
      <p>邮箱：<a href="mailto:hello@example.com">hello@example.com</a></p>
      <button id="like-btn" type="button">点个赞</button>
      <p id="like-count">已点赞 0 次</p>
    </section>
  </main>

  <footer>
    <p>© 2026 小明。用 HTML 手工打造。</p>
  </footer>

  <script src="js/main.js" defer></script>
</body>
</html>
```

### `css/main.css`

```css
*, *::before, *::after {
  box-sizing: border-box;
}

body {
  font-family: system-ui, "Microsoft YaHei", sans-serif;
  line-height: 1.7;
  color: #222;
  max-width: 860px;
  margin: 0 auto;
  padding: 24px 20px 60px;
  background: #fafafa;
}

.site-header {
  border-bottom: 2px solid #e5e5e5;
  padding-bottom: 16px;
  margin-bottom: 32px;
}

.site-header h1 {
  margin: 0 0 12px;
  font-size: 1.9rem;
}

nav {
  display: flex;
  gap: 20px;
}

nav a {
  color: #0b6bcb;
  text-decoration: none;
}

nav a:hover {
  text-decoration: underline;
}

section {
  margin-bottom: 40px;
}

section h2 {
  font-size: 1.3rem;
  border-left: 4px solid #0b6bcb;
  padding-left: 10px;
  margin-bottom: 16px;
}

p {
  margin: 0 0 16px;
}

.avatar {
  width: 120px;
  border-radius: 50%;
}

.work-list li {
  margin-bottom: 8px;
}

button {
  padding: 8px 18px;
  font-size: 1rem;
  border: 1px solid #0b6bcb;
  background: #fff;
  color: #0b6bcb;
  border-radius: 6px;
  cursor: pointer;
}

button:hover {
  background: #0b6bcb;
  color: #fff;
}

footer {
  border-top: 1px solid #e5e5e5;
  padding-top: 16px;
  font-size: 0.9rem;
  color: #777;
}

@media (max-width: 600px) {
  .site-header h1 { font-size: 1.5rem; }
  nav { flex-direction: column; gap: 8px; }
  .avatar { width: 80px; }
}
```

### `js/main.js`

```js
const btn = document.getElementById('like-btn');
const countEl = document.getElementById('like-count');

let count = 0;

btn.addEventListener('click', () => {
  count += 1;
  countEl.textContent = `已点赞 ${count} 次`;
});
```

要注意的细节：`img/avatar.jpg` 这张图你没有的话，会显示一个裂图 + `alt` 文字，**这不影响其他效果**，正好可以验证 `alt` 的作用。

---

## 第 10 步：写完自检清单

发布或交作业前，逐条打勾：

1. `F12` 打开控制台，**没有任何红色报错**。
2. `F12` → Network 里**没有红色的 404**（这说明路径全对）。
3. 拖到 375px 宽，**没有横向滚动条**（有就说明某个元素撑宽了）。
4. 把浏览器窗口拉到很窄，文字**没有被裁掉或重叠**。
5. 关掉 CSS（或断网）后，内容**仍然能读懂**，说明结构没依赖样式。
6. 键盘按 `Tab` 键能**依次走完所有链接和按钮**，且看得见焦点框。
7. 每张图片都有 `alt`，每个 `<a>` 都有真实可用的 `href`。
8. 一页只有一个 `<h1>`，标题层级没有跳级（h1 → h3）。
9. 至少用 Chrome 和 Edge 各打开一次。
10. 文件名、文件夹名**全是英文小写**，没有空格和中文。

---

## 附：学习顺序建议

别一上来啃框架，按这个顺序走最省力：

1. **HTML 常用标签**（本文第 3 步）—— 1 天
2. **CSS 选择器 + 盒模型 + flex**（第 5 步）—— 3～5 天
3. **响应式媒体查询** —— 1 天
4. **JS 基础：变量、函数、事件、DOM**（第 6 步）—— 1 周
5. 做一个完整小项目（本文第 9 步那类）—— 练手
6. 之后再考虑 Vue / React 等框架

查文档就去 **MDN Web Docs**（中文版齐全），比任何教程都权威。遇到报错，先把报错原文复制去搜。

---

## 一句话总结

> **结构交给语义标签，样子交给 CSS，动作交给 JS；路径写对，编码写对，刷新记得强刷。**
