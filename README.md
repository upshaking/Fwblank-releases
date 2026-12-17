# Fwblank

一款可离线学习英语词汇的安卓应用。内置《综合教程上词汇表》998 个词条、《四级词汇表》6,293 个词条、《六级词汇表》5,673 个词条、《雅思词汇表》6,232 个词条和《托福词汇表》6,974 个词条。综合教程和四级每个词条都配有一道情境填空题；六级、雅思、托福中凡与这两套例句库词义对得上的词也可直接刷题和考试，其余词可先用刷词模式学习。学习记录保存在本机。

## 使用方法

- 在首页「继续学习」区域左右滑动任务卡，点卡片从上次暂停的位置继续。练习页顶部的模式标题旁有「›」，点它可直接切换到其他进行中的任务。在「我的 → 设置 → 继续任务前询问」可开启确认提示。
- 「我的」页支持多个本地账户，每个账户独立保存学习进度、任务和词库，点「本地账户」可以切换或新建账户。
- 「我的 → 备份与恢复」可以把所有本地账户和学习数据导出成 JSON 文件，换手机时把文件传到新手机后点「导入备份」即可恢复；桌面插件需要在新手机重新添加。
- 可把「Fwblank 继续任务」桌面插件加到手机桌面，并在添加时选定一个任务；之后点插件直接进入该任务继续学习。
- 自己新建的词库支持重命名、删除，以及移出单词和新增单词。
- 点「＋ 新建任务」选择模式。同一模式可以开多份任务，三种模式合计最多保留 10 个进行中的任务，每份独立保存进度。在「管理」里可以结束不需要的任务。七日复习有单独的入口，不占任务名额。
- **刷题模式**根据英文上下文四选一。作答后填回正确答案，显示句子译文、选项音标和按词性分组的释义，突出本题所用的词义。点喇叭可听发音，向左滑动或按「下一题」继续。
- **刷词模式**一个单词占一页，上下滑动切换下一个或上一个单词，显示音标、释义和双语例句；卡片下方可直接管理复习、收藏、偏门和本轮移出。点单词旁的喇叭播放读音。
- **模拟考试**按题数从系统词库、组合词库、教材单元和个人子词本随机抽题。交卷前可改选或跳题，交卷后可查看分数和逐题解析。
- 所有练习模式都支持长按单词查释义、管理七日复习、收藏、偏门和移出本轮；模拟考试作答期间也可以长按。点「×」、点卡片外或按系统返回键即可关闭。
- 今日复习刷完一轮后自动从头开始，直到第二天更新；当天做错的词会立即加入今日复习列表，并从次日起按七天复习计划计算。
- 在「词库 → 查词」输入英文单词、词形或短语即可离线搜索。总词库合并通用词典、教材、四级及个人导入的释义，输入前几个字母也可以选择匹配项。
- 教材题和四级题各自从本词表选取答案和干扰项。长按填回的答案时，弹窗仍只展示所属词表的释义。长按句中其他词时，弹窗会在总词库释义上方高亮「本句义」。同一句中的两个 bank 可以分别标为「银行」和「河岸」。旧任务继续保留已作答的选项顺序和选择记录，题干和译文使用当前题库。
- 首页显示每日英语金句和中文译文，下方的「学习洞察」显示近七天记录。在「我的」可以查看每日题量和正确率、整理收藏本、偏门本与删除本。
- 应用一启动就会检查 GitHub 上的新版本，也可以到「我的 → 设置 → 检查更新」手动检查。发现新版本后会强制更新：弹窗不能跳过，只能点「浏览器下载」或「备用镜像下载」交给系统浏览器下载 APK，或退出应用；覆盖安装后学习进度、本地账户和自定义词库都会保留。检查失败（比如没网）时仍可离线使用。

## 导入词表

在「词库」新建空白词库，或将词条导入系统词库或自定义词库。可粘贴词表或选择 TXT、CSV、TSV 文件。多行同词头会合并。用制表符分隔时，第二个词性起可把首列留空。

```text
apple,苹果
look after,照顾
glimmer,n.,微光
```

新词要用于刷题和考试，可在文件中按下面的表头提供双语例句。例句中原词只出现一次，也可以用八个下划线标出空位。建议把例句对应的义项单列一行。

