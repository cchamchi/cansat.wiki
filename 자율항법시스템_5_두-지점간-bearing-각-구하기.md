https://gis.stackexchange.com/questions/29239/calculate-bearing-between-two-decimal-gps-coordinates

https://stackoverflow.com/questions/8123049/calculate-bearing-between-two-locations-lat-long

    double dLon = (lng2-lng1);
    double y = Math.sin(dLon) * Math.cos(lat2);
    double x = Math.cos(lat1)*Math.sin(lat2) - Math.sin(lat1)*Math.cos(lat2)*Math.cos(dLon);
    double brng = Math.toDegrees((Math.atan2(y, x)));
    brng = (360 - ((brng + 360) % 360));