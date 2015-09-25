CurrencyLoader 1.14.0.0
Copyright c  2015

  -c, --currency    (Default: System.String[]) Currency you want to download
                    i.e. USD,EUR,CNY. If you dont specify currency, all
                    possible currencies are download

  -o, --output      Database or excel. Database is default

  -l, --list        List all possible currencies and shows possible database to
                    update

  -f, --fromDate    From specified date (MM-DD-YYYY). If parameter is not
                    setted than today is is applied.

  --help            Display this help screen.


Example of use:

 CurrencyLoader.exe -c USD,EUR,HUF -f 04-01-2015
  + gets specified currencies from 01. April 2015 and save them to database

 CurrencyLoader.exe
  + gets all currencies for actual date

 CurrencyLoader.exe -f 06-01-2015 -c USD,HUF,CNY -o C:\xyz.xlsx
  + gets specified rates from 01 June 2015 and save them to excel

 CurrencyLoader.exe -l
  + shows actual currencies to console


use -h parameter for more options

Press any key to continue . . .