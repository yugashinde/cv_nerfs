
# describing what you did + choices I maid

presentation slide deck : https://docs.google.com/presentation/d/1T0bOrX5272IIsgiXB8YOo81p1MKQZ1_HhpiLue_SijA/edit?usp=sharing 

1a positional_encoding
transform coordinates using sine and cosine functions at different frequencies

1b Model2d

2D image-fitting model using an MLP
Input is x,y coordinates 
Output is RGB of pixel 

Model 2D Changes to reach threshold 30+ 
tried only adding more filter size, psnr threshold didn't pass the threshold of 30 
added another layer of hidden node in given model2D

results 

Freq 0 :
Iteration 10000  Loss: 0.0257  PSNR: 15.90 Time: 0.00 secs per iter 50.91 secs in total

Freq 3 : 
Iteration 10000  Loss: 0.0040  PSNR: 23.97 Time: 0.01 secs per iter 50.20 secs in total

Freq 6 : Iteration 10000  Loss: 0.0001  PSNR: 38.54 Time: 0.00 secs per iter 48.21 secs in total
- best pick freq 6 - more frequencies let the network represent finer detail

2 get_rays 
we calculate camera rays for every pixel.
rays travel from the camera through the scene.
Using the camera intrinsic matrix and camera-to-world transformation, we calculate the origin and direction of each ray.

3 sample_points_from_rays
sample between the near and far thresholds.
ray is divided into multiple intervals, and we randomly select a point from each interval during training.
we use 64 samples per ray.

4 compute_compositing_weights
calculate the compositing weights.
weights determine how much each sampled point contributes to the final pixel color.
use volume density and the distance between consecutive samples to calculate these weights
Points that are more likely to be visible contribute more to the final color

5 render_image_nerf
putting it all together and analyzing the project! 

# challenges you faced
 get rays 
- in understanding torch.meshgrid adn torch.stack etc
- mainly how to make 2D points into 3D was hard to understand

sample_points_from_rays

- hard to understand conceptually
- in coding I followed the equation given

GPU issues : were a consant issue but I was able to finish this projects by taking breaks between all the coding and testing 

# AI usage 

Ai usage for sample_points_from_rays + compute_compositing_weights were difficult concepts to understand but all code taken form ai is understood. 
