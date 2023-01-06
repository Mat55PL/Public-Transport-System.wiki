BusController zawiera kilka metod HTTP, takich jak `GET`, `POST`, `DELETE` i `PUT`, które odpowiadają odpowiednio za pobieranie, dodawanie, usuwanie i aktualizowanie danych autobusów.

Metoda GET z adresem "**GetBuses**" pozwala na pobranie informacji o autobusach za pomocą przekazania identyfikatora. Zwraca ona listę obiektów typu "**Bus**".

Metoda POST z adresem "**AddBus**" pozwala na dodanie nowego autobusu do bazy danych poprzez przekazanie obiektu typu "**Bus**". Zwraca ona odpowiednią wiadomość HTTP.

Metoda DELETE z adresem "**DeleteBus**" pozwala na usunięcie autobusu z bazy danych poprzez przekazanie jego identyfikatora. Zwraca ona odpowiednią wiadomość HTTP.

Metoda PUT z adresem "**UpdateBus**" pozwala na aktualizowanie informacji o autobusie poprzez przekazanie identyfikatora oraz nowych wartości dla pól: _Brand, Model, Number i Year_. Zwraca ona odpowiednią wiadomość HTTP.

Kontroler korzysta z usługi "BusService" do wykonania wymienionych operacji na bazie danych.