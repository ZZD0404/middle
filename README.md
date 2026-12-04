# NotePad 记事本（移动软件开发期中实验）

基于 Android 官方早期 `NotePad` 示例（ContentProvider + SQLite）改造的记事本应用。在保留原有「笔记列表 / 新建 / 编辑 / 删除 / 标题修改 / 剪贴板粘贴」能力的基础上，完成了实验要求的**两项基本功能**（列表时间戳、笔记搜索）和**三项扩展功能**（列表排序、笔记分享导出、UI 美化），并补充了空状态提示等交互细节。

> 姓名 · 班级：钟至多 · 软件工程三班　｜　学号：`__________`
> 开发环境：Android Studio + Gradle 9.5.0 + AGP 8.13.2，JDK 17 及以上；截图取自 Pixel 10 Pro 模拟器（Android 17 / API 37）

---

## 一、功能一览

### 基本功能（必做）

| 实验要求 | 实现情况 | 关键实现位置 |
| --- | --- | --- |
| 笔记列表条目显示**时间戳** | ✅ 每条笔记标题下方显示 `yyyy-MM-dd HH:mm` 格式的修改时间 | `NotesList.java` 中 `ViewBinder` + `SimpleDateFormat` |
| **按标题或内容查询**笔记 | ✅ 顶部搜索框输入即实时过滤，标题或正文命中均可 | `NotesList.java` 中 `TextWatcher` + `LIKE` 语句 |

### 扩展功能（至少两项，本项目实现三项）

| 扩展功能 | 实现情况 | 关键实现位置 |
| --- | --- | --- |
| **笔记排序** | ✅ 支持按修改时间 / 创建时间 / 标题三种方式排序 | `NotesList.showSortDialog()` + `ORDER BY` |
| **笔记分享 / 导出** | ✅ 编辑页菜单一键调起系统分享面板，以纯文本导出「标题 + 正文」 | `NoteEditor.shareNote()` + `ACTION_SEND` |
| **UI 美化** | ✅ 靛蓝主题配色、圆角卡片列表、药丸形搜索框、护眼编辑区、空列表提示 | `colors.xml`、`bg_note_card.xml`、`bg_search.xml`、`noteslist.xml` |

---

## 二、界面截图

### 1. 笔记列表：标题 + 时间戳

列表以卡片形式展示笔记标题，下方灰字为最后一次修改时间，按修改时间倒序排列；顶部为实时搜索框。

![笔记列表](docs/screenshots/01-note-list.png)

### 2. 笔记搜索：按标题或内容过滤

在搜索框中输入关键字，光标未离开输入框列表即已刷新；匹配范围为「标题」或「正文」，无结果时显示「未找到匹配的笔记」。

![笔记搜索](docs/screenshots/02-search.png)

### 3. 笔记编辑界面

每行带横线的书写区（`LinedEditText`），正文区使用暖白底色并加大行距，长文本编辑更舒适；右上角菜单提供保存、删除、撤销与分享。

![笔记编辑](docs/screenshots/03-editor.png)

### 4. 笔记排序

点击菜单「排序方式」弹出单选对话框，可在「按修改时间 / 按创建时间 / 按标题」之间切换，选择后立即重新查询刷新列表。

![笔记排序](docs/screenshots/04-sort-dialog.png)

### 5. 分享 / 导出笔记

编辑页菜单「分享/导出笔记」会把笔记以纯文本（标题 + 空行 + 正文）交给系统分享面板，可发送到邮件、备忘录等任意应用，也可另存为文件。

![分享导出](docs/screenshots/05-share.png)

### 6. 空状态提示

没有任何笔记时给出引导文案「暂无笔记，点击右上角"新建笔记"开始记录」，避免空白页。

![空状态](docs/screenshots/06-empty.png)

---

## 三、技术实现

### 1. 数据层：ContentProvider + SQLite（沿用官方架构）

数据仍由 `NotePadProvider` 统一对外提供，底层是 `notes` 表，字段定义在 `NotePad.Notes` 契约类中：

| 字段 | 说明 |
| --- | --- |
| `_id` | 主键 |
| `title` | 笔记标题 |
| `note` | 笔记正文 |
| `created` | 创建时间（毫秒时间戳） |
| `modified` | 修改时间（毫秒时间戳） |

界面层不直接操作数据库，统一通过 `ContentResolver` 查询/更新，利用 Provider 的 `setNotificationUri` 实现数据变更后列表自动刷新。

### 2. 时间戳显示：SimpleCursorAdapter + ViewBinder

数据库里存的是 `long` 型毫秒数，直接绑定会显示成一串数字。这里给适配器注册 `ViewBinder`，在绑定 `text2` 时把毫秒值格式化为可读时间：

```java
private final SimpleDateFormat mDateFormat =
        new SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault());

mAdapter.setViewBinder(new SimpleCursorAdapter.ViewBinder() {
    @Override
    public boolean setViewValue(View view, Cursor cursor, int columnIndex) {
        if (view.getId() == R.id.text2) {
            long time = cursor.getLong(columnIndex);
            TextView tv = (TextView) view;
            tv.setText(time > 0 ? mDateFormat.format(new Date(time)) : "");
            return true;   // 已自行处理，跳过默认绑定
        }
        return false;
    }
});
```

