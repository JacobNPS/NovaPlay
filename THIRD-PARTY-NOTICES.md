# Informacje o składnikach zewnętrznych

NOVAPLAY 0.12.0 jest lokalnym wydaniem do oceny. Poniższe informacje pomagają zidentyfikować składniki użyte w tej kompilacji. Przed publicznym wydaniem trzeba zweryfikować obowiązki dla całego zestawu zależności, w tym dokładne źródła i materiały potrzebne do ich odtworzenia.

## Biblioteki

- Avalonia 11.3.24 — licencja MIT, tekst w `licenses/Avalonia-LICENSE.txt`. Projekt: https://github.com/AvaloniaUI/Avalonia
- .NET 10 — informacje licencyjne i wykaz składników w `licenses/dotnet-LICENSE.txt` oraz `licenses/dotnet-THIRD-PARTY-NOTICES.txt`.
- Pozostałe pakiety .NET — wykaz w `licenses/nuget-inventory.csv`, dostępne teksty licencji w `licenses/nuget`.
- libmpv — użyta kompilacja LGPL, rewizja `79b60256433fa170eef34523b9eab89fa81b2802`. Tekst licencji w `licenses/mpv-LICENSE.LGPL`. Źródła: https://github.com/mpv-player/mpv/tree/79b60256433fa170eef34523b9eab89fa81b2802
- FFmpeg — rewizja `d54a7f72202e186fa0e575fd24f6a083a4140938`. Teksty licencji i informacje w `licenses/ffmpeg-*`. Źródła: https://github.com/FFmpeg/FFmpeg/tree/d54a7f72202e186fa0e575fd24f6a083a4140938

`licenses/mpv-build-details.md` zawiera informacje o rewizjach i środowisku kompilacji libmpv, w tym wykaz pozostałych zależności. Wymagania licencyjne zależą od konfiguracji i sposobu dystrybucji. Informacje FFmpeg: https://www.ffmpeg.org/legal.html

- Microsoft.Windows.SDK.NET.Ref 10.0.19041.57 — składnik SDK Microsoft używany do integracji SMTC. Warunki SDK: https://aka.ms/WinSDKLicenseURL. Przed dystrybucją należy sprawdzić warunki redystrybucji. SkiaSharp 2.88.9 jest używany do rozmywania okładek, informacje licencyjne znajdują się w wykazie NuGet.

## Przed publikacją

Należy zweryfikować licencje i obowiązki każdej dołączonej biblioteki, w tym składników statycznie połączonych z libmpv. Trzeba przygotować wymagane odpowiadające źródła, poprawki i materiały kompilacji oraz sprawdzić kwestie kodeków w docelowych krajach. Sam wykaz rewizji nie stanowi kompletnego pakietu źródeł. Nie wybrano jeszcze licencji dla własnego kodu NOVAPLAY.

