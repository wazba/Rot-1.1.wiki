The Rot 1.1 library contains now only one, but powerfull command. It is the rotX-command. So you can encode rot with this command by following my istructions. If you dont know what the "rot" stand for, check it [here](https://en.wikipedia.org/wiki/ROT13)!

### rotX-command
When you use “rotX” command you have to type “Rot.rotX()”. Then you must give two arguments. The first argument stand for the number of rot what you want use. Example in rot 13 the H-charter is U. The second argument is the text input.  
Simply the rotX-command translate the second arguments in rot-language that you give in first argument.

EXAMPLE:
`import Rot;`
`print(Rot.rotX(13, "Hello world!"));`
The output of this code will be "Uryyb jbeyq!". So that code will translate the "Hello world!" to rot-13.