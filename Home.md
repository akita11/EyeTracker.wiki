Welcome to the EyeTracker wiki!

以下にFAQを記載する。

- Windows10上でISE14.7を動作させるには

XilinxからWindows 10での動作保証はされていません。これらの回避策として仮想環境上でLinux OS(具体的にはCentOS)上で動作させることを推奨しているようです。Support OSはWindows 7までなのでWindows 8以降は仮想環境/Linux OS上でISEを実行ください。 

- Console上でbitstreamを生成するには

designs\FPGAディレクトリ下で下記コマンドを実行する

-- Windows

> <Xilinx Dir>settinhs64.bat
> run_generate_bitstream.bat

-- Linux

% source <Xilinx Dir>settinhs64.csh
% sh run_generate_bitstream.sh

- 重心計算はいつ行われるか

カメラ入力のFVAL立ち下がりタイミングで重心計算処理を開始。

- S, SX, SYはいつ出力されるのか

重心処理計算終了後UARTを介してS, SX(除算前), SY(除算前)を16進数のアスキーコードで出力する。