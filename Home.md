Welcome to the countries wiki!
this app was made using clean architecture and MVVM design pattern,
to handle offline mode and show data i've used Room as my local DB , the local DB is always up to date with the newest data response,
the concept is to have only one source of truth , so we always get our data from the local DB and when the user go offline we show the most recent response.(the repository implementation class is documented) .