![Screenshot App](https://raw.githubusercontent.com/brzozanet/swing-high-swing-low/refs/heads/main/assets/screen-shsl-100.jpg)

# 🚀 Swing High & Swing Low [brzozanet]

Wskaźnik Pine Script v6 rozpoznaje układy Swing High i Swing Low na zamkniętych świecach interwału H1. Linie są widoczne na interwale H1 oraz na wszystkich mniejszych interwałach.

## ⚙️ Działanie

### Swing High

Swing High wymaga dwóch kolejnych świec H1:

1. Pierwsza świeca jest zielona,
2. Druga świeca jest czerwona,
3. Cena `close` pierwszej świecy jest równa cenie `open` drugiej z uwzględnieniem ustawionej tolerancji.

Poziom linii jest wyznaczany przez koniec dłuższego górnego knota jednej z tych dwóch świec. Domyślnie linia jest cienka, kropkowana i zielona. Na początku linii, bezpośrednio nad poziomem, znajduje się napis `SWING HIGH` w kolorze linii, małą czcionką i wyrównaniem tekstu do lewej. Pierwsza litera napisu jest ustawiona dokładnie w punkcie początku linii.

### Swing Low

Swing Low wymaga dwóch kolejnych świec H1:

1. Pierwsza świeca jest czerwona,
2. Druga świeca jest zielona,
3. Cena `close` pierwszej świecy jest równa cenie `open` drugiej z uwzględnieniem ustawionej tolerancji.

Poziom linii jest wyznaczany przez koniec dłuższego dolnego knota jednej z tych dwóch świec. Domyślnie linia jest cienka, kropkowana i czerwona. Na początku linii, bezpośrednio pod poziomem, znajduje się napis `SWING LOW` w kolorze linii, małą czcionką i wyrównaniem tekstu do lewej. Pierwsza litera napisu jest ustawiona dokładnie w punkcie początku linii.

## 🎛️ Ustawienia

- Długość linii wyrażona liczbą godzinowych jednostek czasu, domyślnie 20,
- Tolerancja dopasowania cen wyrażona w tickach, domyślnie 1; wartość 0 oznacza dokładne porównanie,
- Niezależny kolor linii Swing High i Swing Low,
- Grubość każdej linii od 1 do 5,
- Styl ciągły, kreskowany lub kropkowany.

Detekcja korzysta wyłącznie z ukończonych świec H1, dzięki czemu nie przesuwa historycznych poziomów podczas aktualizacji bieżącej świecy.

## ⚠️ Ograniczenia

Tolerancja jest liczona w minimalnych krokach notowania instrumentu. Zwiększenie wartości może uwzględnić więcej mikroróżnic między cenami, ale jednocześnie zwiększa ryzyko oznaczenia układów o nieco przesuniętych poziomach.

Wskaźnik pełni wyłącznie funkcję informacyjną i nie stanowi rekomendacji inwestycyjnej.
