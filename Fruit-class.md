 ## This class represents a fruit.
Each fruit has different value, 

source point and destination post that can help figure out on which edge he is located.

Type : a fruit can have one of two types, -1 or 1.

Position - x and y points.

Value - how much eating the fruit will gain the player.

### Parameters:

private double value.

private int type.

private Point3D pos.

private int src.

private int dest.

### Constructor:

Fruit(double v, int t, Point3D p) - Constructor that gets value, type and position.

### Getters&Setters:

getSrc&setSrc(int src)

getDest&setDest(int dest)

getValue&setValue(double value)

getType&setType(int type)

getPos&setPos(Point3D pos)
