# バッチサイズなどを2のN乗にした方がパフォーマンスが良いかについて
## 結論
cuDNN v7.6.3以上なら自動的にパディングされるので、あまり気にしなくていいと思われる。  
適切なサイズにしておくとパディングが発生しないので、少し早くなる。

### 適切なサイズ
バッチサイズと入出力チャネル数は最低でも64の倍数、理想的には256の倍数が良いさそうだが、正直言ってよくわからない。  

入力チャネルと出力チャネルの両方は8の倍数にするとTensor Coresが有効になると書かれているが、stride=2の設定で入力チャネルが3よりもパディングして4にした方が速くなる実験結果が示されている。(チャネル数を一つずつ変えた時に4,8,16で大きく性能が改善している。)  
ただし、この結果はcuDNN v7.5によるもの。

また、GPUのSM(streaming multiprocessor)の数も関係してくるようだが、これは2のN乗の個数ではない。

画像のサイズやカーネルサイズも関係してくるが、いずれも奇数なので、バッチサイズや入出力チャネル数を64の倍数にすることに変わりはない。

## reference
* [Convolutional Layers User Guide](https://docs.nvidia.com/deeplearning/performance/dl-performance-convolutional/index.html)
* [NVIDIA Deep Learning Performance](https://docs.nvidia.com/deeplearning/performance/index.html)
* [Tips for Optimizing GPU Performance Using Tensor Cores](https://developer.nvidia.com/blog/optimizing-gpu-performance-tensor-cores/)