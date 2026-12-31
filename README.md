# DeepDan 掼蛋

[English below](#english)

和 DeepDan 打掼蛋：一个自己学会打牌的 AI。在一台 Windows 电脑上打开牌桌，同一个 Wi-Fi 里的 iPad、手机和电脑都可以用浏览器加入，不用安装任何东西。

## 开始

1. 打开 [Releases](../../releases/latest)，在页面下方的 *Assets* 里下载 `DeepDan-…-windows.zip`（不是 *Source code*），**全部解压**。
2. 双击解压出来的 `DeepDan.exe`，不要把它单独移出文件夹。第一次启动要等一会儿，然后浏览器会自动打开牌桌。
3. 选择几个人玩、谁坐哪里，开始比赛。

黑色窗口要一直开着，关掉它牌桌就结束了。

- **Windows 提示“已保护你的电脑”？** 这个程序没有购买代码签名证书，所以会有这个提示。确认文件来自这里后，点“更多信息”，再点“仍要运行”。
- **Windows 问是否允许访问网络？** 想让别人加入就要允许，并选你正在用的网络类型（专用或公用）。只有自己玩可以不允许。
- **别人怎么加入？** 连同一个 Wi-Fi，用浏览器打开选座位页面上显示的地址。牌桌没有密码，请只在你信任的网络里使用。

## 有什么

- 出牌键在右侧单独放置。还贡时可以多选任意牌理牌，单选一张亮牌才能还贡。

- 从 2 打到 A 的完整比赛：进贡、还贡、抗贡、逢人配。
- 0 到 4 个真人，其余由 AI 来打。可选 DeepDan 2.6（默认）、2.5、2.4、2.3、2.2、2.1、1.0 和规则机器人。DeepDan 默认会多想几步，每手最多 5 秒；电脑比较慢时，可以在选座位时关掉。
- 提示、理牌分组、记牌器，以及两队牌力相近的发牌。
- 中文和英文。

打完的牌局（包括玩家名字）会存在 `DeepDan.exe` 旁边的 `games` 文件夹里，不会上传。不想保存，可以用 `DeepDan.exe --no-records` 启动。

需要 64 位 Windows 10 或 11。

## 许可

**仅限非商业使用。** DeepDan 从 2.1 起学习过 [DanLM](https://github.com/dashidhy/DanLM) 的判断。DanLM 采用 Apache License 2.0，并附加了非商业限制，因此本程序也只能用于非商业目的，见 `licences/DANLM-LICENSE.txt`。DeepDan 是独立的项目，与 DanLM 的作者没有关系。程序里还包含 Python 和 NumPy，它们的许可在 `licences` 文件夹里。

程序按现状提供，不作任何保证。

---

## English

Play 掼蛋 (Guandan) with and against DeepDan, an AI that taught itself much of the game. One Windows computer opens the table, and iPads, phones and computers on the same Wi-Fi join in their browser. They install nothing.

### Start

1. Open [Releases](../../releases/latest), download `DeepDan-…-windows.zip` under *Assets* (not *Source code*), and unpack **all of it**.
2. Double-click the unpacked `DeepDan.exe`, and keep it in its folder. The first start takes a while, then the table opens in your browser.
3. Choose how many people play and who sits where, and start the match.

Keep the black window open: closing it ends the game.

- **"Windows protected your PC"?** The program has no paid code signature, so Windows warns about it. If your file is from here, choose *More info*, then *Run anyway*.
- **Windows asks about the network?** Allow it if others should join, for the kind of network you are in (private or public). To play alone, you need not.
- **How do others join?** On the same Wi-Fi, they open the address shown where you choose the seats. There is no password, so use it only on a network you trust.

### What it has

- Whole matches from 2 to A, with tribute, return, refused tribute and wild cards.
- 0 to 4 people, and AIs in the other seats: DeepDan 2.6 (default), 2.5, 2.4, 2.3, 2.2, 2.1, 1.0 or a rule bot. DeepDan thinks ahead for up to 5 seconds a move. On a slow computer, you can turn that off where you choose the seats.
- Play sits on its own on the right. When returning tribute, group any cards, then select one bright card to return.
- Hints, groups to sort your hand, a card counter, and deals that give both teams about equally good cards.
- Chinese and English.

Finished rounds, with the players' names, are saved in the folder `games` beside `DeepDan.exe`. They are not sent anywhere. `DeepDan.exe --no-records` saves nothing.

It needs 64-bit Windows 10 or 11.

### Licence

**For non-commercial use only.** From 2.1 on, DeepDan has learned from the judgement of [DanLM](https://github.com/dashidhy/DanLM), which is under the Apache License 2.0 with a non-commercial restriction. So this program is for non-commercial use too: see `licences/DANLM-LICENSE.txt`. DeepDan is a separate project and not connected to DanLM's authors. The program also contains Python and NumPy, whose licences are in the folder `licences`.

It is provided as it is, without any warranty.
