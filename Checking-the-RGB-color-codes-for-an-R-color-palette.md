
            
    colRGB <- col2rgb(colors())          
    colnames(colRGB) <- colors()
    colRGB[, 1:5]
    colRGB[,colRGB[1,]  == 255 & colRGB[2,] == 255 & colRGB[3,] == 255]     # White       
    colRGB[,colRGB[1,]  == 225 & colRGB[2,] == 225 & colRGB[3,] == 225]     # No R color name for this grey color
        