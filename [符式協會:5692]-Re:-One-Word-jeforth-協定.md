> Written with [StackEdit](https://stackedit.io/).

from:	Chen Suan <samsuanchen@gmail.com>
reply-to:	<figtaiwan@googlegroups.com>
符式協會 <FigTaiWan@googlegroups.com>
date:	Fri, Jun 6, 2014 at 4:41 PM
subject:	Re: [符式協會:5692] Re: One Word jeforth 協定

再把 相關說明整理如下 請大家指正
(google 網路硬碟 分享 multitaskJeforth20140606.zip)

jeforthVM.js 相關資源 簡要說明
============================
###0. exec(tib) 外部源碼 解譯 outer sourceCode interpreter
> exec(tib) 建議命名為 dictate(tib) , 英文 Dictate（吩咐）似乎像在對 Forth 交代工作。hcchen5600 2015/04/27 15:18:26  

tib -- 外部源碼 內容
iTib -- 外部源碼 解譯位址
waiting -- 執意跳出迴圈 (單步 或 多功)
> waiting 以及 resume 如何運作，需要指導。 hcchen5600 2015/04/27 15:20:02 

error -- 錯誤跳出迴圈
resumeExec() 外部源碼解譯 進入 迴圈
###1. call(ip) 內部編碼 解譯 inner compiledCode interpreter
compiledCode -- 內部編碼 內容
> 建議以 comma(x) 為名。x is anything, 配合 tick(name) 成為 comma(tick('wordName')) 即可編譯 word 進字典。 hcchen5600 2015/04/27 15:25:22 

ip -- 內部編碼 解譯位址
rStk -- 回返堆疊, 主要 存放 回返上層呼叫指令 的 後續 ip
> rstack 或 rStack 不要簡寫。 hcchen5600 2015/04/27 15:26:26 

waiting -- 執意跳出迴圈 (單步 或 多功)
error -- 錯誤跳出迴圈
resumeCall() 內部編碼解譯 進入 迴圈
###2. dStk -- js 表列 (list) 當作 資料堆疊 在指令之間 傳遞資料
dStk=[] -- 清空 資料堆疊 (預設)
> 用得很多，建議單稱 stack , 不要簡寫。

dStk.push(t) -- 將 t 放上 資料堆疊, t 可是 整數, 浮點數, 字串, 表列, 物件 ...
> 用得很多，建議直接命名為 push(t) 。 hcchen5600 2015/04/27 15:28:49 

dStk.length-- -- 若 資料堆疊 非空的, 丟掉最後放上的 資料
t=dStk[dStk.length] -- 讀取 最後放上 資料堆疊 的 t
t=dStk.pop() -- 從 資料堆疊 取出 t
###3. rStk -- js 表列 (list) 當作 回返堆疊 存放 回返上層呼叫指令 的 後續 ip
rStk=[] -- 清空 回返堆疊 (預設)
rStk.push(ip) -- 將 ip 放上 回返堆疊
t=rStk[rStk.length] -- 讀取 最後放上 回返堆疊 的 t
ip=rStk.pop() -- 從 回返堆疊 取出 ip
###4. base -- js 變數 (variable) 解譯整數字串 或 印出整數字串 時的 整數進制基數
base=10 -- 十進制 (預設)
base=16 -- 十六進制
base=2 -- 二進制
###5. nxtTkn -- js 涵式 (function) 取 隨後 以空格區隔的 源碼字串
t=nxtTkn() -- 取 以空格區隔的 隨後源碼字串 t
t=nxtTkn('"') -- 取 空格之後 到 雙引號 " 之間的 隨後源碼字串 t
t=nxtTkn('end-code') -- 取 空格之後 到 end-code 之間的 隨後源碼字串 t
> 建議 support 0x11223344aabbccdd 以 "0x" 開頭的 hexdecimal. hcchen5600 2015/04/27 15:32:43 

###6. fndWrd -- js 涵式 (function) 取 名稱字串 所對應的 指令位址
z=fndWrd(t) -- 取 字串 t 對應 最後定義 指令位址 z (若未定義, 值 undefined)
> 建議稱為 tick(n)  hcchen5600 2015/04/27 15:34:57 

###7. compiledCode -- js 表列 (list) 存放 編碼 (高階指令所呼叫 指令 及 資料)
compiledCode.length -- 下個 編碼 的 存放位址
compiledCode.push(w) -- 將 編碼 w 加入 compiledCode
> 稱為 comma(x) , 配合 tick(n) 使用：comma(tick('namd'))

###8. newWrd -- js 涵式 (function) 定義 新 低階指令
newWrd('doLit',function(){dStk.push(compiledCode[ip++])})
newWrd('exit',function(){ip=rStk.pop()})
> var w = new Word('name');
> last().xt = function(){...}
> last().vid = 'forth';
> ...
> 這樣比較好懂，也符合 forth 的慣例 （例如 immediate 就是等前一個 word 產生之後才填的屬性）   hcchen5600 2015/04/27 16:16:16 

###9. compileCode -- js 涵式 (function) 將 所呼叫 指令/資料 編碼加入 compiledCode
compileCode('doLit',5) -- 編碼 將 doLit 及 5 加入 compiledCode
compileCode('exit') -- 編碼 將 exit 加入 compiledCode
###10. newWrd -- js 涵式 (function) 定義 新 高階指令
xt=compiledCode.length
compileCode('doLit',5),compileCode('exit')
newWrd('five',xt)
###11. lstWrd -- js 變數 (variable) 指向 最後定義的指令
lstWrd.compileOnly=1 -- 最後定義的指令 只能在編譯狀態下執行
lstWrd.immediate=1 -- 最後定義的指令 也能在編譯狀態下執行
> 建議提供 last(void) , 故 last().compileOnly=true; last().immediate=true; 感覺比簡寫好。 hcchen5600 2015/04/27 16:18:15 


###12. vocs -- js 表列 (list) 蒐集 所有的 詞彙
vocs[iv].wrds -- js 表列 (list) 蒐集 詞彙 vocs[iv] 中 所有的 指令
vocs[iv].index -- js 物件 (object) 詞彙 詞彙 vocs[iv] 中 指令的 定義位址 表列
vocs[current] -- 蒐集 新 指令 的 當前詞彙
vocs[context[i]] -- 搜尋 指令 的 指定詞彙 i = 0, 1 2 
> 另一種設計是： vocs = ['forth', 'assembler', 'excel', 'canvas'];  words.forth[] 是 forth vocabulary 下的所有 words, 另有 words.assembler[], words.excel[], 以及 words.canvas[] 等。用哪一種好，應該怎麼決定？  hcchen5600 2015/04/27 16:23:00 
