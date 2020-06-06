RsMapper was designed around customization from the start. It's very easy to add your own custom redstone parts. This ease will increase as later versions come out, however for now you will have to write some JSON code.

# Creating the Image
The image is what represents the component. It's what shows up in the GUI. 

When creating an image there are some things to take into account:
* Large images (over 50px) will become distorted due to RsMapper shrinking them down.
* The image must be square or else you will run into stretching and squishing problems.
* The less detail, the better. Remember the simplicity of _Minecraft_'s graphics.

Once you've created your image, locate your RsMapper folder, then navigate to `Imgs`, and drop the image here.
_(Note: You technically don't need to put your image in the Imgs folder, however this may become requirement in later_
_updates. It also helps keep things organized._

# Json Settings
Next, locate the `Components.json` file within the RsMapper folder. This file contains the properties of all
redstone components.

To the bottom of this file, but before the final bracket and curly bracket, add in this code and change the properties to fit your needs:

    {

                "name": "<Name of Component>",
                "type": "<input, Output, Inline, or Logic>",
                "image": "\\Imgs\\<Image file>",
                "info": "<Brief description of the component>",
                "acceptswire": "<yes or no>"

    },

The `acceptswire` property might seem vague. This property determines if redstone wire automatically points toward this part.


The next time you open RsMapper, you should find that your custom component is now in the parts list. I do plan to add a tool within the application itself to help simplify this process even further.

