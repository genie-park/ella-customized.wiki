dx.bat file 
call "%java_exe%" %javaOpts% -Djava.ext.dirs="%frameworkdir%" -jar "%jarpath%" %params%
call "%java_exe%" %javaOpts% -classpath "%frameworkdir%" -jar "%jarpath%" %params%

$env:path += ";C:\Program Files\Java\jdk1.8.0_221\bin"
$env:path += ";D:\DevTool\Android\build-tools\28.0.3
python .\gen-ella-wrappers.py