<1周目（受信のターン）>  
receiveData()　受信する  
↓  
processMessages() `\n`までを切り出して、Messageクラスに渡し、パース  
↓  
handleCommand()　CommandがQUITのとき  
↓  
handleQuit() handleQuit()を実行する  
- QUITを読み取り、
- ERRORを送信バッファに積んで
- 「切断予約の付箋」を貼るだけ（まだ切断しない）

<2周目（送信のターン）>  
setPollEvents()  
↓  
poll()  
↓  
sendData()  
↓  
removeClient()  
- ERROR を最後まで send() し切った瞬間に、ソケットを閉じてクライアントを削除する  