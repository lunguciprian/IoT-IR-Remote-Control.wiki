### Record device remote control IR pulses

In order to perform a quick test to see if LIRC is working properlly, you need to stop the LIRC daemon.

```
sudo /etc/init.d/lirc stop
```

Start mode2 to see the pulse/space length of infrared signals.

```
mode2 -d /dev/lirc0
```

[] aici console.img

Next step is laborious and require a lot of time. We will start recording buttons that we will use to control AC.
Bolow command must be executed for each combination from our RC(depending on your device capability):
* fan [0..3]
* temperature [17..30]
* mode [cool/dry/heat/fan/auto]

```
sudo mode2 -d /dev/lirc0 -m > cool24Cfan0
```

When reading the generated files, what we see is all numbers, organized in 6 columns. These numbers indicate duration in microseconds.

  1295556

     4493     4354      561     1628      564      538
      570     1630      568     1641      558      546
      550      538      617     1578      564      540
      622      483      618     1585      561      540
      613      489      611     1582      571     1624
      570      533      619     1582      571      535
      618      483      619     1579      565     1638
      563     1628      568     1626      568     1654
      540     1657      540     1636      565     1630
      568      535      612      489      618      495
      605      491      609      489      612      490
      623      482      620     1577      619      482
      619      483      617      486      615      486
      617      488      613      488      614     1592
      621      484      615     1582      616     1578
      616     1577      565     1630      565     1631
      623     1577      586     5241     4444     4402
      623     1579      615      481      622     1581
      611     1581      622      481      611      491
      612     1583      622      482      619      485
      616     1583      621      482      610      491
      611     1583      626     1570      620      482
      620     1581      622      482      620      482
      569     1630      615     1580      614     1581
      613     1583      622     1574      618     1579
      626     1587      606     1578      565      537
      565      537      564      539      563      539
      563      539      571      533      561      542
      573     1626      566      532      570      532
      572      530      569      534      568      534
      568      536      566     1634      570      532
      570     1630      564     1631      574     1627
      566     1625      568     1628      566     1632
      612  1578141

      211     9260      182

Note that the file will begin with a line with a single value: *1295556*.It is the time elapsed between the recording start and the arrival of the first IR signal. This line should be removed, same as this part from my example, bottom part, expect 612:
      612  1578141

      211     9260      182

raw file should look like this:


     4493     4354      561     1628      564      538
      570     1630      568     1641      558      546
      550      538      617     1578      564      540
      622      483      618     1585      561      540
      613      489      611     1582      571     1624
      570      533      619     1582      571      535
      618      483      619     1579      565     1638
      563     1628      568     1626      568     1654
      540     1657      540     1636      565     1630
      568      535      612      489      618      495
      605      491      609      489      612      490
      623      482      620     1577      619      482
      619      483      617      486      615      486
      617      488      613      488      614     1592
      621      484      615     1582      616     1578
      616     1577      565     1630      565     1631
      623     1577      586     5241     4444     4402
      623     1579      615      481      622     1581
      611     1581      622      481      611      491
      612     1583      622      482      619      485
      616     1583      621      482      610      491
      611     1583      626     1570      620      482
      620     1581      622      482      620      482
      569     1630      615     1580      614     1581
      613     1583      622     1574      618     1579
      626     1587      606     1578      565      537
      565      537      564      539      563      539
      563      539      571      533      561      542
      573     1626      566      532      570      532
      572      530      569      534      568      534
      568      536      566     1634      570      532
      570     1630      564     1631      574     1627
      566     1625      568     1628      566     1632
      612