This is the format requested by shadow for implementing a surface from a numeric mesh. The surface must have the origin in the middle of the optical element, and has to be defined on a regular mesh in the basal X,Y plane of Nx times Ny points. There is no limitation in Ny, and the maximum Nx is 501. Elevation values are Z(i,j). All values must be in the same units used by your shadow workspace. The file must be in ASCII with the following structure: 
```
Nx, Ny
Y(1),..., Y(Ny)
X(1), Z(1,1),..., Z(1,Ny)
...
X(Nx), Z(Nx,1), ... Z(Nx, Ny)
```

A python code to write it is: 