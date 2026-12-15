# 讀圖、校記與資料使用

## 取文與對讀

取京都大学附属図書館富士川文庫弘化本第 1 至 199 幅作底本，保留 IIIF 畫布和所讀衍生圖的雜湊。正文據 2,400 像素寬圖像閱讀，疑處另調取館方原尺寸局部。對讀本用 2,000 像素寬的安永本。幅號為從 1 起算的館方影像次序，不等於葉碼或頁數。底本全書 199 幅，第五冊至第 199 幅封底。第 198 幅左面是書肆目錄及刊記，依上層、下層、左側刊記排列。短格中的書名和冊數按項記錄。

每幅先分開作兩份視覺讀稿，再依行界、字形及缺損比對、回看底本。分工由 Codex 主代理和分開作業的讀圖助手完成。兩次讀稿可能有共同偏誤。另在本機以 Apple Vision 進行日文 OCR，沒有以 OCR 自動覆寫原讀。逐幅覆核涵蓋空白、書套和重攝。第 33、34 幅右面同文，逐欄版兩次都存，連讀版僅收一次。反面透印、標尺及不屬於正文的印記另記。小字、印記與少量淡墨未必全辨，未做人工正確率量測。

先固定本件讀法，再比較另一件相應位置。對讀說明僅適用所述位置，未逐字校完安永本。紙面差異、欄外朱筆和印刷內容分開觀察。個別案例不足以推論全書增補規律、刻版沿革或朱字年代。前兩冊七個選定「補」標記中，六處黑地白字所接內容在早本對應位置留白，另有一處框線「補」為兩本共有。後三冊的比較另見表中各行，不據選錄推論未比對的部分。表格不含正文一般用詞中的「補」或署名用「校補」。

## 欄位與標記

- 卷十的短直畫以 ― 記。substitution.tsv 與 expanded_for_search 保留所指小目、目首原欄、詞例所在欄、起始字位、原樣和檢索用展開詞。未改寫逐欄原錄。展開詞不計入字數。
- 安永本第 198 幅左為刊記，第 199 幅仍見同一跋署，左面改為折起一角。兩幅分開記錄，不當作弘化本漏收正文。[核對第 199 幅](https://rmda.kulib.kyoto-u.ac.jp/iiif/3/RB00000832%2F05%2FRB00000832_00199_0.ptif/full/2000,/0/default.jpg)。

- p067-L05 表示館方第 67 幅左面右起第 5 欄。R、L 分別為右面、左面，一幅先讀右面，再讀左面。版心及欄外題記保留在 outside_text。短行和僅含出處的欄也計入。
- columns.txt、book.json 及 TEI 保存欄界。〔右支｜左支〕表示兩支小字，〔 〕表示單支小字。「○」是書中分隔，「。」及「、」依所辨原點記錄。圈點與漢字旁細點未逐個量測座標。閱讀層按印本小目分段、去掉分支隔線、接續跨欄小字，不替原文加現代句讀。小目後及選比的「補」標記前可見全形空格，為閱讀排版所加。目次小注遇分支時，跨支同詞接讀，不同詞間加全形空格，原欄保留分支符號。
- □ 代表一字未定。欄外與訓點裡的〔闕〕代表範圍不明。characters.tsv 提供缺字與部分罕字的原欄索引。U+25242 𥉂、U+2689B 𦢛 等據印面及 [CJKVI 構形資料](https://raw.githubusercontent.com/cjkvi/cjkvi-ids/master/ids.txt) 核對。若閱讀器缺少字型，可看閱讀版〈左目右荒〉和〈左月右慮〉。字碼對應不裁定字義。
- kanbun.tsv 與 JSON 的 linked_glosses 是選錄。offset_1_based 是 columns 原欄字串以 Unicode 碼位自 1 起算的位置，包含標點、空格與整理者標出的分支符號。place 是紙面相對於基字的位置。例如第 109 幅左七，黑地小目「見點」右側的「テソロヒ」連至該欄首字，同欄稍後大字再見「見點」，不重複配訓。query 為真表示需另核，包括所附漢字、旁訓、濁點或對應範圍的不確定。editorial_search_alias 僅供搜尋。細訓保留原刻近形，如子與ネ、ヽ與重文記號，未統一為現代拼法。
- JSON 的 pages 保留圖像、版面、原欄、旁訓與疑讀。reading_groups 依 ids 回連原欄。examples 依圈與部分增補位置分切，僅供尋址，不作獨立病例計數。questions.tsv 的 note_no 只在該幅有效。comparison-regions.json 的 box 為左上角起算的像素矩形，順序為左、上、右、下，必須使用所列尺寸。
- transcription.tei.xml 使用 TEI 命名空間。div 對應幅，pb 指原圖，ab 區分左右面，lb 和 seg 標出各欄。main 與 small 區別正文及夾注，branch 標小字分支，gap 為單字未釋。旁訓和疑問用 note 保留。這是專案的 TEI 交換稿，已驗證 XML 解析和逐欄還原，未做完整 TEI schema 認證。
- verification.json 記錄實際筆數及測試範圍。SHA256SUMS 可檢查解壓後的檔案。檔案雜湊、結構及欄位對齊檢查只驗證傳輸和重組。原文、讀序與小訓仍可修正。建議回報時附原欄號、原讀、建議讀法及原圖位置。

## English methods

Two separate image readings were reconciled against the 1846 witness. Local OCR was retained as auxiliary evidence. The reading layer joins columns and suppresses the duplicated view. Character offsets count Unicode code points from one in the marked-up column string. Japanese glosses are selective. Printed readings, search aliases and uncertain alternatives are distinguished. The XML was parsed and reconstructed column by column. No human error rate or complete collation of the second witness is available.
