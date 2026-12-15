# dantto4k

> [!NOTE]
> dantto4kは復号化機能を提供しません。

## 使用方法

### dantto4k.exe
MMTSからMPEG-2 TSへの変換を行います。
```
Usage:
  dantto4k [OPTION...] input output ('-' for stdin/stdout)

      --disableADTSConversion   Disable ADTS conversion
      --no-progress             Disable progress display
      --no-stats                Disable packet statistics
      --help                    Show help
```

### BonDriver_dantto4k.dll
リアルタイムでMPEG-2 TSへの変換を行うBonDriverです。
BonDriver_dantto4k.iniで設定されたBonDriverをロードして、MPEG-2 TSへの変換を行います。
dantto4kは64bitで配布しており、BonRecTestおよびBonDriver_BDAは64bitである必要があります。

#### Mirakurunでの動作
PT4Kで動作する場合、チャンネル再生まで15～20秒かかるため、Mirakurunのtimeout(20秒)を超える場合があります。
Mirakurunのソースコードを修正してtimeoutを30秒以上に変更する必要があります。

https://github.com/Chinachu/Mirakurun/blob/master/src/Mirakurun/Tuner.ts

## ビルド
### Windows
/thirdpartyフォルダにtsduckを準備します。
下記のURLからtsduckのbinaryをダウンロードすることができます。

- https://github.com/tsduck/tsduck/
### Ubuntu

```bash
sudo apt install make g++ libssl-dev pkgconf

git clone https://github.com/nekohkr/dantto4k.git
cd dantto4k
git submodule update --init --recursive

cd thirdparty/tsduck
scripts/install-prerequisites.sh
make -j10
make install

cd ../..
make
make install
```

## References
- ARIB STD-B32
- ARIB STD-B60
- [superfashi/FFmpeg](https://github.com/superfashi/FFmpeg)
- b61decoder
