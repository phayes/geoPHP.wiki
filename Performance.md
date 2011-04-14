geoPHP optionally wraps the geos PHP extension. Below are some simple performance tests that I ran using both a large set of roads (2MB of JSON), and a really simple polygon. For the polygon, I looped the test 3000 times to get an average. 

The results are number of seconds to complete the operation. As you can see installing the geos-php extension at least doubles performance and can, in some cases, lead to a 10x improvement in performance.

### Big Roads centroid
    Without Geos: 1.2631900310516
    With Geos:    0.6027820110321

### Big Roads getBBox
    Without Geos: 1.2799670696259
    With Geos:    0.61336302757263

### Simple Polygon centroid x3000
    Without Geos: 0.21501302719116
    With Geos:    0.03558087348938

### Simple Polygon area x3000
    Without Geos: 0.073577880859375
    With Geos:    0.0094358921051025

### Simple Polygon getBBox x3000
    Without Geos: 0.09908390045166
    Wit Geos:     0.057128190994263