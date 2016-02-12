ConnectionPoolHeatMapChart
Heat Map Chart for Connection Pool.  
This Chart will let the user to visualize how much of the connections are beings used.  
The Chart plays animations when it loads. Here is a [Sample Demo](http://vsvarun.github.io/ConnectionPoolHeatMapChart/).  
This is very simplied by directly accepting a Connection Pool Status object.  

:::Html:::

     <div id="ConnectionPoolHeatMap"></div>

:::Javascript:::

    // Sample data
    var connectionPoolStatus = {
        name: 'com.zaxxer.hikari:type=Pool (HikariCP)',
        totalConnections: 500,
        activeConnections: 370,
        idleConnections: 50,
        waitingConnections: 30
    };

    // To invoke
    connectionPoolHeatMap('#ConnectionPoolHeatMap', connectionPoolStatus);

:::Output:::

![Connection Pool Heat Map Chart](https://github.com/VsVarun/ConnectionPoolHeatMapChart/raw/master/CPHeatMapChart.JPG?raw=true)