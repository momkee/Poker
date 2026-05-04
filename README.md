這個專題主要就是模擬了從發牌、換牌到牌型判斷，最後進行賭金結算的完整遊戲流程
這個頁面有四個不同的按鈕，分別是
發牌、換牌、判斷牌型、下注

發牌就是從洗好的牌堆中取出前 5 張給玩家。
而洗牌方式則是將 52 張牌編號填入陣列，並透過 Shuffle() 方法隨機打亂順序。

換牌就是可以點擊圖片，被點擊的牌會「翻面（顯示背面）」，這代表玩家打算丟棄這張牌。
按下換牌後，程式會檢查哪些牌是背面，並從剩餘的牌堆（第 6 張開始）補足新牌。

判斷牌型就是系統會計算這 5 張牌的「花色出現次數」與「點數出現次數」來判斷我們當前的牌型是甚麼

下注這個按鈕按下去之後它和textbox的enable都會變成false就無法再變動直到牌型判斷的按鈕按下去後才會變成true，而這個動作必須在發牌之前執行否則會顯示錯誤
按下下注後，程式會先檢查 textBox 的金額並從總金額扣除，然後在判斷牌型的按鈕按下後才會加扣款

其中有一些快捷鍵（如 Q、W、E...）在發牌後可以按然後牌就會自動變成那個快捷鍵所對應的牌型
<img width="903" height="683" alt="image" src="https://github.com/user-attachments/assets/e969f327-d233-4aa4-be7a-4902aff50bad" />

判斷牌型的按鈕按下後如果最終結果是雜牌的話畫面會變成紅的並跳出提示，反之則變成綠的
<img width="907" height="684" alt="image" src="https://github.com/user-attachments/assets/39511fd9-a6ac-440c-b1f0-abc97c5e07b9" />
<img width="899" height="689" alt="image" src="https://github.com/user-attachments/assets/88ec5ee2-b115-464b-bce8-bb9a80a67d25" />
