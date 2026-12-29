# 《捷徑醫療歌配劑》卷之上（古林見桃，明和七年序，千葉大學附屬圖書館亥鼻分館，國書 300054876） / Chikamichi iryō uta haizai, Upper Volume — Medical Verse in Edo Japan (1770 Preface, Chiba 72716)

《捷徑醫療歌配劑》是古林見桃將醫學知識編成歌訣的江戶時代醫書。千葉大學藏本 72716 卷首題「卷之上」，該卷的序文署明和七年（1770）。卷首有漢文訓點，正文以圈號分段，穿插橫排「配劑」小題及雙行夾註，可用於研究日本醫學教育、歌訣與漢文訓讀。

一冊 41 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Chikamichi iryō uta haizai is an Edo-period collection of medical verse. Chiba University Library copy 72716 is headed 卷之上 (upper volume) and has a preface dated 1770. Its reading marks, verse, horizontal headings and interlinear notes show how the book combined Chinese medical writing with aids for Japanese readers. The text supports research on medical education and the history of reading.

All 41 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054876-chikamichi-iryo-uta-haizai/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054876) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054876/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054876-chikamichi-iryo-uta-haizai)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

本件收錄千葉大學藏本 72716 的 41 幅影像所見文字。第 006 幅左面題「卷之上」。明和七年（1770）見於序末，不據此推定刻年。第 003 幅右上大缺，序文有連綿草字。另本的字未補入此本。

從第 011 幅左面可看出歌訣如何編排。「丹溪意」和「張氏医通意」分別在第五、第七欄，下方留白，各領一段。第 024 幅左面轉入「藥種狂詩六十首」。夾註中的小訓用兩層〔 〕保留。字間的短豎是印本連線。圖與欄旁的記號見[版面說明](marks.tsv)。

[圈點及欄題索引](markers.tsv) 記錄大圈、小圈及橫題「配劑」在欄內的位置。從零起算，按包含校記符號的原欄字串計 Unicode 碼位，終點不含在內。圈點沒有換成現代標點。第 039 幅左八欄四點相接的小圖以 ✣ 代示。第 040 幅右九欄「ル」與「如」之間有鼻口小圖，文字不代畫，位置見 marks.tsv。「熱」字旁訓在刻本中有子形和ネ形，覆核版依所見分錄。檢索時可並查「子ツ」和「ネツ」。第 008 幅右面經核圖，由九個初判區域調整為八欄。第 030 幅右面中間七行小字各自編欄。點 PDF 頁首或索引連結即可核對原圖。

画像006の巻首に「卷之上」とあります。明和七年は序年です。割注と訓点を分けて括弧に収め、画像011左の短い見出しも独立した欄として扱いました。

This edition covers the upper volume in Chiba copy 72716. The year 1770 dates the preface. At 011L the two short headings each occupy a separate column. At 024L the layout shifts to verse with interlinear notes. Nested brackets retain glosses inside notes. The text and region tables use eight columns on 008R after inspection of the two horizontal headings. The seven narrow lines on 030R are indexed separately. The marker index gives zero-based Unicode offsets into each unmodified transcription column, with the end excluded. Its links lead to the source images. See marks.tsv for the four-point diagram at 039L08 and the drawing between ル and 如 at 040R09. Search both 子ツ and ネツ for variant glosses of 熱.

To locate a column, join the two region tables on frame, side and observed_index. Marginal regions do not add to the column count. The PDF links each page to the source image and the continuous text places one column on each line.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 5372 段欄內成對的〔 〕，包括小標題、夾注及小字。小字與旁注保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Glosses and side notes retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 152 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 134 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054876-chikamichi-iryo-uta-haizai/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按原圖逐幅分面、分欄轉寫。原刻片假名、圈號、返點和夾註隨所屬欄記錄。記錄封面、補紙、印記、版心與缺損，不用他本補寫。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Each transcription follows the images by frame, side and column. Katakana, circles, reading marks and glosses are recorded with their columns. Covers, repairs, seals, marginal titles and damage are noted separately. Text is not supplied from other copies.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-10479，函號 72716。館目作「捷径医療歌配剤」。明和七年見第 006 幅右面，為序文紀年。僅涵蓋國書 300054876 的影像範圍，未附圖。細訓及磨損處仍有疑讀。僅供歷史研究。 本件收卷之上，不能代替他本各卷。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10479, shelf number 72716. The date on 006R is a preface date. Coverage is limited to the images of NIJL record 300054876. Images are not redistributed. Fine glosses and worn passages remain uncertain. For historical research only. This witness covers the upper volume only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《捷徑醫療歌配劑》卷之上（古林見桃，明和七年序，千葉大學附屬圖書館亥鼻分館，國書 300054876） / Chikamichi iryō uta haizai, Upper Volume — Medical Verse in Edo Japan (1770 Preface, Chiba 72716)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054876-chikamichi-iryo-uta-haizai/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054876-chikamichi-iryo-uta-haizai/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
