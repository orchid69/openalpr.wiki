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
  git clone https://github.com/openalpr/openalpr.git
```

### 7. update CMakeLists.txt and compile openalpr
```
  cd openalpr/src
```
* update CMakeLists.txt

```txt:CMakeLists.txt
    set(OpenCV_DIR "/usr/local/lib")  
    set(Tesseract_DIR "path_to_tesseract-ocr")  
    set(CMAKE_CXX_FLAGS "-std=c++11") #add a compile option
    set(WITH_GPU_DETECTOR "1") #CUDA support
```

* Comipile
```
  mkdir build
  cd build
  cmake ..
  make
```

### 8. check CUDA support works
```
```