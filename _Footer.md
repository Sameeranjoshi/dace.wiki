Run on a IPU node from parent folder of the test (`.dacecache/something`):


 `g++ -std=c++17 sample/ipu_test1_main.cpp src/cpu/ipu_test1.cpp src/ipu/device/block_0_0_0.cpp -I/software/graphcore/poplar_sdk/3.3.0/poplar-ubuntu_20_04-3.3.0+7857-b67b751185/include -I../../../dace/runtime/include/ -L/software/graphcore/poplar_sdk/3.3.0/poplar-ubuntu_20_04-3.3.0+7857-b67b751185/lib -lpoplar -lpoputil -lpopops -o ipu_test1`


