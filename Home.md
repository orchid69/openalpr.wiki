Welcome to the openalpr wiki!
This repogitory was forked from openalpr/openalpr

# Install OpenALPR with lastest Tesseract-OCR and CUDA support

1. Make sure that dependencies and required tools are installed
  * `sudo apt-get install --assume-yes libpng12-dev libjpeg62-dev libtiff4-dev zlib1g-dev`
  * `sudo apt-get install --assume-yes build-essential`
  * `sudo apt-get install --assume-yes autoconf automake libtool`
  * `sudo apt-get install --assume-yes git-core`
  * `sudo apt-get install --assume-yes cmake`

2. install opencv (tutorial) 
  * http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html  
  * __Compile wiht -D WITH_CUDA=ON__

3. download and install leptonica and tesseract-ocr
  * tesseract-ocr requires leptonica and at least one language package.  
  * https://github.com/DanBloomberg/leptonica
  * https://github.com/tesseract-ocr/tesseract
  * https://github.com/tesseract-ocr/tessdata
  * check Tesseract and leptonica version dependencies [here](https://github.com/tesseract-ocr/tesseract/wiki/Compiling).
 
4. compile leptonica:
```
  * git clone https://github.com/DanBloomberg/leptonica
  * cd leptonica
  * __./autobuild__
  * ./configure
  * make
  * sudo make install 
```

6. compile tesseract:
  * cd /usr/local/src/openalpr/tesseract-ocr/
  * ./autogen.sh
  * ./configure
  * make
  * sudo make install
  * sudo ldconfig

7. clone the openalpr repo to /usr/local/src/openalpr/ directory
  * cd /usr/local/src/openalpr/
  * git clone https://github.com/openalpr/openalpr.git

8. update CMakeLists.txt compile openalpr
  * cd /usr/local/src/openalpr/openalpr/
  * gedit CMakeLists.txt &
    * SET(OpenCV_DIR "/usr/local/lib")
    * SET(Tesseract_DIR "/usr/local/src/openalpr/tesseract-ocr")
  * cmake ./
  * make