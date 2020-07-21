### Metadata Table
Example `rtree_metadata` table: 

|id|treeName|maxChildren|maxItems|minX|maxX|minY|maxY|N|minimums|maximums
|--|----------|----------|----------|-----|-----|-----|-----|-----|----------|----------
|63|3D_TestTree_1|4|4|NULL|NULL|NULL|NULL|3|[14,13,6]|[82,93,89]
|64|TestTree_ND|4|4|NULL|NULL|NULL|NULL|3|[5,10,15]|[5,10,15]
|65|4D_TestTree_1|4|4|NULL|NULL|NULL|NULL|4|[8,0,32,4]|[57,97,90,97]
|66|8D_TestTree_1|4|4|NULL|NULL|NULL|NULL|8|[6,36,7,1,0,17,24,1]|[59,90,64,90,81,85,87,94]
|67|1D_TestTree_1|4|4|NULL|NULL|NULL|NULL|1|[2]|[93]

### Data Table
Example `rtree_data` table: 

|nodeId|parent|rectangle|items|children
|----------|----------|----------|----------|----------
|3D_TestTree_1|NULL|{"z1":6,"y1":13,"z2":89,"x1":1,"y2":93,"x2":82}|[]|["f61f0cdf","89486fad","2251cc18","d93a0d78"]
|203205e8|3D_TestTree_1|{"z1":23,"y1":13,"z2":89,"x1":34,"y2":35,"x2":82}|[{"x":55,"y":23,"z":89,"type":"Mountain Gorilla"},{"x":63,"y":13,"z":23,"type":"Brown Bear"},{"x":82,"y":35,"z":24,"type":"Snapping Turtle"},{"x":34,"y":27,"z":85,"type":"Boykin Spaniel"}]|[]
|4D_TestTree_1|NULL|{"3_1":4,"3_2":98,"z1":13,"y1":0,"z2":90,"x1":8,"y2":97,"x2":57}|[]|["7abd64e7","dd421c7d","f5888401"]
|0829f348|4D_TestTree_1|{"3_1":4,"3_2":85,"z1":43,"y1":19,"z2":71,"x1":22,"y2":97,"x2":44}|[{"3":4,"x":32,"y":39,"z":71,"type":"Buffalo"},{"3":85,"x":44,"y":97,"z":71,"type":"White Tiger"},{"3":85,"x":32,"y":77,"z":57,"type":"Uakari"},{"3":52,"x":22,"y":19,"z":43,"type":"Monkey"}]|[]
|8D_TestTree_1|NULL|{"3_1":1,"3_2":90,"4_1":0,"4_2":90,"5_1":17,"5_2":91,"6_1":24,"6_2":87,"7_1":1,"7_2":94,"z1":2,"y1":22,"z2":76,"x1":6,"y2":90,"x2":59}|[]|["d68ecc6f","a7d50781","17ad9e40","f52d34ab"]

### Items Table
Example `rtree_items` table: 

|Id|N|location|type
|----------|----------|----------|----------
|e4fc87d7-0e97-43fe-9727-e6cfcd57c7e9|2|{"x":199,"y":334}|Hedgehog