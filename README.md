## MiniJudgeSystem

main.pyの実行結果が、想定する入出力と一致しているかを判定するシェルスクリプト

## ターミナルでの表示
- AC：実行が成功し、出力結果とoutput.txtの内容が完全一致した場合
- WA：実行が成功し、出力結果とoutput.txtの内容が完全一致しなかった場合
- RE：実行時にエラーが起こった場合

## main.py

判定したいPythonプログラム

## input.txt, output.txt

想定する入出力

## stdout.txt

実際に実行した際の標準出力

## stderr.txt

Python実行時の標準エラー出力

## 実行手順

1. main.py, input.txt, output.txtを記入する

2. 下記のコマンドを実行

```sh
sudo ./judge.sh
```
