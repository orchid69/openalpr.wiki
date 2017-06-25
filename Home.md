Welcome to the openalpr wiki!
This repogitory was forked from openalpr/openalpr

# Install OpenALPR with lastest Tesseract-OCR and CUDA support

### 1. Make sure that dependencies and required tools are installed
  * `sudo apt-get install --assume-yes libpng12-dev libjpeg62-dev libtiff4-dev zlib1g-dev`
  * `sudo apt-get install --assume-yes build-essential`
  * `sudo apt-get install --assume-yes autoconf automake libtool`
  * `sudo apt-get install --assume-yes git-core`
  * `sudo apt-get install --assume-yes cmake`

### 2. install opencv (tutorial) 
  * http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html  
  * __Compile with -D WITH_CUDA=ON__

### 3. download and install leptonica and tesseract-ocr
  * tesseract-ocr requires leptonica and at least one language package.  
  * https://github.com/DanBloomberg/leptonica
  * https://github.com/tesseract-ocr/tesseract
  * https://github.com/tesseract-ocr/tessdata
  * check Tesseract and leptonica version dependencies [here](https://github.com/tesseract-ocr/tesseract/wiki/Compiling).
 
### 4. compile leptonica:
  * __You must exec `./autobuild` brefore `./configure`.__ See this [issue](https://github.com/tesseract-ocr/tesseract/issues/957) for more details.
```
git clone https://github.com/DanBloomberg/leptonica
cd leptonica
./autobuild__
./configure
make
sudo make install 
```

### 5. compile tesseract:
* Ensure that leptonica and tesseract are corrrect version [here](https://github.com/tesseract-ocr/tesseract/wiki/Compiling)
```
git clone https://github.com/tesseract-ocr/tesseract
cd tesseract
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
```
### 6. clone openalpr repo
```
cd /usr/local/src
git clone https://github.com/openalpr/openalpr.git
```

### 7. update CMakeLists.txt and compile openalpr
```
cd openalpr/src
```
* update CMakeLists.txt to add command below

``` shell
set(OpenCV_DIR "/usr/local/lib")  
set(Tesseract_DIR "path_to_tesseract-ocr")  
set(CMAKE_CXX_FLAGS "-std=c++11") #add a compile option
set(WITH_GPU_DETECTOR "1") #CUDA support
```

* Comipile
```
sudo mkdir build
cd build
sudo cmake ..
sudo make
```
* Add symbolic links to /usr/local/bin/ (or ~/local/bin)
```
cd /usr/local/bin
sudo ln -s /usr/local/src/openalpr/alpr .
sudo ln -s /usr/local/src/openalpr/alprd .
exec -l $SHELL
```

### 8. check CUDA support works
* create file "openalpr.conf" to any location and add text below  

``` shell
detector=lbpgpu
```
See /usr/local/share/openalpr/config/openalpr.defaults.conf for more info.  

* exec alpr
```
wget http://plates.openalpr.com/h786poj.jpg -O lp.jpg
alpr --config openalpr.conf lp.jpg
```
if you have the following message, CUDA support well works 
`--(!)Loaded CUDA classifier` 