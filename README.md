<div align="center">

# C 语言程序设计 · 练习题库

**439 道题 · 12 章 · 42 个知识点组 · 完全离线**

[![Android](https://img.shields.io/badge/Android-5.0%2B-3DDC84?logo=android&logoColor=white)](#安装)
[![APK](https://img.shields.io/badge/APK-145%20KB-success)](#安装)
[![No Permission](https://img.shields.io/badge/权限-无%20·%20不联网-important)](#数据与隐私)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<img src="docs/screenshot.png" width="330" alt="C 语言程序设计练习题库截图">

</div>

---

## 这是什么

一份按教材章节编排的 C 语言练习题库：**439 道题，从"程序编译出哪几种文件"到"指针与数组的绕人写法"**，做进一个 145 KB 的 Android 应用里。

打开就能刷，不联网、不注册、没有广告。每道题标了题型（单选 / 判断 / 填空 / 程序题 / 简答）和难度（L1 入门 → L5 综合），做错的自动进错题本，收藏的重点题单独拎出来反复看。

## 功能

| 视图 | 说明 |
| --- | --- |
| **练习** | 章节 chip 一键切换 / 全部章节练习；按题型、难度、只看未做、只看收藏筛选；题干与关键字搜索；支持限时 60 题一套 |
| **答案速查** | 439 题答案集中对照，按章节、题型、只看错题筛选，适合考前扫一遍 |
| **知识点** | 各章考点与要点整理，题目做不动时先看这里 |
| **错题本** | 答错自动收录，做对后自动移出，可单独成卷重练 |
| **统计** | 已做、答对、正确率、章节进度条 |

其它：

- 单选 / 判断点选项即判分，填空与程序题走"先自己想 → 再展开答案"的模式，不容易被剧透
- 每题可 `☆ 收藏`，收藏题支持单独筛出来
- 深色 / 浅色主题（`◐`）、打印排版（`⎙`）
- 进度存 `localStorage`，换页、杀进程都不丢
- **不申请任何权限**，装完就是纯本地工具

## 题库构成

| 章 | 内容 | 题量 |
| --- | --- | --- |
| 第一章 | C 语言程序设计概述 | 28 |
| 第三章 | 数据类型、运算符和表达式 | 105 |
| 第四章 | 顺序程序设计 | 12 |
| 第五章 | 选择结构程序设计 | 53 |
| 第六章 | 循环结构 | 54 |
| 第七章 | 数组 | 70 |
| 第八章 | 函数 | 51 |
| 第九章 | 预处理命令 | 6 |
| 第十章 | 指针 | 36 |
| 第十一章 | 结构体和共用体 | 15 |
| 第十二章 | 位运算 | 1 |
| 第十三章 | 文件 | 8 |
| | **合计** | **439** |

> 章节编号沿用教材原书（第二章为算法基础，目前未单独成章收录），题量分布保持原书习题比例 —— 所以"数据类型"和"数组"两章特别厚，那本来就是最容易翻车的地方。

## 安装

1. 下载 [`apk/c-language-quiz-v1.0.1.apk`](apk/c-language-quiz-v1.0.1.apk)（145 KB）

> 也可以直接在 [Releases](https://github.com/zbzxqwq/c-language-quiz\README.md/releases) 页面下载最新安装包。
2. 手机上安装，允许"安装未知来源应用"
3. 打开即用，**无需联网**

要求 Android 5.0+（`minSdkVersion 21`，`targetSdkVersion 35`）。

## 在浏览器里直接跑

```bash
git clone https://github.com/zbzxqwq/c-language-quiz.git
cd c-language-quiz/app
python -m http.server 8000   # 或直接双击 index.html
```

纯静态单文件，没有任何构建步骤。

## 项目结构

```
.
├── app/
│   └── index.html              # 全部源码 + 题库（约 160 KB）
├── apk/
│   └── c-language-quiz-v1.0.1.apk
├── docs/
│   └── screenshot.png
├── LICENSE
└── README.md
```

## 技术实现

- **单文件、零依赖**：HTML + 原生 JS + 内联 CSS，没有 npm、没有打包器，改一行刷新即见效果。
- **题库内嵌**：`<script id="bank-data" type="application/json">` 里放 `{ total, chapters }`，
  结构为 `chapters[].groups[].qs[]`，每道题带 `id / t(题型) / d(难度) / q(题干) / a(答案) / e(解析)`，启动时拍平成 `QIDX` 与 `ALL` 两个索引供筛选和答题卡使用。
- **状态管理**：单个 `state` 对象 + `render()` 全量重绘；`localStorage` 键 `clang_bank_v1` 存答题记录、收藏、主题和上次所在章节。
- **防剧透交互**：文本类题目答案默认折叠，点开才显示，避免"一看答案就会、一做就废"。
- **Android 壳**：`WebView` 加载 `file:///android_asset/index.html`，开启 JS / DOM Storage / FileAccess 三项，无其它逻辑。
- **零权限**：manifest 中没有任何 `uses-permission`，物理上无法联网。

## 自己打包成 APK

把 `app/index.html` 放进 WebView 工程：

```java
public class MainActivity extends Activity {
    @Override protected void onCreate(Bundle b) {
        super.onCreate(b);
        WebView w = new WebView(this);
        WebSettings s = w.getSettings();
        s.setJavaScriptEnabled(true);
        s.setDomStorageEnabled(true);
        s.setAllowFileAccess(true);
        w.loadUrl("file:///android_asset/index.html");
        setContentView(w);
    }
}
```

想加自己的题：编辑 `index.html` 里 `bank-data` 的 JSON，`total` 记得同步改。

## 数据与隐私

- 无网络权限、无埋点、无账号、无广告。
- 记录只在本机 `localStorage`（`clang_bank_v1`），卸载即清空。

## 免责声明

- 题目整理自公开教材习题与个人笔记，**仅供学习交流**，不含任何官方真题原文的授权主张。
- 答案解析为个人理解，可能存在偏差，编程题在不同编译器（C89 / C99 / GCC / MSVC）下行为也可能不同，请以教材与编译器实际结果为准。
- 如有侵权，请提 Issue，会立即处理。

## 贡献

错题、错答案、想补章节，直接改 `app/index.html` 里的 JSON 提 PR 即可，不需要 Android 环境。

## License

[MIT](LICENSE) © 2026 石家乐 (zbzxqwq)
