Welcome to the JSCodeCoverageExample wiki!

# Sample Log Report Recording When Running Test Case from WebDriverEventListener is shown in below Image.

![](https://github.com/KumarNellore/JSCodeCoverageExample/blob/master/image/LogReport.png)

## Sample ReportNg Example Report Can be seen below Image.

![](https://github.com/KumarNellore/JSCodeCoverageExample/blob/master/image/ReportNgReport.png)

## JsCoverage Option

![](https://github.com/KumarNellore/JSCodeCoverageExample/blob/master/image/jscoverageoption.png)

## To Check Coverage Update in Local System, Please follow below Step.

1. Navigate to directory where jscoverage-server.exe or jscoverage-server.c file is placed.
2. Type command jscoverage-server.exe --document-root=<Path to JavaScript Application Root Directory> --ip-address=<Any IP Address of System in my Case i gave 127.0.0.1> --port=<Specific port of JSCoverage i gave 3456> --verbose
   [This will start code coverage of your application in server mode, We can access code coverage application in browser by opening url :"http://127.0.0.1:3456/jscoverage.html"]
3. Now Start your javascript application Example case : node app\expressserver.js [Testing Example]
4. Now in URL "http://127.0.0.1:3456/jscoverage.html" enter application running url[Please replace localhost with 127.0.0.1]
5. Keep on performing operation in browser.
6. Now check in Summary tab.[We can see update on coverage]

