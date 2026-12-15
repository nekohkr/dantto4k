# dantto4k

> [!NOTE]
> dantto4k は復号化機能を提供しません。

## 使用方法

### dantto4k.exe
MMTS から MPEG-2 TS への変換を行います。
```
Usage:
  dantto4k [OPTION...] input output ('-' for stdin/stdout)

      --disableADTSConversion   Disable ADTS conversion
      --no-progress             Disable progress display
      --no-stats                Disable packet statistics
      --help                    Show help
```

### BonDriver_dantto4k.dll
リアルタイムで MPEG-2 TS への変換を行う BonDriver です。
BonDriver_dantto4k.ini で設定された BonDriver をロードして、MPEG-2 TS への変換を行います。
dantto4k は 64bit で配布しており、BonRecTest および BonDriver_BDA は 64bit である必要があります。

## ビルド
### Windows
/thirdparty フォルダに tsduck を準備します。
下記の URL から tsduck の binary をダウンロードすることができます。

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
