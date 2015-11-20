components_README.md



## System dependencies

The server needs to have ffmped installed, as well as ffprobe

### ffmpeg installation and libraries 
ffmpeg is best installed using brew with the following libraries 

for linux servers deployment, then `linuxbrew` can be used

```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/linuxbrew/go/install)"
```
for os x 

<!-- ———

  170  brew install ffmpeg --with-faac --with-fdk-aac --with-ffplay --with-fontconfig --with-freetype --with-frei0r --with-libass --with-libbluray --with-libcaca --with-libquvi --with-libsoxr --with-libssh --with-libvidstab --with-libvorbis --with-libvpx --with-opencore-amr --with-openjpeg --with-openssl --with-rtmpdump --with-schroedinger --with-speex  --with-theora --with-tools  --with-webp --with-x265 --with-zeromq --enable-gpl --enable-libx264 --enable-libmp3lame --enable-nonfree --enable-libaacplus

  171  brew install ffmpeg --with-faac --with-fdk-aac --with-ffplay --with-fontconfig --with-freetype --with-frei0r --with-libass --with-libbluray --with-libcaca --with-libquvi --with-libsoxr --with-libssh --with-libvidstab --with-libvorbis --with-libvpx --with-opencore-amr --with-openjpeg --with-openssl --with-rtmpdump --with-schroedinger --with-speex  --with-theora --with-tools  --with-webp --with-x265 --with-zeromq --enable-gpl --enable-libx264 --enable-libmp3lame --enable-nonfree --enable-libaacplus  --enable-libxml2

  172  ffmpeg
  173  brew install ffmpeg --with-faac --with-fdk-aac --with-ffplay --with-fontconfig --with-freetype --with-frei0r --with-libass --with-libbluray --with-libcaca --with-libquvi --with-libsoxr --with-libssh --with-libvidstab --with-libvorbis --with-libvpx --with-opencore-amr --with-openjpeg --with-openssl --with-rtmpdump --with-schroedinger --with-speex  --with-theora --with-tools  --with-webp --with-x265 --with-zeromq --enable-gpl --enable-libx264 --enable-libmp3lame --enable-nonfree --enable-libaacplus  --enable-libxml2
  174  brew info ffmpeg

  175  brew install ffmpeg —with-fdk-aac --with-ffplay --with-freetype --with-frei0r --with-libass --with-libvo-aacenc --with-libvorbis --with-libvpx --with-opencore-amr --with-openjpeg --with-opus --with-rtmpdump --with-schroedinger --with-speex --with-theora --with-tools

—————-

I then concluded that the most likely combonation is the following, but haven’t had a chance to test if it is the case, let me know if you do find out. -->

```bash
$ brew install ffmpeg —enable-gpl --enable-version3 --enable-avresample --enable-libx264 -- nable-libmp3lame -- nable-libvo-aacenc --enable-libxvid --enable-libvorbis --enable-libvpx
```

if forgo some of the libary you can always added using 
```bash
brew reinstall ffmpeg # and name of the libary
```
TODO: verify if above libraries are the right dependencies 
<!-- or if need any other from commented out once -->
