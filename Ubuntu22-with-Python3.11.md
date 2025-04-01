### Libraries
* CMake `3.12` or higher

  ```shell
  sudo apt install cmake
  ```

* [rocDecode](https://github.com/ROCm/rocDecode)

  ```shell
  sudo apt install rocdecode-dev
  ```

* [DLPack](https://pypi.org/project/dlpack/)
  
  ```shell
  sudo apt install libdlpack-dev
  ```

* Set Python3.11 and Python3.11 PIP for your use case

  ```shell
sudo add-apt-repository ppa:deadsnakes/ppa \
    && sudo apt-get update \
    && sudo apt-get install -y python3.11 python3.11-dev
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 1 && \
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.11 1 && \
curl -sS https://bootstrap.pypa.io/get-pip.py | python3.11 && \
sudo ln -sf /usr/bin/pip3.11 /usr/bin/pip3 && \
sudo ln -sf /usr/bin/pip3.11 /usr/bin/pip
  ```

* [PyBind11](https://github.com/pybind/pybind11)

  ```shell
(git clone -b v2.11.1 https://github.com/pybind/pybind11; cd pybind11; mkdir build; cd build; cmake -DDOWNLOAD_CATCH=ON -DDOWNLOAD_EIGEN=ON ../; make -j$(nproc); sudo make install)
    
  ```

* [pkg-config](https://en.wikipedia.org/wiki/Pkg-config)

  ```shell
  sudo apt install pkg-config
  ```

* [FFmpeg](https://ffmpeg.org/about.html) runtime and headers - for tests and samples

  ```shell
  sudo apt install libavcodec-dev libavformat-dev libavutil-dev
  ```

> [!IMPORTANT]
> * Required compiler support
>   * C++17
>   * Threads

>[!NOTE]
> * All package installs are shown with the `apt` package manager. Use the appropriate package manager for your operating system.

### Source install

To build rocPyDecode from source and install, follow the steps below:

* Clone rocPyDecode source code

```shell
git clone https://github.com/ROCm/rocPyDecode.git
```

#### CMake install

* Instructions for building rocPyDecode with the **CMake**
  + Set the above requirements 

  + run the below commands to build rocPyDecode:
  ```shell
  cd rocPyDecode
  mkdir build && cd build
  cmake ../
  make -j8
  sudo make install
  ```
>[!IMPORTANT]
> Python module: To use python module, set PYTHONPATH:
>   + `export PYTHONPATH=/opt/rocm/lib:$PYTHONPATH`


>[!IMPORTANT]
ImportError: /home/AMD/lakshmi/miniconda3/envs/py_3.11/bin/../lib/libstdc++.so.6: version `GLIBCXX_3.4.30' not found (required by /opt/rocm/lib/rocpydecode.cpython-311-x86_64-linux-gnu.so)

conda install -c conda-forge gcc=12.1.0