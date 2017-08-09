In the opengl fragment shaders there are some cases that you need to access more than one texture (like NV12 picture format that you have 2 separate texture, 1 for y and 1 for uv)

In such cases you can use texture items to define more than one , the steps is as below:

//----------------- define first texture ---------------------

glActiveTexture(GL_TEXTURE0); //the first texture

glBindTexture(GL_TEXTURE_2D, texture1); //bind it to a texture 

// here define texture parameters

glUniform1i(glGetUniformLocation(program, "s_luma_texture"), 0); //here we define texture item 0

//----------------- define second texture ---------------------

glActiveTexture(GL_TEXTURE1); //the second texture

glBindTexture(GL_TEXTURE_2D, texture2);  

// here define texture2 parameters

glUniform1i(glGetUniformLocation(program, "s_chroma_texture"), 1); //here we define texture item 1