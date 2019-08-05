以下是本文的主要内容：

修改简单的逻辑 - expression

跳过不想执行的语句 - thread jump

通过 Debug 修改 UI - recursiveDescription

### expression 的使用

在我们日常开发中，经常会碰到一些某些特定情况下出现 Bug 的问题，比如下面这段代码：

```
// Bug: 减操作错误，应该减一
if isAdd {
    count = count + 1
} else {
    count = count - 2
}
countLabel.text = "\(count)"
```

代码说明：

```
isAdd 是一个布尔值，我们通过这个布尔值来对count进行相应操作。
正常的需求是：如果isAdd是true我们则对count进行加一操作；
如果isAdd是false我们则对count进行减一的操作。
```

现在根据上下文isAdd的值为true，假如我们要测试为false的情况，我们可能会在项目中手动将isAdd设为false在重新运行项目验证修改的结果。那么我们如何在不用重新运行项目的情况下修改isAdd的值呢？答案就是 expression 了。

expression 有两种使用方式：

在 LLDB 中输入：每次都要输入

在断点中配置：只需输入一次

**在 LLDB 中的使用**
