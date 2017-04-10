This is the format requested by shadow for implementing a surface from a numeric mesh. The surface must have the origin in the middle of the optical element, and has to be defined on a regular mesh in the basal X,Y plane of Nx times Ny points. There is no limitation in Ny, and the maximum Nx is 501. Elevation values are Z(i,j). All values must be in the same units used by your shadow workspace. The file must be in ASCII with the following structure: 
```
Nx, Ny
Y(1),..., Y(Ny)
X(1), Z(1,1),..., Z(1,Ny)
...
X(Nx), Z(Nx,1), ... Z(Nx, Ny)
```

A python function to write it is: 
```
def write_shadow_surface(s,xx,yy,outFile='presurface.dat'):
    """
      write_shadowSurface: writes a mesh in the SHADOW/presurface format
      SYNTAX: 
           out = write_shadowSurface(z,x,y,outFile=outFile)
      INPUTS:
           z - 2D array of heights
           x - 1D array of spatial coordinates along mirror width.
           y - 1D array of spatial coordinates along mirror length.
     
      OUTPUTS:
           out - 1=Success, 0=Failure
           outFile - output file in SHADOW format. If undefined, the
                     file is names "presurface.dat"
     
    """
    out = 1

    try:
       fs = open(outFile, 'w')
    except IOError:
       out = 0
       print ("Error: can\'t open file: "+outFile)
       return 
    else:
        # dimensions
        fs.write( repr(xx.size)+" "+repr(yy.size)+" \n" ) 
        # y array
        for i in range(yy.size): 
            fs.write(' ' + repr(yy[i]) )
        fs.write("\n")
        # for each x element, the x value and the corresponding z(y)
        # profile
        for i in range(xx.size): 
            tmps = ""
            for j in range(yy.size): 
                tmps = tmps + "  " + repr(s[j,i])
            fs.write(' ' + repr(xx[i]) + " " + tmps )
            fs.write("\n")
        fs.close()
        print ("write_shadow_surface: File for SHADOW "+outFile+" written to disk.")

```

Note that:
* Surface mesh is always added to your main shadow optical surface. Therefore use a plane surface if you do not want to add any particular geometrical figure (sphere, etc)
* In old shadow versions one had to run the "presurface" preprocessor to create a binary file for shadow. This is not longer needed: shadow now accepts the mesh file in ASCII as described before. 