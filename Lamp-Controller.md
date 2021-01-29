# LampController
This is the global class, this class contains the lamps. The lamps can be added to the playing field. By doing this it allows us to update tell the class at which coordinate you want a certain color, the class will then figure out which lamp and led it needs to update. This class will also take care of sending the byte arrays to the lamps.

# Lamp
This class contains the led lights that are in the lamp. A lamp consists of 38 lights. The lamp contains a grid with all the lights in it. The lamp can check whether the requested coordinate is inside its range, if it's outside of the range it will pick the lamp that is the closest to the requested coordinate.

# Light
This class contains the RGB values of the led. You can set it with an array or update every value by itself

# Led
Every Led has a dim value and a color(rgb) value. The color value can is 1 byte so 0 - 255 