handling serial input with specific start and end of packet

```

void MainWindow::ReadyRead()
{   _dataCount+=_dataSocket->bytesAvailable();
    _dataBuffer.append(_dataSocket->readAll());

    if(_dataBuffer.length()>5000)
        _dataBuffer.clear();
    while(true){
        int headerIndex=_dataBuffer.indexOf(_header);
        if(headerIndex<0)break;
        int nextHeaderIndex=_dataBuffer.indexOf(_header,headerIndex+1);
        if(nextHeaderIndex<0)break;
        LogtoFile(_dataBuffer.mid(headerIndex,nextHeaderIndex));
        _dataBuffer.remove(0,nextHeaderIndex);
        ui->statusBar->showMessage(QString::number(++_packetCount)+"packets "+QString::number(_dataCount)+" bytes");
    }
}

```