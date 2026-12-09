# 唐新民 AI 字幕

YouTube 頻道 [@minmingtarng](https://www.youtube.com/@minmingtarng) 影片的繁體中文 SRT 字幕，以及由字幕蒸餾出的唐新民說話風格 skill。

<p align="center">
  <a href="https://idata.setn.com/portal/personal/news-id/1901967"><img src="https://attach.setn.com/newsimages/2022/11/15/3919887-XXL.jpg" width="32%" alt="唐新民於 2022 臺北市長公辦政見發表會舉著圖表"></a>
  <a href="https://www.youtube.com/watch?v=fvS3qGJ6jV0"><img src="https://i.ytimg.com/vi/fvS3qGJ6jV0/hq720.jpg" width="32%" alt="推背圖：相將玉兔聖人出 紫薇星明唐新民"></a>
  <a href="https://www.youtube.com/watch?v=1GE1hyf3KfQ"><img src="https://i.ytimg.com/vi/1GE1hyf3KfQ/hq720.jpg" width="32%" alt="玉兔金雞會：金雞鄭麗文徵召玉兔唐新民出戰 2028 總統"></a>
</p>

左：2022 臺北市長公辦政見發表會，唐新民舉著圖表說明（[三立新聞](https://idata.setn.com/portal/personal/news-id/1901967)）。中：招牌預言圖表「[推背圖]相將玉兔聖人出 紫薇星明唐新民」（[原影片](https://www.youtube.com/watch?v=fvS3qGJ6jV0)）。右：「[玉兔金雞會]金雞鄭麗文 徵召 玉兔唐新民 代表國民黨出戰2028總統」（[原影片](https://www.youtube.com/watch?v=1GE1hyf3KfQ)）。圖片版權屬原出處，本 repo 僅外連嵌入。

- 產生方式：本機 Whisper（faster-whisper large-v3-turbo）轉錄，轉台灣繁體並以頻道專名詞表校對
- 字幕為 AI 轉錄，可能有誤聽與專有名詞錯誤，引用前請對照原影片
- 進度：152 / 236 支（持續補齊中）

## 唐新民風格 Skill

`skill/minmingtarng/` 是由上述字幕蒸餾出的唐新民說話風格 skill（第二版，2026-12-09 再次蒸餾自 111 支快照、去重後 76 支獨立語料、7,485 句）：
- `skill/minmingtarng/SKILL.md`：使用規則與核心風格（自包含）
- `skill/minmingtarng/references/persona.md`：完整風格檔案、詞頻統計與範例原話出處
- 產出為 AI 風格模仿、非本人發言；含輕／中／重／特重強度分級、改寫模式與範例（改寫預設特重），236 支字幕完成後將再蒸餾

## 字幕清單

- [2026 台北市長 唐明新民 新民黨下任黨主席 復興社社長 中华尚族 斯人斬其 反其復明 中华明国  競選總部主任 新民黨主席 宋楚瑜 外反共產 内抗共濟 競選總部首席顧問 張俊宏 競選總部總幹事 三](https://www.youtube.com/watch?v=npL1RLvg0Oo) — `subtitles/2026 台北市長 唐明新民 新民黨下任黨主席 復興社社長 中华尚族 斯人斬其 反其復明 中华明国 競選總部主任 新民黨主席 宋楚瑜 外反共產 内抗共濟 競選總 [npL1RLvg0Oo].srt`
- [2026 東方聖人唐明新民 恭请 易學智慧作者 大力協助 邀請 白沙屯三媽祖遶境台北 為東方聖人參選台北市長 救大屯火山 岩漿發電AI台灣 助選 - 東方聖人出身中原明皇唐堯世家 根據皇家尚學九五含章](https://www.youtube.com/watch?v=KS6uosvskGQ) — `subtitles/2026 東方聖人唐明新民 恭请 易學智慧作者 大力協助 邀請 白沙屯三媽祖遶境台北 為東方聖人參選台北市長 救大屯火山 岩漿發電AI台灣 助選 - 東方聖人出 [KS6uosvskGQ].srt`
- [2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安](https://www.youtube.com/watch?v=VJy6jdlwDgs) — `subtitles/2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安 [VJy6jdlwDgs].srt`
- [2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安 神鬼交鋒共濟會 沉人白洋沈伯洋   元濟會PK共濟會   懸崖勒仆馬PuMa  陣前換將臣唐明](https://www.youtube.com/watch?v=JcwPTh7EJwU) — `subtitles/2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安 神鬼交鋒共濟會 沉人白洋沈伯洋 元濟會PK共濟會 懸崖勒仆 [JcwPTh7EJwU].srt`
- [2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安-2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋PK國民黨假冒蔣孫郭萬安](https://www.youtube.com/watch?v=geYYw_payCw) — `subtitles/2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安-2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨 [geYYw_payCw].srt`
- [2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安-2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK國民黨假冒蔣孫郭萬安](https://www.youtube.com/watch?v=rHcxZBtynok) — `subtitles/2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安-2026台北市長三角督-三勢盟聖人天子唐明民 PK 民進黨 [rHcxZBtynok].srt`
- [2026台北市長三角督-唐新民 沈伯洋 蔣萬安-MEGA 紫薇聖人唐新民Make East Greater Again台北市長競選總部主委張俊宏委員 榮譽主委宋楚瑜主席 白沙屯三媽祖 南皇北習皇習會](https://www.youtube.com/watch?v=gtIBOX8N14U) — `subtitles/2026台北市長三角督-唐新民 沈伯洋 蔣萬安-MEGA 紫薇聖人唐新民Make East Greater Again台北市長競選總部主委張俊宏委員 榮譽主委宋 [gtIBOX8N14U].srt`
- [2026台北市長大選舉大勝利  上皇明德治天下 台北上京五都首 東南西北上京壇](https://www.youtube.com/watch?v=IC2g7CZMzTg) — `subtitles/2026台北市長大選舉大勝利 上皇明德治天下 台北上京五都首 東南西北上京壇 [IC2g7CZMzTg].srt`
- [2026台北市長大選舉大勝利  上皇明德治天下 台北上京五都首 東南西北上京壇](https://www.youtube.com/watch?v=pXI8y2gatqM) — `subtitles/2026台北市長大選舉大勝利 上皇明德治天下 台北上京五都首 東南西北上京壇 [pXI8y2gatqM].srt`
- [Disclub Golf 運動 與 傳統 Golf 運動 可以在 傳統 Golf 場地 同場競技比賽](https://www.youtube.com/watch?v=30XaK9jZAq8) — `subtitles/Disclub Golf 運動 與 傳統 Golf 運動 可以在 傳統 Golf 場地 同場競技比賽 [30XaK9jZAq8].srt`
- [The Grandest Demo Show of the true and real Golf  美國加州矽谷 舉辦 炎運會 進場表演儀式](https://www.youtube.com/watch?v=q5hZZpMYxUo) — `subtitles/The Grandest Demo Show of the true and real Golf 美國加州矽谷 舉辦 炎運會 進場表演儀式 [q5hZZpMYxUo].srt`
- [[MEGA]中華尚族 偉大復興](https://www.youtube.com/watch?v=cIGXQgaVR1Q) — `subtitles/[MEGA]中華尚族 偉大復興 [cIGXQgaVR1Q].srt`
- [[中華尚族偉大復興] 少年東方運動 M E GA :Make East Great Again](https://www.youtube.com/watch?v=Szsidcpz1zE) — `subtitles/[中華尚族偉大復興] 少年東方運動 M E GA Make East Great Again [Szsidcpz1zE].srt`
- [[推背圖]相將玉兔聖人出 紫薇星明唐新民](https://www.youtube.com/watch?v=fvS3qGJ6jV0) — `subtitles/[推背圖]相將玉兔聖人出 紫薇星明唐新民 [fvS3qGJ6jV0].srt`
- [[海報解說] 紫薇聖人唐新民 公辦政見會 講稿](https://www.youtube.com/watch?v=WQKuuVf_M9k) — `subtitles/[海報解說] 紫薇聖人唐新民 公辦政見會 講稿 [WQKuuVf_M9k].srt`
- [[玉兔金雞會]金雞鄭麗文 徵召 玉兔唐新民 代表國民黨出戰2028總統](https://www.youtube.com/watch?v=1GE1hyf3KfQ) — `subtitles/[玉兔金雞會]金雞鄭麗文 徵召 玉兔唐新民 代表國民黨出戰2028總統 [1GE1hyf3KfQ].srt`
- [[臺北市長選後感言](三）共濟和衷卻大難 原璧應難趙氏收](https://www.youtube.com/watch?v=B-xvATsnx6M) — `subtitles/[臺北市長選後感言](三）共濟和衷卻大難 原璧應難趙氏收 [B-xvATsnx6M].srt`
- [[臺北市長選後感言](五）建中正邪大内戰](https://www.youtube.com/watch?v=_6RxYiQfJdY) — `subtitles/[臺北市長選後感言](五）建中正邪大内戰 [_6RxYiQfJdY].srt`
- [[臺北市長選後感言](四）毀滅臺灣執行者 共濟特務沈伯洋 沉人白洋涮人肉 虎頭希夷外星人](https://www.youtube.com/watch?v=-6DILP9bZV0) — `subtitles/[臺北市長選後感言](四）毀滅臺灣執行者 共濟特務沈伯洋 沉人白洋涮人肉 虎頭希夷外星人 [-6DILP9bZV0].srt`
- [[臺北市長選後感言]（二）真龍天子唐新民 輸了市長選總統 2028 火龍蟄起燕門秋 原璧應難趙氏收](https://www.youtube.com/watch?v=6gU9yzxzoxI) — `subtitles/[臺北市長選後感言]（二）真龍天子唐新民 輸了市長選總統 2028 火龍蟄起燕門秋 原璧應難趙氏收 [6gU9yzxzoxI].srt`
- [[證據版] 紫薇聖人 公辦政見會 講稿 第一輪30分鐘](https://www.youtube.com/watch?v=5-7MO2fcD9s) — `subtitles/[證據版] 紫薇聖人 公辦政見會 講稿 第一輪30分鐘 [5-7MO2fcD9s].srt`
- [[證據版] 紫薇聖人唐新民 公辦政見會 講稿 第二輪30分鐘](https://www.youtube.com/watch?v=1cr6-SEqUnY) — `subtitles/[證據版] 紫薇聖人唐新民 公辦政見會 講稿 第二輪30分鐘 [1cr6-SEqUnY].srt`
- [[證據版] 紫薇聖人唐新民 公辦政見會 講稿 第二輪30分鐘](https://www.youtube.com/watch?v=VKCSyoV1N3Y) — `subtitles/[證據版] 紫薇聖人唐新民 公辦政見會 講稿 第二輪30分鐘 [VKCSyoV1N3Y].srt`
- [[證據版]  紫薇聖人唐新民 公辦政見會講稿  第一輪30分鐘 - 火利工程 台北實業 AI綠能](https://www.youtube.com/watch?v=5OrQFLi19EU) — `subtitles/[證據版] 紫薇聖人唐新民 公辦政見會講稿 第一輪30分鐘 - 火利工程 台北實業 AI綠能 [5OrQFLi19EU].srt`
- [三勢盟整隊出戰台北市:2026 台北市長唐明新民 新民黨下任黨主席復興社社長 中华尚族斯人斬其 反其復明中华明国  競選總部主任新民黨主席宋楚瑜  競選總部首席顧問張俊宏 競選總部總幹事三勢盟梅峰元禧](https://www.youtube.com/watch?v=OCuyWB6SsKY) — `subtitles/三勢盟整隊出戰台北市 2026 台北市長唐明新民 新民黨下任黨主席復興社社長 中华尚族斯人斬其 反其復明中华明国 競選總部主任新民黨主席宋楚瑜 競選總部首席顧問 [OCuyWB6SsKY].srt`
- [中華民族偉大復興 南皇北習皇習會:   恭請 張俊宏委員 修書透過中華建設黨王格琦主席 傳給 國家主席習近平與王滬寧 安排北京 南皇北習相將玉兔皇習會 - 2026台北市長相將玉兔 保護大屯搶救台灣](https://www.youtube.com/watch?v=tr3vGSuUnhY) — `subtitles/中華民族偉大復興 南皇北習皇習會 恭請 張俊宏委員 修書透過中華建設黨王格琦主席 傳給 國家主席習近平與王滬寧 安排北京 南皇北習相將玉兔皇習會 - 2026台 [tr3vGSuUnhY].srt`
- [九合一台北市長三角督: :  三勢盟貞太子唐明民 PK 國民黨假蔣孫郭萬安 PK 民進黨美特務沈伯洋](https://www.youtube.com/watch?v=42EdjvgRjvs) — `subtitles/九合一台北市長三角督 三勢盟貞太子唐明民 PK 國民黨假蔣孫郭萬安 PK 民進黨美特務沈伯洋 [42EdjvgRjvs].srt`
- [九合一台北市長三角督  三勢盟貞太子唐明民 PK 國民黨假蔣孫郭萬安 PK 民進黨美特務沈伯洋](https://www.youtube.com/watch?v=oTrwr0migxA) — `subtitles/九合一台北市長三角督 三勢盟貞太子唐明民 PK 國民黨假蔣孫郭萬安 PK 民進黨美特務沈伯洋 [oTrwr0migxA].srt`
- [元濟會聖人 PK 共濟會特務 金烏隱匿白洋中 沉入白洋沈伯洋 2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安](https://www.youtube.com/watch?v=-c_zHoh5yoY) — `subtitles/元濟會聖人 PK 共濟會特務 金烏隱匿白洋中 沉入白洋沈伯洋 2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬 [-c_zHoh5yoY].srt`
- [元濟會聖人 PK 共濟會特務 金烏隱匿白洋中 沉入白洋沈伯洋 2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬安](https://www.youtube.com/watch?v=wXsOgckyltw) — `subtitles/元濟會聖人 PK 共濟會特務 金烏隱匿白洋中 沉入白洋沈伯洋 2026台北市長三角督 三勢盟聖人天子唐明民 PK 民進黨共濟特務沈伯洋 PK 國民黨假冒蔣孫郭萬 [wXsOgckyltw].srt`
- [元濟會聖人 PK 共濟會特務 金烏隱匿白洋中 沉入白洋沈伯洋](https://www.youtube.com/watch?v=9YQgkGI7twQ) — `subtitles/元濟會聖人 PK 共濟會特務 金烏隱匿白洋中 沉入白洋沈伯洋 [9YQgkGI7twQ].srt`
- [元濟會聖人 PK 共濟會特務:: 金烏隱匿白洋中 沉入白洋沈伯洋](https://www.youtube.com/watch?v=kXChmZOyPcg) — `subtitles/元濟會聖人 PK 共濟會特務 金烏隱匿白洋中 沉入白洋沈伯洋 [kXChmZOyPcg].srt`
- [共濟會在台灣 文明聖戰總攬圖](https://www.youtube.com/watch?v=BQV9QQphymw) — `subtitles/共濟會在台灣 文明聖戰總攬圖 [BQV9QQphymw].srt`
- [共濟會在台灣 文明聖戰總攬圖](https://www.youtube.com/watch?v=p5KlTUcI6es) — `subtitles/共濟會在台灣 文明聖戰總攬圖 [p5KlTUcI6es].srt`
- [共濟會已實質控制海峽論壇兩岸智庫論壇](https://www.youtube.com/watch?v=T9Tm8Tq66fo) — `subtitles/共濟會已實質控制海峽論壇兩岸智庫論壇 [T9Tm8Tq66fo].srt`
- [北市長  皇習會 紫薇新民 順天休命](https://www.youtube.com/watch?v=pzj7_99i0nk) — `subtitles/北市長 皇習會 紫薇新民 順天休命 [pzj7_99i0nk].srt`
- [南皇北習皇習會 ㊣ 玉兔金雞唐鄭會](https://www.youtube.com/watch?v=0zpo3-KezUY) — `subtitles/南皇北習皇習會 ㊣ 玉兔金雞唐鄭會 [0zpo3-KezUY].srt`
- [南皇北習皇習會 ㊣ 玉兔金雞唐鄭會](https://www.youtube.com/watch?v=p8jDt0RmQOE) — `subtitles/南皇北習皇習會 ㊣ 玉兔金雞唐鄭會 [p8jDt0RmQOE].srt`
- [南皇北習皇習會 三勢盟衝決封鎖](https://www.youtube.com/watch?v=FbluD4driGE) — `subtitles/南皇北習皇習會 三勢盟衝決封鎖 [FbluD4driGE].srt`
- [南皇北習皇習會 三勢盟衝決封鎖 ::毀滅台灣共濟特務: 沉入白洋沈伯洋已政治死亡!! 若不易將唐明新民: 綠營全歼! 曹賴殉葬!!](https://www.youtube.com/watch?v=35L_mUj2yVg) — `subtitles/南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋已政治死亡!! 若不易將唐明新民 綠營全歼! 曹賴殉葬!! [35L_mUj2yVg].srt`
- [南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營全歼曹賴殉葬](https://www.youtube.com/watch?v=HCCRuSEDYzA) — `subtitles/南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營全歼曹賴殉葬 [HCCRuSEDYzA].srt`
- [卯午之間  厥象維離](https://www.youtube.com/watch?v=JEQtAdtdKo4) — `subtitles/卯午之間 厥象維離 [JEQtAdtdKo4].srt`
- [台北 川刷 起來 沉人白洋涮人肉  共濟會震懾手法  EARTH vs HEART   紫薇聖人唐新民 pk 沉人白洋沈伯洋   坤順而感蔡英文  順天休命唐明新民](https://www.youtube.com/watch?v=m4KyLO1m0DM) — `subtitles/台北 川刷 起來 沉人白洋涮人肉 共濟會震懾手法 EARTH vs HEART 紫薇聖人唐新民 pk 沉人白洋沈伯洋 坤順而感蔡英文 順天休命唐明新民 [m4KyLO1m0DM].srt`
- [台北救出來 : 拯患救難是為紫薇聖人唐新民 紫薇新民唐星明  匹夫有責一言為君參選台北市長 - 有客西來共濟特務 滅世希夷虎頭人 沉人白洋沈伯洋 滚沸洋流涮人肉   共濟震懾人心手法  事先告訴你要殺](https://www.youtube.com/watch?v=biXasSffKgQ) — `subtitles/台北救出來 拯患救難是為紫薇聖人唐新民 紫薇新民唐星明 匹夫有責一言為君參選台北市長 - 有客西來共濟特務 滅世希夷虎頭人 沉人白洋沈伯洋 滚沸洋流涮人肉 共濟 [biXasSffKgQ].srt`
- [台灣未來興衰存亡就在此2026台北市長一役](https://www.youtube.com/watch?v=2LprqN30LwQ) — `subtitles/台灣未來興衰存亡就在此2026台北市長一役 [2LprqN30LwQ].srt`
- [台灣未來興衰存亡就在此2026台北市長一役](https://www.youtube.com/watch?v=bSkWmAVfXrk) — `subtitles/台灣未來興衰存亡就在此2026台北市長一役 [bSkWmAVfXrk].srt`
- [台灣未來興衰存亡就在此2026台北市長一役](https://www.youtube.com/watch?v=sdLhLs51-R0) — `subtitles/台灣未來興衰存亡就在此2026台北市長一役 [sdLhLs51-R0].srt`
- [台灣民主化未竟志業 亞太共同體歷史使命 張俊宏操盤 外 2026南皇北習皇習會 内 2026台北市長唐新民](https://www.youtube.com/watch?v=DlCa9dpz14E) — `subtitles/台灣民主化未竟志業 亞太共同體歷史使命 張俊宏操盤 外 2026南皇北習皇習會 内 2026台北市長唐新民 [DlCa9dpz14E].srt`
- [唐武革郭   卯午之間龍蛇鬥 共濟會員蔣萬安](https://www.youtube.com/watch?v=ZWMjHFPj-YM) — `subtitles/唐武革郭 卯午之間龍蛇鬥 共濟會員蔣萬安 [ZWMjHFPj-YM].srt`
- [四假博士 藍營花痴 金雞亂舞 誤國殃民 :  為全國民爭人格   為蔣家人清門戶  媽祖的慈悲  聖人的護佑  救台灣力量   權力與能量 山印已亮 磁場開啟 接通者生](https://www.youtube.com/watch?v=GIVTpoYjjwQ) — `subtitles/四假博士 藍營花痴 金雞亂舞 誤國殃民 為全國民爭人格 為蔣家人清門戶 媽祖的慈悲 聖人的護佑 救台灣力量 權力與能量 山印已亮 磁場開啟 接通者生 [GIVTpoYjjwQ].srt`
- [天不絕人人絕天 市長 提名共濟美特務 沉入白洋沈伯洋](https://www.youtube.com/watch?v=JMkYqNMYTBc) — `subtitles/天不絕人人絕天 市長 提名共濟美特務 沉入白洋沈伯洋 [JMkYqNMYTBc].srt`
- [天不絕人人絕天 市長 提名共濟美特務 沉入白洋沈伯洋](https://www.youtube.com/watch?v=UZ7KxY8QnWI) — `subtitles/天不絕人人絕天 市長 提名共濟美特務 沉入白洋沈伯洋 [UZ7KxY8QnWI].srt`
- [天命 順天休命唐明民 坤順而感蔡英文 天命在蔡英文唐明民聯手2026台北市長 王義川義言一出見英明  坤順而感蔡英文 順天休命唐明民](https://www.youtube.com/watch?v=VTrc_qsLmSc) — `subtitles/天命 順天休命唐明民 坤順而感蔡英文 天命在蔡英文唐明民聯手2026台北市長 王義川義言一出見英明 坤順而感蔡英文 順天休命唐明民 [VTrc_qsLmSc].srt`
- [天命: 順天休命唐明民 坤順而感蔡英文 天命在蔡英文唐明民聯手2026台北市長 王義川義言一出見英明  坤順而感蔡英文 順天休命唐明民](https://www.youtube.com/watch?v=aIRYw7qRCg8) — `subtitles/天命 順天休命唐明民 坤順而感蔡英文 天命在蔡英文唐明民聯手2026台北市長 王義川義言一出見英明 坤順而感蔡英文 順天休命唐明民 [aIRYw7qRCg8].srt`
- [天命 順天休命唐明民 坤順而感蔡英文 天命在蔡英文唐明民聯手2026台北市長 王義川義言一出見英明  坤順而感蔡英文 順天休命唐明民](https://www.youtube.com/watch?v=qTAEu2YFwM0) — `subtitles/天命 順天休命唐明民 坤順而感蔡英文 天命在蔡英文唐明民聯手2026台北市長 王義川義言一出見英明 坤順而感蔡英文 順天休命唐明民 [qTAEu2YFwM0].srt`
- [天命: 順天休命唐明民&坤順而感蔡英文 -天命在蔡英文唐明民聯手2026台北市長- 王義川義言一出見英明  坤順而感蔡英文 順天休命唐明民](https://www.youtube.com/watch?v=kWKZ9_30Ji8) — `subtitles/天命 順天休命唐明民&坤順而感蔡英文 -天命在蔡英文唐明民聯手2026台北市長- 王義川義言一出見英明 坤順而感蔡英文 順天休命唐明民 [kWKZ9_30Ji8].srt`
- [天命2026  卜年一六 五人同卜  順天休命唐明民 坤順而感蔡英文](https://www.youtube.com/watch?v=JV71HSEUTUk) — `subtitles/天命2026 卜年一六 五人同卜 順天休命唐明民 坤順而感蔡英文 [JV71HSEUTUk].srt`
- [天命2026 : 卜年一六 五人同卜  順天休命唐明民 坤順而感蔡英文](https://www.youtube.com/watch?v=TXD343PR8EA) — `subtitles/天命2026 卜年一六 五人同卜 順天休命唐明民 坤順而感蔡英文 [TXD343PR8EA].srt`
- [天命聖人真龍天子唐習會 - 順天休命南皇北習皇習會](https://www.youtube.com/watch?v=RWx9NEb5o0Q) — `subtitles/天命聖人真龍天子唐習會 - 順天休命南皇北習皇習會 [RWx9NEb5o0Q].srt`
- [天命聖人真龍天子唐習會 順天休命南皇北習皇習會](https://www.youtube.com/watch?v=OVktUuqwEu0) — `subtitles/天命聖人真龍天子唐習會 順天休命南皇北習皇習會 [OVktUuqwEu0].srt`
- [孫文興中 唐明中興 新民黨 新親民黨  新國民黨 唐宋發大家 宋楚瑜助青龍太子唐明新民回朝](https://www.youtube.com/watch?v=hhSJMc1Rgmg) — `subtitles/孫文興中 唐明中興 新民黨 新親民黨 新國民黨 唐宋發大家 宋楚瑜助青龍太子唐明新民回朝 [hhSJMc1Rgmg].srt`
- [安鼠之亂安禄山  沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土](https://www.youtube.com/watch?v=viowkKDRSGc) — `subtitles/安鼠之亂安禄山 沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土 [viowkKDRSGc].srt`
- [安鼠之亂安禄山  沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土 南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營全歼曹賴殉葬](https://www.youtube.com/watch?v=TVWwirLhG8o) — `subtitles/安鼠之亂安禄山 沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土 南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營 [TVWwirLhG8o].srt`
- [安鼠之亂安禄山  沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土 南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營全歼曹賴殉葬](https://www.youtube.com/watch?v=V6tFPm58wao) — `subtitles/安鼠之亂安禄山 沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土 南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營 [V6tFPm58wao].srt`
- [安鼠之亂安禄山  沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土 南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營全歼曹賴殉葬](https://www.youtube.com/watch?v=jOFsyXkTN24) — `subtitles/安鼠之亂安禄山 沉入白洋沈伯洋 洗此大恥大罷免 木火金水無北土 南皇北習皇習會 三勢盟衝決封鎖 毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營 [jOFsyXkTN24].srt`
- [將軍一去 大樹飄零 唐明一去 三勢泡沫](https://www.youtube.com/watch?v=ItWt_fx6pFI) — `subtitles/將軍一去 大樹飄零 唐明一去 三勢泡沫 [ItWt_fx6pFI].srt`
- [將軍一去 大樹飄零 唐明一去 三勢泡沫](https://www.youtube.com/watch?v=jYHyCklt4Dg) — `subtitles/將軍一去 大樹飄零 唐明一去 三勢泡沫 [jYHyCklt4Dg].srt`
- [懸崖勒仆馬PuMa  陣前換將臣唐明  總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危急存亡時刻 仆馬忽悠市民 犯罪學博士冒充都會學博士 安鼠安治起手勢 今日捉鼠明抓犯 犯罪學](https://www.youtube.com/watch?v=8Q6rIV5sOCs) — `subtitles/懸崖勒仆馬PuMa 陣前換將臣唐明 總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危急存亡時刻 仆馬忽悠市民 犯罪學博士冒充都會學博士 安 [8Q6rIV5sOCs].srt`
- [懸崖勒仆馬PuMa  陣前換將臣唐明  總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危急存亡時刻 仆馬忽悠市民 犯罪學博士冒充都會學博士 安鼠安治起手勢 今日捉鼠明抓犯 犯罪學](https://www.youtube.com/watch?v=EZOZQLxveVg) — `subtitles/懸崖勒仆馬PuMa 陣前換將臣唐明 總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危急存亡時刻 仆馬忽悠市民 犯罪學博士冒充都會學博士 安 [EZOZQLxveVg].srt`
- [我行我來 - 2026台北市長  :  孫文興中  唐明中興 中國而今有聖人 四夷重譯稱天子](https://www.youtube.com/watch?v=lNa4GgwNA_M) — `subtitles/我行我來 - 2026台北市長 孫文興中 唐明中興 中國而今有聖人 四夷重譯稱天子 [lNa4GgwNA_M].srt`
- [我行我來2026台北市長  孫文興中  唐明中興 中國而今有聖人 四夷重譯稱天子](https://www.youtube.com/watch?v=BoCFsfxd-Fo) — `subtitles/我行我來2026台北市長 孫文興中 唐明中興 中國而今有聖人 四夷重譯稱天子 [BoCFsfxd-Fo].srt`
- [拒不受拜 蔣經國香爐搖擺不受馬英九跪拜&法鼓山紅繩擺蕩不受鄭麗文祈福](https://www.youtube.com/watch?v=2lnqmY1-7Os) — `subtitles/拒不受拜 蔣經國香爐搖擺不受馬英九跪拜&法鼓山紅繩擺蕩不受鄭麗文祈福 [2lnqmY1-7Os].srt`
- [拒不受拜 蔣經國香爐搖擺不受馬英九跪拜&法鼓山紅繩擺蕩不受鄭麗文祈福](https://www.youtube.com/watch?v=IxJJL6GXNW4) — `subtitles/拒不受拜 蔣經國香爐搖擺不受馬英九跪拜&法鼓山紅繩擺蕩不受鄭麗文祈福 [IxJJL6GXNW4].srt`
- [指鹿為馬 說馬成鹿 犯我强尚  去毛革郭皇習會](https://www.youtube.com/watch?v=7OvBQS75At8) — `subtitles/指鹿為馬 說馬成鹿 犯我强尚 去毛革郭皇習會 [7OvBQS75At8].srt`
- [指鹿為馬 說馬成鹿 犯我强尚  去毛革郭皇習會](https://www.youtube.com/watch?v=f_rfRceRZuk) — `subtitles/指鹿為馬 說馬成鹿 犯我强尚 去毛革郭皇習會 [f_rfRceRZuk].srt`
- [推背圖47&51象 王義川-義言一出見英明- 蔡英文唐明民 紫薇星明唐明民 一言為君北市長 2026台北市長選戰: 小英唐明青團青草 PK 郭蔣萬安藍營小草 – 黯黑力量 世紀陰謀 毀滅台灣 驚天騙局](https://www.youtube.com/watch?v=3o4VvvYm-2M) — `subtitles/推背圖47&51象 王義川-義言一出見英明- 蔡英文唐明民 紫薇星明唐明民 一言為君北市長 2026台北市長選戰 小英唐明青團青草 PK 郭蔣萬安藍營小草 – [3o4VvvYm-2M].srt`
- [推背圖47&51象 王義川義言一出見英明蔡英文唐明民 紫薇星明唐明民 一言為君北市長 2026台北市長選戰 小英唐明青團青草 PK 郭蔣萬安藍營小草 – 黯黑力量世紀陰謀 毀滅台灣驚天騙局](https://www.youtube.com/watch?v=KN-JudGQq2k) — `subtitles/推背圖47&51象 王義川義言一出見英明蔡英文唐明民 紫薇星明唐明民 一言為君北市長 2026台北市長選戰 小英唐明青團青草 PK 郭蔣萬安藍營小草 – 黯黑力 [KN-JudGQq2k].srt`
- [東南燼燬   新東南自保運動    鞹 革郭 罷黜罷投 大蛇共濟會員 午馬郭蔣萬安](https://www.youtube.com/watch?v=9yNSNkfj7O8) — `subtitles/東南燼燬 新東南自保運動 鞹 革郭 罷黜罷投 大蛇共濟會員 午馬郭蔣萬安 [9yNSNkfj7O8].srt`
- [東南燼燬   新東南自保運動    鞹 革郭 罷黜罷投 大蛇共濟會員 午馬郭蔣萬安](https://www.youtube.com/watch?v=l9-CdTZbh_o) — `subtitles/東南燼燬 新東南自保運動 鞹 革郭 罷黜罷投 大蛇共濟會員 午馬郭蔣萬安 [l9-CdTZbh_o].srt`
- [東方聖人 唐明新民 使命必達 搶救台灣](https://www.youtube.com/watch?v=KsJfpNBVjD4) — `subtitles/東方聖人 唐明新民 使命必達 搶救台灣 [KsJfpNBVjD4].srt`
- [東方聖人 唐明新民 使命必達 搶救台灣](https://www.youtube.com/watch?v=QEQ281EVJPw) — `subtitles/東方聖人 唐明新民 使命必達 搶救台灣 [QEQ281EVJPw].srt`
- [東方聖人唐明新民 PK 拜習密約台灣協議](https://www.youtube.com/watch?v=B49I9gr4Tr0) — `subtitles/東方聖人唐明新民 PK 拜習密約台灣協議 [B49I9gr4Tr0].srt`
- [東方聖人唐明新民 PK 拜習密約台灣協議 :   東方聖人 唐明新民 使命必達 搶救台灣](https://www.youtube.com/watch?v=NDdDPbLw9HM) — `subtitles/東方聖人唐明新民 PK 拜習密約台灣協議 東方聖人 唐明新民 使命必達 搶救台灣 [NDdDPbLw9HM].srt`
- [東皇太一](https://www.youtube.com/watch?v=_D-wGxN7YU8) — `subtitles/東皇太一 [_D-wGxN7YU8].srt`
- [東皇太一](https://www.youtube.com/watch?v=aXnB-cOIJmk) — `subtitles/東皇太一 [aXnB-cOIJmk].srt`
- [東皇太一1](https://www.youtube.com/watch?v=fbGWXofAT74) — `subtitles/東皇太一1 [fbGWXofAT74].srt`
- [東皇太一2](https://www.youtube.com/watch?v=M8foEnT-oTM) — `subtitles/東皇太一2 [M8foEnT-oTM].srt`
- [東皇太一紫薇星](https://www.youtube.com/watch?v=heIwgPnanbA) — `subtitles/東皇太一紫薇星 [heIwgPnanbA].srt`
- [東皇太一紫薇星](https://www.youtube.com/watch?v=qxLGUmvrv4o) — `subtitles/東皇太一紫薇星 [qxLGUmvrv4o].srt`
- [歐洲共同體 vs 亞太共同體  鄙哉 羌哪China戰狼也 亞太同體萬世一統焉用兩岸武統  復興社 皇天后土建制 亞太同體架構  天倪 天使 紫薇聖人 天子 天命   巾十中國有聖人 關中天子稱天子](https://www.youtube.com/watch?v=kO1COKpJwoU) — `subtitles/歐洲共同體 vs 亞太共同體 鄙哉 羌哪China戰狼也 亞太同體萬世一統焉用兩岸武統 復興社 皇天后土建制 亞太同體架構 天倪 天使 紫薇聖人 天子 天命 巾 [kO1COKpJwoU].srt`
- [正統救國團 王者歸來 少主中興 青團青草青青草 公民團體救國團](https://www.youtube.com/watch?v=VWunSWtCyxI) — `subtitles/正統救國團 王者歸來 少主中興 青團青草青青草 公民團體救國團 [VWunSWtCyxI].srt`
- [正統救國團 王者歸來 少主中興 青團青草青青草 公民團體救國團](https://www.youtube.com/watch?v=aPHiY8lJTZc) — `subtitles/正統救國團 王者歸來 少主中興 青團青草青青草 公民團體救國團 [aPHiY8lJTZc].srt`
- [毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營全歼曹賴殉葬](https://www.youtube.com/watch?v=5CNXZ8y2T7E) — `subtitles/毀滅台灣共濟特務 沉入白洋沈伯洋政治死亡 若不易將唐明新民 綠營全歼曹賴殉葬 [5CNXZ8y2T7E].srt`
- [泛綠大同盟  操盤張俊宏 唐明北市長 南北皇習會  台灣民主化 亞太共同體](https://www.youtube.com/watch?v=3gKmWcQwkek) — `subtitles/泛綠大同盟 操盤張俊宏 唐明北市長 南北皇習會 台灣民主化 亞太共同體 [3gKmWcQwkek].srt`
- [為全國民爭人格   為蔣家人清門戶  媽祖的慈悲  聖人的護佑  救台灣力量   權力與能量 山印已亮 磁場開啟 接通者生](https://www.youtube.com/watch?v=AiJnfpBv16Q) — `subtitles/為全國民爭人格 為蔣家人清門戶 媽祖的慈悲 聖人的護佑 救台灣力量 權力與能量 山印已亮 磁場開啟 接通者生 [AiJnfpBv16Q].srt`
- [玉兔月上主 青團青青草   藍白綠通吃   中興少主 2026大選舉大成功](https://www.youtube.com/watch?v=TMNZ_EI6pWY) — `subtitles/玉兔月上主 青團青青草 藍白綠通吃 中興少主 2026大選舉大成功 [TMNZ_EI6pWY].srt`
- [玉兔金雞唐鄭會](https://www.youtube.com/watch?v=pTUO7jcv8Uc) — `subtitles/玉兔金雞唐鄭會 [pTUO7jcv8Uc].srt`
- [玉兔金雞會  PK  金劍金小刀   1988 東邊門裡伏金劍  2026 戰龍老猴又入秦](https://www.youtube.com/watch?v=CutQP6GpzWE) — `subtitles/玉兔金雞會 PK 金劍金小刀 1988 東邊門裡伏金劍 2026 戰龍老猴又入秦 [CutQP6GpzWE].srt`
- [玉兔金雞會  PK  金劍金小刀 :   1988 東邊門裡伏金劍  2026 戰龍老猴又入秦](https://www.youtube.com/watch?v=ez3sds3K3p0) — `subtitles/玉兔金雞會 PK 金劍金小刀 1988 東邊門裡伏金劍 2026 戰龍老猴又入秦 [ez3sds3K3p0].srt`
- [王義川義言一出   一言為君賴清德  紫薇星明唐明新民匹夫有責 為君出戰台北市長](https://www.youtube.com/watch?v=ZkjI60DnHLA) — `subtitles/王義川義言一出 一言為君賴清德 紫薇星明唐明新民匹夫有責 為君出戰台北市長 [ZkjI60DnHLA].srt`
- [王義川義言一出  一言為君賴清德: 紫薇星明唐明新民匹夫有責 為君出戰台北市長](https://www.youtube.com/watch?v=mXWd9LxLtPw) — `subtitles/王義川義言一出 一言為君賴清德 紫薇星明唐明新民匹夫有責 為君出戰台北市長 [mXWd9LxLtPw].srt`
- [白沙屯三媽祖遶境台北助選聖人 賴雲龍道長 經上天指示直旨唐新民  紫薇星明 紫薇新民 智慧台北  AI 台灣  奇蹟亞太 紫薇天府事業宮 唐新民 紫薇聖人豐格局  紫薇聖人唐新民   乞丐太子復國記](https://www.youtube.com/watch?v=QZBUGNsBvGY) — `subtitles/白沙屯三媽祖遶境台北助選聖人 賴雲龍道長 經上天指示直旨唐新民 紫薇星明 紫薇新民 智慧台北 AI 台灣 奇蹟亞太 紫薇天府事業宮 唐新民 紫薇聖人豐格局 紫薇 [QZBUGNsBvGY].srt`
- [白沙屯媽祖顯靈說2026聖人唐明出世台北市長 白沙屯媽祖遶境台北為聖人唐明助選2026台北市長](https://www.youtube.com/watch?v=g39PnrwZfRM) — `subtitles/白沙屯媽祖顯靈說2026聖人唐明出世台北市長 白沙屯媽祖遶境台北為聖人唐明助選2026台北市長 [g39PnrwZfRM].srt`
- [白沙屯媽祖顯靈說2026聖人唐明出世台北市長 白沙屯媽祖遶境台北為聖人唐明助選2026台北市長](https://www.youtube.com/watch?v=lEa23y54YUQ) — `subtitles/白沙屯媽祖顯靈說2026聖人唐明出世台北市長 白沙屯媽祖遶境台北為聖人唐明助選2026台北市長 [lEa23y54YUQ].srt`
- [真太子 PK 假蔣孫   南皇北習 青綠三合 文明正是 尚朝復興 聖人天子 唐明新民 長夜終燼 山河月明 相將玉兔 東皇太一 萬世一統 中華明國](https://www.youtube.com/watch?v=_NdUGM4WXOM) — `subtitles/真太子 PK 假蔣孫 南皇北習 青綠三合 文明正是 尚朝復興 聖人天子 唐明新民 長夜終燼 山河月明 相將玉兔 東皇太一 萬世一統 中華明國 [_NdUGM4WXOM].srt`
- [真太子 PK 假蔣孫   南皇北習 青綠三合 文明正是 尚朝復興 聖人天子 唐明新民 長夜終燼 山河月明 相將玉兔 東皇太一 萬世一統 中華明國](https://www.youtube.com/watch?v=gMZhqFgylsI) — `subtitles/真太子 PK 假蔣孫 南皇北習 青綠三合 文明正是 尚朝復興 聖人天子 唐明新民 長夜終燼 山河月明 相將玉兔 東皇太一 萬世一統 中華明國 [gMZhqFgylsI].srt`
- [真太子 鞹 假蔣孫   台北市長青綠合](https://www.youtube.com/watch?v=fLTnc4dQJOQ) — `subtitles/真太子 鞹 假蔣孫 台北市長青綠合 [fLTnc4dQJOQ].srt`
- [真太子唐新民 PK 假蔣孫郭萬安   東皇太一紫薇星 真龍天子救世主   東皇太一 紫薇星明 陽復而治 晦極生明 拯患救難 是唯聖人](https://www.youtube.com/watch?v=B24T9RU_Tww) — `subtitles/真太子唐新民 PK 假蔣孫郭萬安 東皇太一紫薇星 真龍天子救世主 東皇太一 紫薇星明 陽復而治 晦極生明 拯患救難 是唯聖人 [B24T9RU_Tww].srt`
- [真太子唐新民 PK 假蔣孫郭萬安   東皇太一紫薇星 真龍天子救世主   東皇太一 紫薇星明 陽復而治 晦極生明 拯患救難 是唯聖人](https://www.youtube.com/watch?v=oc_q24fatwE) — `subtitles/真太子唐新民 PK 假蔣孫郭萬安 東皇太一紫薇星 真龍天子救世主 東皇太一 紫薇星明 陽復而治 晦極生明 拯患救難 是唯聖人 [oc_q24fatwE].srt`
- [神德宮籤詩](https://www.youtube.com/watch?v=HoWONkSLKsg) — `subtitles/神德宮籤詩 [HoWONkSLKsg].srt`
- [神鬼交鋒共濟會 沉人白洋沈伯洋 -  元濟會PK共濟會 ::  懸崖勒仆馬PuMa  陣前換將臣唐明  總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危急存亡時刻 仆馬忽悠市民](https://www.youtube.com/watch?v=u3SpgUb97R8) — `subtitles/神鬼交鋒共濟會 沉人白洋沈伯洋 - 元濟會PK共濟會 懸崖勒仆馬PuMa 陣前換將臣唐明 總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危 [u3SpgUb97R8].srt`
- [神鬼交鋒共濟會 沉人白洋沈伯洋   元濟會PK共濟會](https://www.youtube.com/watch?v=mVzqJKrC8lA) — `subtitles/神鬼交鋒共濟會 沉人白洋沈伯洋 元濟會PK共濟會 [mVzqJKrC8lA].srt`
- [神鬼交鋒共濟會 沉人白洋沈伯洋   元濟會PK共濟會](https://www.youtube.com/watch?v=oL4YFfRDQpE) — `subtitles/神鬼交鋒共濟會 沉人白洋沈伯洋 元濟會PK共濟會 [oL4YFfRDQpE].srt`
- [神鬼交鋒共濟會 沉人白洋沈伯洋   元濟會PK共濟會   懸崖勒仆馬PuMa  陣前換將臣唐明  總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危急存亡時刻 仆馬忽悠市民 犯罪學](https://www.youtube.com/watch?v=3ox6igKJ_Z4) — `subtitles/神鬼交鋒共濟會 沉人白洋沈伯洋 元濟會PK共濟會 懸崖勒仆馬PuMa 陣前換將臣唐明 總統兒戲國事天際線 仆馬鼠戲城事髮際線 拜登毀滅台灣 大屯隨時爆發 危急存 [3ox6igKJ_Z4].srt`
- [紫薇星明 東皇太一 唐明新民  王三錫命 順天休命 奉天承運  新北土城一貫道 老母令符全面動員支持 2026台北市長唐明新民](https://www.youtube.com/watch?v=QgmPdu5uReQ) — `subtitles/紫薇星明 東皇太一 唐明新民 王三錫命 順天休命 奉天承運 新北土城一貫道 老母令符全面動員支持 2026台北市長唐明新民 [QgmPdu5uReQ].srt`
- [紫薇星明 東皇太一 唐明新民  王三錫命 順天休命 奉天承運  新北土城一貫道 老母令符全面動員支持 2026台北市長唐明新民](https://www.youtube.com/watch?v=UFxdAjP-_Kc) — `subtitles/紫薇星明 東皇太一 唐明新民 王三錫命 順天休命 奉天承運 新北土城一貫道 老母令符全面動員支持 2026台北市長唐明新民 [UFxdAjP-_Kc].srt`
- [紫薇聖人 唐明新民 唐武革郭 順天應人](https://www.youtube.com/watch?v=Ea4BmMmzqn8) — `subtitles/紫薇聖人 唐明新民 唐武革郭 順天應人 [Ea4BmMmzqn8].srt`
- [紫薇聖人 唐明新民 唐武革郭 順天應人 東方聖人唐明新民 PK 拜習密約台灣協議   東方聖人 唐明新民 使命必達 搶救台灣](https://www.youtube.com/watch?v=s7uX8f91BiY) — `subtitles/紫薇聖人 唐明新民 唐武革郭 順天應人 東方聖人唐明新民 PK 拜習密約台灣協議 東方聖人 唐明新民 使命必達 搶救台灣 [s7uX8f91BiY].srt`
- [紫薇聖人公辦政見會講稿 : 台大火箭社  台北救鄉親  紫薇聖人唐新民星明紫薇  相將玉兔  出EARTH 十二座核四 A I 綠電能  E:火利工程 岩漿發電 天府台北 AI台灣](https://www.youtube.com/watch?v=L44PYOpJgW8) — `subtitles/紫薇聖人公辦政見會講稿 台大火箭社 台北救鄉親 紫薇聖人唐新民星明紫薇 相將玉兔 出EARTH 十二座核四 A I 綠電能 E 火利工程 岩漿發電 天府台北 A [L44PYOpJgW8].srt`
- [紫薇聖人唐新民 兩岸和平會晤（皇習會盟）與2026台北市長選戰特別行動計劃書 (紫薇星明後見堯舜-諧音紫薇新民唐堯虞舜-紫薇聖人唐明/新民 聖明; 唐明皇-中原明皇唐堯世家唐明;明-日月麗天明王再起)](https://www.youtube.com/watch?v=XYx1Q5fIBSs) — `subtitles/紫薇聖人唐新民 兩岸和平會晤（皇習會盟）與2026台北市長選戰特別行動計劃書 (紫薇星明後見堯舜-諧音紫薇新民唐堯虞舜-紫薇聖人唐明 新民 聖明; 唐明皇-中原 [XYx1Q5fIBSs].srt`
- [紫薇聖人在風中哭泣 : 北市長 皇習會 紫薇新民 順天休命  賴清德總統所不知道的真相  東方聖人 vs 西方特務  紫薇新民唐星明 PK 沉亻白洋沈伯洋   2026台北市長 是台北市民生與死的抉擇](https://www.youtube.com/watch?v=yR09bwdKUWQ) — `subtitles/紫薇聖人在風中哭泣 北市長 皇習會 紫薇新民 順天休命 賴清德總統所不知道的真相 東方聖人 vs 西方特務 紫薇新民唐星明 PK 沉亻白洋沈伯洋 2026台北市 [yR09bwdKUWQ].srt`
- [紫薇聖人救世主現身台北參選2026台北市長 搶救第六次生物大滅絕 決戰滅世希夷沉人白洋沈伯洋 :  有客西來共濟特務執行拜登毀滅台灣方案-2005英國倫敦共濟會 地球物理事件 大屯火山海底火山兩端爆發](https://www.youtube.com/watch?v=e0nxeS7L_gY) — `subtitles/紫薇聖人救世主現身台北參選2026台北市長 搶救第六次生物大滅絕 決戰滅世希夷沉人白洋沈伯洋 有客西來共濟特務執行拜登毀滅台灣方案-2005英國倫敦共濟會 地球 [e0nxeS7L_gY].srt`
- [肉包打狗郭萬安  人肉包子沈伯洋 赣南子弟 經國核心 真太子 唐明新民 PK 假蔣孫 郭蔣萬安](https://www.youtube.com/watch?v=K8sTjn8xnNo) — `subtitles/肉包打狗郭萬安 人肉包子沈伯洋 赣南子弟 經國核心 真太子 唐明新民 PK 假蔣孫 郭蔣萬安 [K8sTjn8xnNo].srt`
- [肉包打狗郭萬安  人肉包子沈伯洋 赣南子弟 經國核心 真太子 唐明新民 PK 假蔣孫 郭蔣萬安](https://www.youtube.com/watch?v=hME5Dmo4R6g) — `subtitles/肉包打狗郭萬安 人肉包子沈伯洋 赣南子弟 經國核心 真太子 唐明新民 PK 假蔣孫 郭蔣萬安 [hME5Dmo4R6g].srt`
- [航太神兵 相將玉兔 唐明新民   二次大戰日本 大海沉沉日已過 vs 三次大戰中共 金烏隱匿白洋中](https://www.youtube.com/watch?v=JAFfRLOh_B8) — `subtitles/航太神兵 相將玉兔 唐明新民 二次大戰日本 大海沉沉日已過 vs 三次大戰中共 金烏隱匿白洋中 [JAFfRLOh_B8].srt`
- [航太神兵 相將玉兔 唐明新民   二次大戰日本 大海沉沉日已過 vs 三次大戰中共 金烏隱匿白洋中](https://www.youtube.com/watch?v=i75TOGbBQVk) — `subtitles/航太神兵 相將玉兔 唐明新民 二次大戰日本 大海沉沉日已過 vs 三次大戰中共 金烏隱匿白洋中 [i75TOGbBQVk].srt`
- [藍營少主 死豹戰法 EARTH vs HEART  諧音 紫薇新民唐星明 pk 沉人白洋沈伯洋 拆字 美人西來拜登總統毀滅台灣計劃 有客西來共濟特務沈伯洋執行  滾沸洋流涮人肉  紫薇聖人唐新民救世主](https://www.youtube.com/watch?v=cwyTMjSvIu4) — `subtitles/藍營少主 死豹戰法 EARTH vs HEART 諧音 紫薇新民唐星明 pk 沉人白洋沈伯洋 拆字 美人西來拜登總統毀滅台灣計劃 有客西來共濟特務沈伯洋執行 滾 [cwyTMjSvIu4].srt`
- [言而無信賴清德 說好的台北市長參選是大罷團體唐明新民優先呢 從 台中公園 到 台北凱道 我們一起走過的從前 歷史見證 反共正藍 與 保台青鳥 追殺迫害大分裂 復國黨 聖人天子唐明民 PK 民進黨 沉人](https://www.youtube.com/watch?v=pWkKy4UYvzI) — `subtitles/言而無信賴清德 說好的台北市長參選是大罷團體唐明新民優先呢 從 台中公園 到 台北凱道 我們一起走過的從前 歷史見證 反共正藍 與 保台青鳥 追殺迫害大分裂 復 [pWkKy4UYvzI].srt`
- [貞太子 PK 假蔣孫  忠肝義胆蔣經國  PK  黯黑勢力共濟會  蔣家人後代不再從政㊥㊣唐家人皇家回歸主政](https://www.youtube.com/watch?v=368UgPoPWz8) — `subtitles/貞太子 PK 假蔣孫 忠肝義胆蔣經國 PK 黯黑勢力共濟會 蔣家人後代不再從政㊥㊣唐家人皇家回歸主政 [368UgPoPWz8].srt`
- [貞太子 PK 假蔣孫  忠肝義胆蔣經國  PK  黯黑勢力共濟會  蔣家人後代不再從政㊥㊣唐家人皇家回歸主政](https://www.youtube.com/watch?v=V1vj4-A2l4Y) — `subtitles/貞太子 PK 假蔣孫 忠肝義胆蔣經國 PK 黯黑勢力共濟會 蔣家人後代不再從政㊥㊣唐家人皇家回歸主政 [V1vj4-A2l4Y].srt`
- [貞太子 PK 假蔣孫  忠肝義胆蔣經國  PK  黯黑勢力共濟會  蔣家人後代不再從政㊥㊣唐家人皇家回歸主政](https://www.youtube.com/watch?v=zGtrmm5dVMI) — `subtitles/貞太子 PK 假蔣孫 忠肝義胆蔣經國 PK 黯黑勢力共濟會 蔣家人後代不再從政㊥㊣唐家人皇家回歸主政 [zGtrmm5dVMI].srt`
- [賴清德總統所不知道的真相 :  紫薇聖人唐新民 - 紫薇新民唐星明 PK 沉亻白洋沈伯洋  - 東方聖人 vs 西方特務 -  2026台北市長 是台北市民生與死的抉擇](https://www.youtube.com/watch?v=QYxPVoqe9RE) — `subtitles/賴清德總統所不知道的真相 紫薇聖人唐新民 - 紫薇新民唐星明 PK 沉亻白洋沈伯洋 - 東方聖人 vs 西方特務 - 2026台北市長 是台北市民生與死的抉擇 [QYxPVoqe9RE].srt`
- [雙北論壇皇習會 青綠泛綠大同盟 台北北京神祝福 風雲際會在眼前-從『三星堆考古謎思』締造『中华奇蹟』的共同文化-『尚書尚朝 皇家尚學』的中原真龍天子東方聖人-從蔣經國『台灣文革』搶救回來的『台灣奇蹟』](https://www.youtube.com/watch?v=94kg9jqFpBQ) — `subtitles/雙北論壇皇習會 青綠泛綠大同盟 台北北京神祝福 風雲際會在眼前-從『三星堆考古謎思』締造『中华奇蹟』的共同文化-『尚書尚朝 皇家尚學』的中原真龍天子東方聖人-從 [94kg9jqFpBQ].srt`
- [雙羽主足翁頭白 南皇北習皇習會 百靈來朝羽皇王](https://www.youtube.com/watch?v=CiIupp2w0qo) — `subtitles/雙羽主足翁頭白 南皇北習皇習會 百靈來朝羽皇王 [CiIupp2w0qo].srt`
- [雙羽主足翁頭白 南皇北習皇習會 百靈來朝羽皇王](https://www.youtube.com/watch?v=FN8QPX5TsfU) — `subtitles/雙羽主足翁頭白 南皇北習皇習會 百靈來朝羽皇王 [FN8QPX5TsfU].srt`
- [青團尚青草 公民團體三勢盟  青青草自田間出](https://www.youtube.com/watch?v=pLuKOcScUKQ) — `subtitles/青團尚青草 公民團體三勢盟 青青草自田間出 [pLuKOcScUKQ].srt`
- [青團尚青草 公民團體三勢盟  青青草自田間出](https://www.youtube.com/watch?v=tkumIkPm-tk) — `subtitles/青團尚青草 公民團體三勢盟 青青草自田間出 [tkumIkPm-tk].srt`
- [青團青青草  玉兔月上主  藍白綠通吃   中興少主 2026大選舉大成功](https://www.youtube.com/watch?v=oDvuEp8G1Hw) — `subtitles/青團青青草 玉兔月上主 藍白綠通吃 中興少主 2026大選舉大成功 [oDvuEp8G1Hw].srt`
- [鞹   唐武革郭 順天應人](https://www.youtube.com/watch?v=yDxd2HKQOAw) — `subtitles/鞹 唐武革郭 順天應人 [yDxd2HKQOAw].srt`
- [鞹   唐武革郭 順天應人 紫薇聖人 唐明新民 唐武革郭 順天應人 東方聖人唐明新民 PK 拜習密約台灣協議   東方聖人 唐明新民 使命必達 搶救台灣](https://www.youtube.com/watch?v=YxyebeChua4) — `subtitles/鞹 唐武革郭 順天應人 紫薇聖人 唐明新民 唐武革郭 順天應人 東方聖人唐明新民 PK 拜習密約台灣協議 東方聖人 唐明新民 使命必達 搶救台灣 [YxyebeChua4].srt`
- [順天休命: 台大土木將臣唐新民為君賴清德出戰台北市長 蔡英文綠營35% + 唐新民青青草25% = 台北市長60% 唐明新民台北市長 戰龍雄獅競選超級團隊 由雄獅文具李翼文劉如容董事長夫婦領軍戰龍雄獅](https://www.youtube.com/watch?v=KzX0yy-SVS0) — `subtitles/順天休命 台大土木將臣唐新民為君賴清德出戰台北市長 蔡英文綠營35% + 唐新民青青草25% = 台北市長60% 唐明新民台北市長 戰龍雄獅競選超級團隊 由雄獅 [KzX0yy-SVS0].srt`
- [順天休命 將臣唐新民為君賴清德出戰台北市長 蔡英文綠營35% + 唐新民青青草25% = 台北市長60% 唐明新民台北市長 戰龍雄獅 競選超級團隊由雄獅文具李翼文劉如容董事長夫婦領軍 戰龍雄獅  +](https://www.youtube.com/watch?v=K3zGAtTJo7A) — `subtitles/順天休命 將臣唐新民為君賴清德出戰台北市長 蔡英文綠營35% + 唐新民青青草25% = 台北市長60% 唐明新民台北市長 戰龍雄獅 競選超級團隊由雄獅文具李翼 [K3zGAtTJo7A].srt`
- [順天休命 臨危授命 懸崖勒仆馬 PuMa 臨陣換將臣仆馬PuMa沈伯洋 將臣唐明青青草 青天綠地青綠合 青團青草青青草](https://www.youtube.com/watch?v=gnnMapZJKxQ) — `subtitles/順天休命 臨危授命 懸崖勒仆馬 PuMa 臨陣換將臣仆馬PuMa沈伯洋 將臣唐明青青草 青天綠地青綠合 青團青草青青草 [gnnMapZJKxQ].srt`
- [順天休命 臨危授命:: 懸崖勒仆馬 PuMa;  臨陣換將臣 - 仆馬PuMa沈伯洋; 將臣唐明青青草 - 青天綠地青綠合 - 青團青草青青草!](https://www.youtube.com/watch?v=xvfo4iE-vYk) — `subtitles/順天休命 臨危授命 懸崖勒仆馬 PuMa; 臨陣換將臣 - 仆馬PuMa沈伯洋; 將臣唐明青青草 - 青天綠地青綠合 - 青團青草青青草! [xvfo4iE-vYk].srt`
- [预邀请函和参会回执 2 :  建設兩岸共同體 南皇北習皇習會 202605](https://www.youtube.com/watch?v=x1feONBfsoE) — `subtitles/预邀请函和参会回执 2 建設兩岸共同體 南皇北習皇習會 202605 [x1feONBfsoE].srt`
- [预邀请函和参会回执 3 :  從『三星堆考古謎思』締造『中华奇蹟』的共同文化 -『尚書尚朝 皇家尚學』的 中原真龍天子 東方聖人 - 從 蔣經國『台灣文革』搶救回來的『台灣奇蹟』 202605](https://www.youtube.com/watch?v=ow1ufgP2DI8) — `subtitles/预邀请函和参会回执 3 從『三星堆考古謎思』締造『中华奇蹟』的共同文化 -『尚書尚朝 皇家尚學』的 中原真龍天子 東方聖人 - 從 蔣經國『台灣文革』搶救回來的 [ow1ufgP2DI8].srt`
- [预邀请函和参会回执 建設兩岸共同體 南皇北習皇習會 202605](https://www.youtube.com/watch?v=2wqMs0i4JsE) — `subtitles/预邀请函和参会回执 建設兩岸共同體 南皇北習皇習會 202605 [2wqMs0i4JsE].srt`
- [预邀请函和参会回执 從『三星堆考古謎思』締造『中华奇蹟』的共同文化『尚書尚朝 皇家尚學』的中原真龍天子 東方聖人從蔣經國『台灣文革』搶救回來的『台灣奇蹟』 202605](https://www.youtube.com/watch?v=O2ff4-AtTaE) — `subtitles/预邀请函和参会回执 從『三星堆考古謎思』締造『中华奇蹟』的共同文化『尚書尚朝 皇家尚學』的中原真龍天子 東方聖人從蔣經國『台灣文革』搶救回來的『台灣奇蹟』 20 [O2ff4-AtTaE].srt`
- [馬習會? 鄭習會,皇習會! 馬英九稱王只合在秦州 戰龍老猴金溥聰又入秦:  地震火山台海大戰複合災難 市長無能作秀 市民斷子絕孫](https://www.youtube.com/watch?v=qIFue96wivw) — `subtitles/馬習會 鄭習會,皇習會! 馬英九稱王只合在秦州 戰龍老猴金溥聰又入秦 地震火山台海大戰複合災難 市長無能作秀 市民斷子絕孫 [qIFue96wivw].srt`
- [馬英九稱王只合在秦州 戰龍老猴金溥聰又入秦 地震火山台海大戰複合災難 市長無能作秀 市民斷子絕孫](https://www.youtube.com/watch?v=SpPP-qutg48) — `subtitles/馬英九稱王只合在秦州 戰龍老猴金溥聰又入秦 地震火山台海大戰複合災難 市長無能作秀 市民斷子絕孫 [SpPP-qutg48].srt`
- [高爾夫元小元飛盤大元飛環示範](https://www.youtube.com/watch?v=-ptLyWikmwY) — `subtitles/高爾夫元小元飛盤大元飛環示範 [-ptLyWikmwY].srt`
- [高爾夫元小元飛盤大元飛環示範](https://www.youtube.com/watch?v=KebF0NyfYt4) — `subtitles/高爾夫元小元飛盤大元飛環示範 [KebF0NyfYt4].srt`
