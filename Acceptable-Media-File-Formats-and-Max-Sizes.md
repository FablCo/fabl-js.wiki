## Formats
### Audio files
Acceptable formats(extensions) for Audio files should be considered the next: 
- MP3;
- Flac;
- OGG;
- M4A;
- AAC;
- WAV.

MID format will not proceed by Zencoder.

Others are not yet supported.

_**Note:** If extension you need is not mentioned in the scope, please, do not hesitate to contact FABL developers team._

### Video files
Acceptable formats for Video are:
- MP4;
- AVI;
- MPG;
- FLV;
- WMV;
- 3GP;
- MKV;
- MOV;
- WebM.

_**Note:** If extension you need is not mentioned in the scope, please, do not hesitate to contact FABL developers team._

### Image files
Currently FABL support and maintain huge range of image formats. The process of maintaining includes converting in JPEG almost every image you will upload.

Exceptions are:
* PNG - it is processed without converting;
* SVG, GIF - this formats need to be included in the Code element as _`src`_ attribute of `<img>` tag

_**Note:** If extension you need is not supported, please, do not hesitate to contact FABL developers team._

## Max Size of files
Max size of uploaded media is restricted up to **1Gb**.

For correct uploading of large files you need to be patient until all background jobs are finished. Please, pay attention on loading spinner, it will proceed while file is uploaded. From that point of view it is a good trigger to know that your file is not yet uploaded. As it has been said earlier, you need to wait until all background jobs are finished.

Timeouts for processing files before them to be considered as broken or unfinished are set as follows:
* for **Image** it is **10 min**;
* for **Audio** it is **1 hour**;
* for **Video** it is **10 hours**.

After that period of time either your files will be uploaded or the error will be shown. 

For **Images** suggestions is the next: for appropriate depicting of images, resolution and dpi complementary to each other. Your image resolution can be 4000x4000 and more while dpi about 300. From the other hand your image could be 4800dpi but resolution should be approximately 2000x2000. However it is not a silver bullet. Solution, when "the larger - the better", is a working variant as well.