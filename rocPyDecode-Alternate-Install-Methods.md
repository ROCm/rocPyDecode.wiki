### Alternate Source installs

To build rocPyDecode from source and install, follow the steps below:

* Clone rocPyDecode source code

```shell
git clone https://github.com/ROCm/rocPyDecode.git
```

#### CMake install

* Instructions in main readme

#### Pip3 install

```shell
cd rocPyDecode
sudo pip3 install .
```
>[!NOTE]
> `sudo` access is required

#### Creating python distribution wheel
* Option 1:
```shell
cd rocPyDecode
sudo python3 build_rocpydecode_wheel.py
```
* Option 2:
```shell
cd rocPyDecode
sudo python3 setup.py bdist_wheel
```
>[!NOTE]
> * Generated `.whl` file will be located under subfolder `./dist/`
> * `sudo` access is required

#### docker environment install

```shell
cd rocPyDecode
python rocPyDecode-docker-install.py 
```
>[!NOTE]
> Do NOT use `sudo`

### creating rocPyDecode conda package
* Information on how to create and install rocPyDecode conda package is located [here](https://github.com/ROCm/rocPyDecode/blob/develop/conda-recipe/README.md).
