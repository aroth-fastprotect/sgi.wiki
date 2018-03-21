# Using within a Qt application
- If the SGI library is located in a directory not included in the default library search path you can
  add this directory manually using the following code:
```
    QString path = QCoreApplication::applicationDirPath();
    path = QDir::cleanPath(path + SGI_QT_PLUGIN_DIR);
    QCoreApplication::addLibraryPath(path);
```
- Within the application code load the SGI by
```
    QImage load_sgi;
    QBuffer dummyMem;
    load_sgi.load(&dummyMem, "sgi_loader");
```
- For more details and options how to load SGI please check the helloWorldQt example.