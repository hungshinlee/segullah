# Segullah

<https://hungshinlee.github.io/segullah/>

教會服事中可以公開分享的內容：主日學的教材與學習單、團契的分享與小組問題，以及讀書會的摘要與討論題。

## 結構

```
index.html                              首頁
assets/site.css                         全站共用樣式
sunday-school/junior-high/index.html    板新青少主日學 · 國中部：每一課一列（日期、主題、經文、資料）
sunday-school/junior-high/YYYY-MM-DD/   國中部每一課一個資料夾（投影片、學習單）
sunday-school/senior-high/              高中部，結構同上
sunday-school/adult/2-kings/index.html  成人主日學：列王紀下（2026-12-23 加）：每一課一列（日期、主題、經文、資料），依日期由舊到新排（2026-12-27 起）。
                                        之後上別卷書，在 adult/ 下另開一個英文資料夾
sunday-school/adult/2-kings/YYYY-MM-DD/ 每一課一個資料夾（投影片）
sunday-school/adult/2-kings/books.html  列王紀的參考書目（2026-12-27 加）：每一本的作者和特色，列表頁最後連過去
sunday-school/slides-guide.html         投影片使用說明（列表頁連過來）
fellowship/youth/index.html             青年團契（首頁「團契」底下）：我的分享，每一次一列（日期、主題、經文、資料）
fellowship/youth/YYYY-MM-DD/            每一次分享一個資料夾（投影片、講義）
enoch-fellowship/index.html             以諾團契小組問題（首頁「團契」底下；網址沿用 2026-10-19 起的，沒搬進 fellowship/）：每一次一列（日期、主題、經文、資料）
enoch-fellowship/YYYY-MM-DD/            每一次一個資料夾（討論題頁面）
book-club/elijah/index.html             讀書會（首頁「讀書會」底下）：《以利亞的日子》的進度表，每一次一列（日期、進度、經文、資料），依日期由早到晚排（和多數列表頁相反）
book-club/elijah/book.pdf               全書 PDF（加密，開啟需要密碼；2026-11-12 起）。不要換成沒加密的版本。2026-11-19 起進度表頁不再連到它
book-club/elijah/translation/           譯本（2026-11-19 起）：目錄 index.html、引言 intro.html、每章 chNN.html，全部加密，輸入密碼才看得到內容。
                                        由 Church-Hub 的 books/make_translation_pages.py 從 book.md 產生，不要手改；明文不放進這個 repo
book-club/elijah/YYYY-MM-DD/            每一次一個資料夾（摘要與討論題頁面）；之後讀別本書，在 book-club/ 下另開一個英文資料夾
book-club/homecoming/index.html         讀書會：《上帝的歸家》（2026-12-05 加）。目前只有作者、書名、譯本三行，還沒有進度表；
                                        要放時照 elijah/index.html 的表格加（頁面裡的 HTML 註解有說明）
book-club/homecoming/translation/       譯本，做法同 elijah/translation/（目錄依「部」分組，每章一頁，加密）。不要手改
timothy-group/index.html                提摩太小組（首頁「其他」底下，2026-11-15 加）：每一次一列（日期、主題、經文、資料）
timothy-group/YYYY-MM-DD/               每一次一個資料夾
short-talks/index.html                  短講（首頁「其他」底下，2026-12-18 加）：每一次一列（日期、主題、經文、資料）
short-talks/YYYY-MM-DD/                 每一次一個資料夾（講稿 talk.html：提詞卡與完整口語稿兩個分頁）
worship-leading/index.html              主日崇拜領會（首頁「其他」底下，2026-12-29 加）：每一次一列（日期、主題、經文、資料）
worship-leading/YYYY-MM-DD/             每一次一個資料夾（index.html：宣召經文、敬拜詩歌、回應詩歌；slides.html：領會用的投影片，沒有講稿；詩歌只放歌名，不放歌詞）
scripts/check.py                        發布前檢查
.github/workflows/                      push 到 main 後自動發布
```

純 HTML，不需要建置。資料夾與檔名只用英數字，中文路徑在網址裡會變成一長串 %E5…。

簡報含講者備註與講者視窗（按 P 另開一個視窗：投影中的這一頁、下一頁、講稿、計時），給要拿去教的老師備課用（2026-10-25 起）。
例外：提摩太小組 2026-11-15、成人主日學的投影片（2026-12-27 起）、主日崇拜領會的投影片是沒有講稿的版本（沒有講者備註與講者視窗）。

新增一課、一次團契小組問題、一次分享、一次讀書會、一次提摩太小組、一次短講或一次主日崇拜領會：把檔案放進該次的資料夾，再到列表頁照 HTML 註解裡的範本加一列（新的放最上面；列王紀下與《以利亞的日子》依日期由舊到新，新的放最下面）。
`check.py` 會檢查站內連結有沒有指到不存在的檔案。

## 發布

commit 之前，先在本機跑：

```bash
python3 scripts/check.py
```

push 到 `main` 之後，GitHub Actions 會再跑一次同樣的檢查，通過才發布。
這個 repo 是公開的，檔案一 push 就進了公開的歷史，事後刪檔也看得到；
CI 擋得住網站，擋不住 repo，所以本機那一次才是真正的關卡。

## 本站不放

- 學生的照片、姓名、班級、作品
- 還沒核對過的經文引文與史實（講者備註也一樣）
- 備課用的來源等級標記（全形方括號裡的「查證」「推估」之類）；出處改寫成括號裡的資料名稱
