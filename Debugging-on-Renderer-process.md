since Cef3 is Multiple-process architecture

how to debug on renderer process 

     -> just attach to the renderer process, the we can debug as ususal.

     -> how to get renderer process,  -> use messagebox to break it :)


             //dev note: multiprocess debuging: renderer process debugger 
            //if you want to break in the renderer process
            //1. set break point after, MessageBox.Show();
            //2. call pop up message box
            //3. then, use Visual studio 2010/2015 to find what process that own the pop up
            // ( Debug-> Attach To Process -> select process the own the pop up
            //4. select process id that is renderer process
            //5. push ok button on the pop msgbox , then debugger will break on the 
            //  break point after popup
