# Setting The Lighting
`setLigtingFactor(factor: CGFloat)`

World object has a lighting factor parameter between 0.0 and 1.0,  which controls the lighting of augmented items. Only Image and Label items are effected by lighting, Video is exception.
If you set the factor to 1.0, it means fully related to real lighting. For example in a bright environment items will be shown as they are. In a dark environment, they will be shown darker like they are part of real world.

# Set Coordinate Mode
     setCoordinateMode(mode: CoordinateMode)

     enum CoordinateMode {
        case relative
        case compass
     }

Each World runs in a Coordinate Mode [.relative or .compass]. Coordinate mode defines how to position the items which are created as type of coordinate. If the world is in relative mode, the item will be positioned according to the device facing direction. 

For example position of coordinate(top:1, right:2, front: 3) in relative mode means; 3 meters in direction of the device camera facing, 2 meter of right and 1 meter up.

Position of coordinate(top:1, right:2, front: 3) in compass mode means; 3 meters in direction of north, 2 meter of east and 1 meter up.