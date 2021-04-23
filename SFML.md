#### Go to https://www.sfml-dev.org/download.php and downland your version (I use VS Community and watch out configuration <x86 or x64>. Unpack in selected location. 

#### Next do in VS. Go to: https://www.sfml-dev.org/tutorials/2.5/start-vc.php. Open VS and new empty project. Add first cpp file (main.cpp)
Dynamic or static linking??

### Dynamic linking
* Open Project->Properties (Configuration: All configurations !!!)
* Do pic 1,2,3 (not 4)
   * C/C++ -> General -> Additional Include Directories -> **path in your computer, example: _C:\SFML-2.2\include_**
   * Linker -> General -> Additional Library Directories -> **example: _C:\SFML-2.2\lib_**
   * Linker -> Input -> Additional Dependencies -> **sfml-graphics.lib; sfml-window.lib; sfml-system.lib; sfml-audio.lib; sfml-network.lib sfml-main.lib** or less or more if needed
* Copy files from SFML->bin folder and paste at location your project file (main.cpp)
* Run example code 

### Static linking
* Open Project->Properties
* Do pic 1,2,4
   * C/C++ -> General -> Additional Include Directories -> **path in your computer, example: _C:\SFML-2.2\include_**
   * Linker -> General -> Additional Library Directories -> **example: _C:\SFML-2.2\lib_**
   * C/C++ -> Preprocessor -> add **SFML_STATIC;**
* Change => Configuration: Debug ! (at the top of the window)
* Linker -> Input -> Additional Dependencies -> **opengl32.lib;openal32.lib;freetype.lib;winmm.lib;gdi32.lib;flac.lib;vorbisenc.lib;vorbisfile.lib;vorbis.lib;ogg.lib;ws2_32.lib;sfml-graphics-s-d.lib;sfml-window-s-d.lib;sfml-system-s-d.lib;sfml-audio-s-d.lib;sfml-network-s-d.lib;**
* Change => Configuration: Release !
* Linker -> Input -> Additional Dependencies -> **opengl32.lib;openal32.lib;freetype.lib;winmm.lib;gdi32.lib;flac.lib;vorbisenc.lib;vorbisfile.lib;vorbis.lib;ogg.lib;ws2_32.lib;sfml-graphics-s.lib;sfml-window-s.lib;sfml-system-s.lib;sfml-audio-s.lib;sfml-network-s.lib;**
* Run example code


### Example code: 
```#include <SFML/Graphics.hpp>

int main()
{
    sf::RenderWindow window(sf::VideoMode(200, 200), "SFML works!");
    sf::CircleShape shape(100.f);
    shape.setFillColor(sf::Color::Green);

    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }

        window.clear();
        window.draw(shape);
        window.display();
    }

    return 0;
}
```

## More:
* https://www.sfml-dev.org/faq.php#build-link-static
* https://en.sfml-dev.org/forums/index.php?topic=21835.0
* https://en.sfml-dev.org/forums/index.php?topic=17694.0
* https://www.youtube.com/watch?v=uc0RSR9i1tM