条目布局 `noteslist_item.xml` 中 `@android:id/text1` 绑定标题、`@+id/text2` 绑定时间戳，两行纵向排列。

### 3. 搜索：TextWatcher + LIKE 模糊匹配

搜索框文本变化即触发 `requery()`，无需点击按钮；关键字为空时清空条件返回全部笔记，同时切换空列表文案：

```java
selection = NotePad.Notes.COLUMN_NAME_TITLE + " LIKE ? OR "
        + NotePad.Notes.COLUMN_NAME_NOTE + " LIKE ?";
selectionArgs = new String[] { "%" + keyword + "%", "%" + keyword + "%" };

Cursor cursor = getContentResolver().query(
        getIntent().getData(), PROJECTION, selection, selectionArgs, mSortOrder);
mAdapter.swapCursor(cursor);
```

搜索与排序共用同一条 `requery()` 通道，因此「先搜索再排序」「先排序再搜索」互不干扰。

### 4. 排序：AlertDialog 单选 + ORDER BY

三种排序条件预先定义好，对话框选择后只需替换 `mSortOrder` 再重新查询：

```java
private static final String SORT_MODIFIED = NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE + " DESC";
private static final String SORT_CREATED  = NotePad.Notes.COLUMN_NAME_CREATE_DATE + " DESC";
private static final String SORT_TITLE    = NotePad.Notes.COLUMN_NAME_TITLE + " COLLATE LOCALIZED ASC";
```

标题排序使用 `COLLATE LOCALIZED`，保证中文按拼音顺序而不是按 Unicode 码位排列。

### 5. 分享 / 导出：隐式 Intent

`NoteEditor` 新增菜单项 `menu_share`，点击后构造 `ACTION_SEND` 意图，用 `createChooser` 交给系统选择目标应用，无需申请任何存储权限：

```java
Intent send = new Intent(Intent.ACTION_SEND);
send.setType("text/plain");
// 标题已并入正文，不再额外设置 SUBJECT/TITLE，避免分享预览中标题重复出现
send.putExtra(Intent.EXTRA_TEXT, title + "\n\n" + body);
startActivity(Intent.createChooser(send, getString(R.string.share_title)));
```

### 6. UI 美化

- 统一色板 `colors.xml`：靛蓝主色 `#3F51B5`、浅灰背景 `#F2F3F7`、次级文字 `#8A909F`；
- 列表条目改为圆角白卡片（`bg_note_card.xml`，10dp 圆角 + 1dp 描边），去掉系统分割线，卡片间距 6dp；
- 搜索框做成 20dp 圆角药丸样式（`bg_search.xml`），左侧内嵌搜索图标；
- 编辑器 `note_editor.xml` 使用 `#FFFDF6` 暖白底、18sp 字号、6dp 行间距，减轻长文本阅读疲劳；
- 列表空态用 `@android:id/empty` 的 `TextView` 居中显示引导文案。

---

## 四、项目结构

```
middle/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/android/notepad/
│       │   ├── NotePad.java            # 数据契约（表名、列名、URI、MIME）
│       │   ├── NotePadProvider.java    # ContentProvider 实现（SQLite 增删改查）
│       │   ├── NotesList.java          # 笔记列表：时间戳、搜索、排序
│       │   ├── NoteEditor.java         # 笔记编辑：保存 / 撤销 / 删除 / 分享导出
│       │   ├── TitleEditor.java        # 标题编辑对话框
│       │   └── NotesLiveFolder.java    # 桌面动态文件夹（官方示例保留）
│       └── res/
│           ├── layout/noteslist.xml      # 搜索框 + 列表 + 空态
│           ├── layout/noteslist_item.xml # 标题 + 时间戳两行卡片
│           ├── layout/note_editor.xml    # 横线书写区
│           ├── drawable/bg_note_card.xml, bg_search.xml
│           └── values/colors.xml, strings.xml
├── docs/screenshots/                     # README 截图
├── build.gradle
├── settings.gradle
└── gradle/wrapper/
```

---

## 五、运行方式

**方式一：Android Studio**

1. `File → Open` 选择项目根目录，等待 Gradle Sync 完成；
2. 选择 API 21 及以上的模拟器或真机，点击 Run。

**方式二：命令行**

```bash
# 在项目根目录
./gradlew assembleDebug          # 产物：app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.example.android.notepad/.NotesList
```

构建参数：`compileSdk 34`、`minSdk 21`、`targetSdk 34`、Java 8 语法级别；无第三方依赖，无需配置签名。

---

## 六、遗留与可继续扩展的方向

- 搜索为 `LIKE` 全表扫描，笔记量很大时可改为 `FTS4` 虚拟表做全文索引；
- 分享目前是纯文本导出，可扩展为导出 `.txt` / `.md` 文件（`MediaStore` 或 SAF）；
- 可继续加入笔记分类/标签、待办清单、背景色自定义等实验建议中的其他功能。

---

## 七、参考

- NotePad 官方示例源码：<https://github.com/fjnu-cse/NotePad>
- NotePad 源码解析：<https://blog.csdn.net/llfjfz/article/details/67638499>
- Android 数据存储与 SQLite：<https://developer.android.google.cn/training/data-storage/sqlite>
- ContentProvider 基础：<https://developer.android.google.cn/training/data-storage/providers/content-provider-basics>