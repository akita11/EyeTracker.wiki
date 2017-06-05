Welcome to the EyeTracker wiki!

以下にFAQを記載する。

- 重心計算はいつ行われるか

カメラ入力のFVAL立ち下がりタイミングで重心計算処理を開始。

- S, SX, SYはいつ出力されるのか

重心処理計算終了後UARTを介してS, SX(除算前), SY(除算前)を16進数のアスキーコードで出力する。