The OpenHAB server type supports both versions 1 and 2 of OpenHAB.  First, you would define a sitemap and place it in the sitemap folder on the server such as the following (which I called widget.sitemap)

    sitemap widgets
    {
        Frame label="Light Slider"  {
            Switch item=Lights1 mappings=["OFF"="Lights One", "20"="20%", "50"="50%", "100"="100%"]
            Switch item=Lights2 mappings=["OFF"="Lights Two", "20"="20%", "50"="50%", "100"="100%"]
            Switch item=Lights3 mappings=["OFF"="Lights Three", "20"="20%", "50"="50%", "100"="100%"]
            Switch item=Lights4 mappings=["OFF"="Lights Four", "20"="20%", "50"="50%", "100"="100%"]
        }
    
        Frame label="Component Selector" {
            Switch item=Shield
            Switch item=PS4
            Switch item=XBoxOne
            Switch item=PC
            Switch item=WiiU
            Switch item=PS3
        }
    
        Frame label="images"  {
            Image label="PS4" url="http://url/to/PS4.png"
            Image label="XBox One" url="http://url/to/XBoxOne.png"
            Image label="Wii U" url="http://url/to/WiiU.png"
            Image label="XBMC" url="http://url/to/XBMC.png"
            Image label="Steam" url="http://url/to/Steam.png"
            Image label="Chromecast" url="http://url/to/Chromecast.png"
            Image label="PS3" url="http://url/to/PS3.png"
        }
    }

Each frame represents one "widget" which is a set of buttons. The frame label is used on the widget configuration screen to select the button set to use.  The "images" frame is a unique frame used to provide images to the buttons. This is not a selectable widget, but instead provides images for items that have the same label as a specific image.

The server URL you would add in this instance for a sitemap named "widgets" would be
    
    http://<server>:<port>/rest/sitemaps/widgets