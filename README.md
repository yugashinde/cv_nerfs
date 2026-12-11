
# describing what you did, # challenges you faced, # choices you made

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

Freq 0 : Iteration 10000  Loss: 0.0257  PSNR: 15.90 Time: 0.00 secs per iter 50.91 secs in total
Freq 3 : Iteration 10000  Loss: 0.0040  PSNR: 23.97 Time: 0.01 secs per iter 50.20 secs in total
Freq 6 : Iteration 10000  Loss: 0.0001  PSNR: 38.54 Time: 0.00 secs per iter 48.21 secs in total
- best pick freq 6 - more frequencies let the network represent finer detail

2 get_rays 


3 sample_points_from_rays

4 compute_compositing_weights

5 render_image_nerf

# AI usage 
