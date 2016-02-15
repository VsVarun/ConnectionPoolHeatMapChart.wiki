ConnectionPoolHeatMapChart
Heat Map Chart for Connection Pool.  
This Chart will let the user to visualize how much of the connections are beings used.  
The Chart plays animations when it loads. Here is a [Sample Demo](http://vsvarun.github.io/ConnectionPoolHeatMapChart/).  
This is very simplied by directly accepting a Connection Pool Status object.  

:::Html:::

    <div id="ConnectionPoolHeatMap"></div>

:::Imports:::

    :::StyleSheet:::  
    <link rel="stylesheet" href="./ConnectionPoolHeatMapChart/cpStyle.css">

    :::BootStrap Libraries(Optional):::
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css"> 
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"> </script> 

    :::JS Libraries:::  
    <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
    <script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.3/jquery-ui.min.js"></script>
    <script type="text/javascript" src="./ConnectionPoolHeatMapChart/cp.js"></script> 

:::Javascript:::

    // Sample data
    var connectionPoolStatus = {
        name: 'com.zaxxer.hikari:type=Pool (HikariCP)',
        totalConnections: 500,
        activeConnections: 370,
        idleConnections: 50,
        waitingConnections: 30
    };

    // To invoke with Animation
    connectionPoolHeatMap('#ConnectionPoolHeatMap', connectionPoolStatus, true);

    // To invoke without Animation
    connectionPoolHeatMap('#ConnectionPoolHeatMap', connectionPoolStatus, false);

:::Output:::

![Connection Pool Heat Map Chart](https://github.com/VsVarun/ConnectionPoolHeatMapChart/raw/master/CPHeatMapChart.JPG?raw=true)