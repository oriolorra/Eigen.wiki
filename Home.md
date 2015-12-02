Welcome to the Eigen wiki!

**Eigen Example 1**

This is an example to put a vector in sensor coordinates, into base coordinates and origin coordinates.

[Image of example](https://www.dropbox.com/s/5iyp71maayfgxfb/Screenshot%20from%202015-12-01%2020%3A18%3A43.png?dl=0)

p_O = [10.8, -2,7] ; m_B = [3.1, 1.2] ; θ=28 o ;β=41 o ; q_S = [12, 3] ;

//Rotation matrix

R_O_B[2,2] =   [cosθ, −sinθ]
            [sinθ, cosθ]

; R_B_S[2,2] = [cosβ, −sinβ]
            [sinβ, cosβ]


I transform them, the rotations matrixs, into homogeneous matrix.

Finally, the program gives Vector q in Base coordinates and Origin coordinates.