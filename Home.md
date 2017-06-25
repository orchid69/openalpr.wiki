Welcome to the openalpr wiki!
This repogitory was forked from openalpr/openalpr

# Install OpenALPR with lastest Tesseract-OCR and CUDA support
## My environments
  * OS: Debian jessie or Ubuntu 14.04
  * GPU: GeForce GTX 1080Ti
  * Leptonica: 1.74.3
  * Tesseract: 4.00
  * CUDA: 8.0
  * OpenCV: 2.4.13
  * OpenALPR: 2.3.0

## Install

### 0. Before install
Install [CUDA](http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html).

### 1. Make sure that dependencies and required tools are installed
  * `sudo apt-get install --assume-yes libpng12-dev libjpeg62-dev libtiff4-dev zlib1g-dev`
  * `sudo apt-get install --assume-yes build-essential`
  * `sudo apt-get install --assume-yes autoconf automake libtool`
  * `sudo apt-get install --assume-yes git-core`
  * `sudo apt-get install --assume-yes cmake`

### 2. Install opencv (manually compile required) 
  * http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html  
  * __Compile with -D WITH_CUDA=ON__

### 3. Download leptonica and tesseract-ocr
  * tesseract-ocr requires leptonica and at least one language package.  
  * https://github.com/DanBloomberg/leptonica
  * https://github.com/tesseract-ocr/tesseract
  * https://github.com/tesseract-ocr/tessdata
  * check Tesseract and leptonica version dependencies [here](https://github.com/tesseract-ocr/tesseract/wiki/Compiling).
 
### 4. Compile leptonica
__You must exec `./autobuild` brefore `./configure`.__ See this [issue](https://github.com/tesseract-ocr/tesseract/issues/957) for more details.

```
git clone https://github.com/DanBloomberg/leptonica
cd leptonica
./autobuild
./configure
make
sudo make install 
```
If error occurs, see [compile leptonica](https://github.com/tesseract-ocr/tesseract/wiki/Compiling)

### 5. Compile tesseract
Ensure that leptonica and tesseract are corrrect version [here](https://github.com/tesseract-ocr/tesseract/wiki/Compiling).

```
git clone https://github.com/tesseract-ocr/tesseract
cd tesseract
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
```
### 6. Download openalpr
```
cd /usr/local/src
git clone https://github.com/openalpr/openalpr.git
```

### 7. Update CMakeLists.txt and compile openalpr
```
cd openalpr/src
```
Update CMakeLists.txt to add command below.

``` shell
set(OpenCV_DIR "/usr/local/lib")  
set(Tesseract_DIR "path_to_tesseract-ocr")  
set(CMAKE_CXX_FLAGS "-std=c++11") #add a compile option
set(WITH_GPU_DETECTOR "1") #CUDA support
```

Comipile.
```
sudo mkdir build
cd build
sudo cmake ..
sudo make
```

Add symbolic links to /usr/local/bin/ (or ~/local/bin).

```
cd /usr/local/bin
sudo ln -s /usr/local/src/openalpr/alpr .
sudo ln -s /usr/local/src/openalpr/alprd .
exec -l $SHELL
```

### 8. Check CUDA support works
Create file "openalpr.conf" to any location and add text below.  

``` shell
detector=lbpgpu
```
See /usr/local/share/openalpr/config/openalpr.defaults.conf for more info.  

Exec alpr command.  

```
wget http://plates.openalpr.com/h786poj.jpg -O lp.jpg
alpr --config openalpr.conf lp.jpg
```
If you have the following message, CUDA support well works.  

```
--(!)Loaded CUDA classifier
plate0: 10 results
    - 786P0	 confidence: 89.2579
    - 786PO	 confidence: 79.1564
    - 786PQ	 confidence: 78.4114
    - 7860	 confidence: 78.3574
    - 786PD	 confidence: 75.0771
    - 786PU	 confidence: 73.1892
    - 786PG	 confidence: 72.8831
    - 786PB	 confidence: 70.8436
    - 786P	 confidence: 69.4474
    - 786O	 confidence: 68.2558
```

If you have the following message, CUDA support is not working. Compile again from scratch.

```
Error: GPU detector requested, but GPU extensions are not compiled.  Add COMPILE_GPU=1 to the compiler definitions to enable GPU compilation.
plate0: 8 results
    - 786P0	 confidence: 90.1703
    - 786PO	 confidence: 85.579
    - 786PQ	 confidence: 85.3442
    - 786PD	 confidence: 84.4616
    - 7B6P0	 confidence: 69.4531
    - 7B6PO	 confidence: 64.8618
    - 7B6PQ	 confidence: 64.627
    - 7B6PD	 confidence: 63.7444

```