```csv
word,pos,meaning,example,translation
raincoat,n.,雨衣,She put on a raincoat to keep her clothes dry in the storm.,她穿上雨衣以免衣服被暴雨淋湿。
```

没有匹配例句的自定义词可先用刷词模式学习。自定义例句没有内置的逐词标注，长按时会尝试从译文匹配词义。发音包以外的词依赖设备的离线英语语音，可能没有音标。

## 构建

使用 JDK 17 和 Android SDK 35。可从 Android Studio 同步并运行，也可在仓库根目录运行以下命令。

```sh
./gradlew :app:assembleDebug
```

Windows 下运行 `gradlew.bat :app:assembleDebug`。生成的 APK 位于 `app/build/outputs/apk/debug/app-debug.apk`，支持 Android 8.0 及以上版本。仓库的 Actions 构建也会提供 `Fwblank-debug` 制品。

使用 Python 3 核对题库覆盖率、词义标记、题干查词、音标和录音索引，并比对 APK 内的资源。

```sh
python tools/check-study-assets.py app/build/outputs/apk/debug/app-debug.apk
```

## 版本更新

安装包发布在 GitHub Releases。每个版本需要上传两个附件：

- `Fwblank-<版本号>.apk`：使用仓库同一份 `debug.keystore` 签名的安装包（覆盖安装才能保留数据）
- `update.json`：版本信息，应用优先通过国内加速通道 `https://gh-proxy.com/https://github.com/upshaking/Fwblank-releases/releases/latest/download/update.json` 读取，失败时自动尝试 jsDelivr 和 GitHub 直连
- 源码仓库 `upshaking/Fwblank` 保持私有；安装包和 `update.json` 单独发布在公开的 `upshaking/Fwblank-releases` 仓库，手机不登录 GitHub 也能下载更新

```json
{
  "versionCode": 12,
  "versionName": "1.7.2",
  "url": "https://gh-proxy.com/https://github.com/upshaking/Fwblank-releases/releases/latest/download/Fwblank-1.7.2.apk",
  "mirror": "https://github.com/upshaking/Fwblank-releases/releases/latest/download/Fwblank-1.7.2.apk",
  "notes": "更新内容说明"
}
```

`versionCode` 大于当前安装版本时应用会弹出不可跳过的强制更新弹窗，不更新无法继续使用。桌面插件、词库、本地账户备份和更新地址都在本机与 GitHub 之间工作，不需要自建服务器。

## 词表来源

综合教程词表由用户提供，六级和雅思词表来自用户整理的词表文件，托福词表按 ECDICT 的 `toefl` 标签筛选。四级词表、题干补充词典和总词库使用 ECDICT 释义，词目来源及授权见 [词表来源与许可](app/src/main/assets/cet4-attribution.txt)。通用词典索引含 769,032 个有中文释义的词条，包含词形和短语。可用 `python tools/build-dictionary.py ecdict.csv` 从源文件重建压缩词典。

内置例句的逐词标注保存在 `sentence-senses.tsv`。每行以填回答案后的完整英文句子开头，后续各列依次对应句中英文词，每列格式为 `原形=本句义`，原形与表面词相同时可留空。修改题库时请同步更新对应标注并运行资源校验。校验覆盖词表归属、标注位置和释义非空等结构条件，语义仍需结合上下文复核。

情境题库包括项目编写的例句和筛选后的 Princeton WordNet 3.0 例句。WordNet 的许可与署名随应用分发。 [WordNet 项目](https://wordnet.princeton.edu/) · [许可证](app/src/main/assets/wordnet-license.txt)

部分例句来自 [Tatoeba](https://tatoeba.org/en/downloads)，按 [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/) 改编，详见[逐句署名](app/src/main/assets/question-sources.tsv)和[处理说明](app/src/main/assets/question-credits.txt)。部分例句和译文借助 Qwen3-4B-Instruct-2507 和 [Argos Translate](https://data.argosopentech.com/argospm/v1/) 制作。题库经过自动校验和抽查，仍可能有用词或翻译偏差。

音标由 [CMUdict](app/src/main/assets/cmudict-license.txt) 音素转换，辅以 eSpeak NG 生成的音标和美式英语合成语音。部分干扰项使用 [LemmInflect](app/src/main/assets/lemminflect-license.txt) 生成相应的词形。
