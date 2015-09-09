## Welcome to the Laser Object Tracker (LoT) wiki!

Here you can find the official documentation about the LoT project.

LoT is an embedded system designed to automatically track and point a ball. This system is made of the Raspberry Pi board (model B) and its camera. This camera takes screenshots every 50ms. It uses image processing technics to detect the object position inside the 3D space. Based on it, we are able to observe a motion change in terms of position by doing a comparison between the previous and the next screenshots. Then, we can activate servomotors to move the camera in the direction of the ball. We align its center in order to match the center of the ball. To prove visually the success and make it funny, we decided to add a laser which points the ball!

This sytem is not a real time system to itself because we can't access to the servomotor position. Actually they have an internal servoing but it is not easily accessible. The solution was to take apart the servomotor and sold a wire to get its position in real-time, and then implement a strong closed-loop system. It was not possible in terms of the project time constraints. So after sending them a command, we have to wait for a fixed time in order to be sure that they reached the position we want to. In this case, there is no need for a feedback control but, again, if you get access to the position signals, we recommand to implement it for robustness. 

-----------------------------------
### How to compute the ball center?
We decided to use the centroid. Here is an example of how we compute the ball center:

```cpp
//We go across every pixel on the X axis… 
for( x = 0; x < im_gray.cols; x++) 
{ //…and on the Y axis  
  for( y = 0; y < im_gray.rows; y++)  
  {   //if the pixel is white   
    if (im_gray.at<uchar>(Point(x,y))==255)
      {    //We take it for the centroid computation    
        sum_x += x;    
        sum_y += y;    
        nbPixels++;    
      }   
   } 
}  //We compute the center in terms of pixels by doing an average 
   //of the sums on X and Y axis. 
center.x = sum_x / nbPixels; 
center.y = sum_y / nbPixels;
```
Obviously, this technic is not perfect and only gives us an approximated centroid. It depends on our ability to match the color of the ball with the image processing. The more we get this color, the more we avoid bad detections. But it is sufficient for this application.
Now, we get the center of the object as we can see below:

![alt tag] (https://cloud.githubusercontent.com/assets/10380160/7783507/421344c0-0145-11e5-99de-8b400a545f27.png)
 
The problem is the coordinate system which is not well oriented. We have to convert the old pixel system into a new centered angle system:

![alt tag] (https://cloud.githubusercontent.com/assets/10380160/7783554/488df5ec-0146-11e5-9e7d-0fa5398b300e.png)

In this case, we are able to compute the center of the object related to the image center, and the angle shifts on X and Y.
```cpp
// computation of the ball center relative to the center of the image (pixels). 
shift_pixel_x = (center.x - (im_gray.cols/2+1)); 
shift_pixel_y = ((im_gray.rows-center.y) - (im_gray.rows/2+1));

// conversion (approximation) pixel to degree. 
// 54 and 41 correspond to the aperture on X and Y of the camera
ecart_angle_x = (shift_pixel_x * ((FACTEUR_DECIMAL*54) / im_gray.cols))/FACTEUR_DECIMAL; 
ecart_angle_y = (shift_pixel_y * ((FACTEUR_DECIMAL*41) / im_gray.rows))/FACTEUR_DECIMAL;
```

Then we add the actual position value of the servomotors to the angle shift:

```cpp
relative_angle_x = relative_angle_x + ecart_angle_x; 
relative_angle_y = relative_angle_y + ecart_angle_y;
```
After that, we send these values to the servo command function:
```cpp
// We define the stops 
if ((tmp_relative_angle_x >= -90) and (tmp_relative_angle_x <= 90) and (tmp_relative_angle_y <= 30) and (tmp_relative_angle_y >= -90)) 
{  
// The first parameter corresponds to the absolute angle value 
// The second paramter refers to the corrsponding GPIO (X or Y axis of the servo) 
set_servo_angle(relative_angle_x,17); 
set_servo_angle(relative_angle_y,18); 
// Add a temporization to be sure that the servos reached the position we commanded. 
usleep(150*1000);
}
```
The function `set_servo_angle()` comes from particular functions of a librairy which uses the DMA and the hardware PWM generator of the Raspberry Pi, in order to redirect the PWM signal onto the GPIO we want. It is described below:
```cpp
void set_servo_angle(signed int angle, int gpio)  
// if gpio = 17 then horizontal command, if gpio=18, then vertical command. 
{  
  if (gpio == 17)  
  {    
    if(first_use_0 == 0)    
    {    
      clear_channel_gpio(0, gpio);   
    }   
    //works from -90° to +90°   
    add_channel_pulse(CHANNEL, gpio, 0, 1850-angle);    
    first_use_0 = 0;    
  }  
  else if (gpio == 18)  
  {      
    if(first_use_1 == 0)    
    {    
      clear_channel_gpio(0, gpio);   
    } 
    //works from -90° to 30°   
    add_channel_pulse(CHANNEL, gpio, 0, 1932+angle);   
    first_use_1 = 0;    
  }  
  else
  {   
    printf("Incorrect. Please try another value.\n");  
  }
}
```
This documentation is not complete. If you want to know more about this project, please do not hesitate to leave a comment!

@BTR Team.
