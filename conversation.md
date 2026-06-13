# 修复 HanziSimilarBs.buildContext() 数据源问题

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-49

---

**User**

HanziSimilarBs.buildContext()  中未设置  hanziSimilarListData  到 context，导致通过 Builder 自定义  hanziSimilarListData  后调用  similarList()  仍使用默认数据源。请补充  context.hanziSimilarListData(hanziSimilarListData)  的赋值。

**Assistant**

### Relevant Code Snippets
1. /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-49/src/main/java/com/github/houbb/nlp/hanzi/similar/bs/HanziSimilarBs.java:L1-L100
  — 找到了 HanziSimilarBs 类的定义及其 buildContext 方法，该方法用于构建上下文对象。
2. /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-49/src/main/java/com/github/houbb/nlp/hanzi/similar/bs/HanziSimilarBs.java:L100-L200
  — 继续读取 HanziSimilarBs 类中 buildContext 方法的实现细节。
3. /home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-49/src/main/java/com/github/houbb/nlp/hanzi/similar/bs/HanziSimilarBs.java:L200-L300
  — 检查类中是否还有其他与 buildContext 相关的实现或调用。

Let me also check the `HanziSimilarContext` class to verify it has the `hanziSimilarListData` setter method:


Let me also check if there are other places that use `hanziSimilarListData` from the context, particularly in the core `HanziSimilar` class:



Now I can see the issue clearly. The `buildContext()` method in `HanziSimilarBs` is missing the assignment of `hanziSimilarListData` to the context object. The `HanziSimilarContext` class already has the `hanziSimilarListData()` setter method, but it's not being called in `buildContext()`.

Let me fix this:



Now let me verify the fix compiles correctly. Let me check what build tool this project uses:





编译通过，修复完成。

## 修复说明

在 [HanziSimilarBs.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-49/src/main/java/com/github/houbb/nlp/hanzi/similar/bs/HanziSimilarBs.java) 的 `buildContext()` 方法中，补充了缺失的 `hanziSimilarListData` 赋值。

**修改位置**：[buildContext() 方法](file:///home/jiangyong/ws/bytedance/solo0601/JY-067/JY-067-49/src/main/java/com/github/houbb/nlp/hanzi/similar/bs/HanziSimilarBs.java#L285-L307)

**修改内容**：在 fluent 链式调用末尾新增了 `.hanziSimilarListData(hanziSimilarListData)`，确保通过 Builder 自定义的 `hanziSimilarListData` 能够正确设置到上下文中，与其他数据字段（如 `bihuashuData`、`jiegouData` 等）保持一致的设置逻辑。

---

