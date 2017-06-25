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
  * ~~http://www.leptonica.org/source/leptonica-1.70.tar.gz~~
  * ~~https://tesseract-ocr.googlecode.com/files/tesseract-ocr-3.02.02.tar.gz~~
  * ~~https://tesseract-ocr.googlecode.com/files/tesseract-ocr-3.02.eng.tar.gz~~
  * __https://github.com/DanBloomberg/leptonica__
  * __https://github.com/tesseract-ocr/tesseract__
  * __https://github.com/tesseract-ocr/tessdata__
  * __check Tesseract and leptonica version dependencies [here](https://github.com/tesseract-ocr/tesseract/wiki/Compiling).__
  * ~~move the downloaded tarballs to some directory. I will assume that they are located at /usr/local/src/openalpr/. ~~
 
4. unpack the tarballs: 
  * ~~tar xf /usr/local/src/openalpr/tesseract-ocr-3.02.02.tar.gz ~~
  * ~~tar xf /usr/local/src/openalpr/tesseract-ocr-3.02.02.eng.tar.gz~~
  * ~~tar xf /usr/local/src/openalpr/leptonica-1.70.tar.gz~~
 
5. compile leptonica:
  * ~~cd  /usr/local/src/openalpr/leptonica-1.70/~~
  * `cd _your_leptonica_directory_`
  * ./configure --prefix=/usr/local
  * make
  * make install
 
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