# Topo Create Edit

## Metadata
- **Plik źródłowy:** `Topo+Create+Edit`
- **Typ:** C#
- **Kategoria:** Topografia
- **Numer:** 08

## Opis

Narzędzie do tworzenia i edycji powierzchni topograficznych z obsługą punktów 3D i zaawansowaną manipulacją geometrią terenu.

## Główne komponenty i funkcje

### Metody

- `CreateTopo()` - metoda do wykonania operacji
- `EditTopo()` - metoda do wykonania operacji
- `PreprocessFailures()` - metoda do wykonania operacji

### Klasy

- `iFailuresPreprocessor` - klasa implementująca funkcjonalność

## Użyte klasy i interfejsy

### Klasy Revit API
- `Document`
- `Element`
- `TopographySurface`
- `Transaction`
- `UIDocument`
- `XYZ`

### Klasy własne
- `iFailuresPreprocessor`

### Implementowane interfejsy
- `IFailuresPreprocessor`

## Namespaces

```csharp
// Brak using statements
```

## Parametry i wartości zwracane

Brak formalnych parametrów wejściowych/wyjściowych.

## Przypadki użycia

1. Tworzenie terenu z danych surveyingowych
2. Edycja istniejących powierzchni topograficznych
3. Automatyczne usuwanie punktów odstających

## Szczegóły implementacji

### Zarządzanie transakcjami
Skrypt używa transakcji do modyfikacji dokumentu Revit:
```csharp
using (Transaction t = new Transaction(doc, "Nazwa transakcji"))
{
    t.Start();
    // Operacje modyfikujące dokument
    t.Commit();
}
```

### Operacje geometryczne
Implementuje zaawansowane operacje na geometrii:
- Obliczenia wektorowe (XYZ)
- Tworzenie i manipulacja krzywymi
- Operacje na bryłach (Solid)

### Interakcja z użytkownikiem
Wykorzystuje elementy UI do komunikacji:
- `TaskDialog` dla komunikatów
- `PickObject` dla selekcji elementów
- Formularze Windows Forms dla złożonych input'ów


## Najlepsze praktyki

1. **Zarządzanie transakcjami**: Zawsze zamykaj transakcje w blokach `using`
2. **Obsługa błędów**: Używaj try-catch dla operacji mogących zakończyć się niepowodzeniem
3. **Walidacja input'u**: Sprawdzaj dane wprowadzone przez użytkownika
5. **Dokumentacja kodu**: Komentuj nieoczywiste logiki biznesowe
6. **Testowanie**: Testuj na różnych wersjach Revit i typach projektów

## Powiązane rozszerzenia i narzędzia

### Narzędzia deweloperskie
- **RevitLookup** - inspekcja elementów i ich właściwości
- **Revit Python Shell** - interaktywne testowanie API
- **pyRevit** - framework do rozwijania narzędzi w Pythonie

### Biblioteki pomocnicze
- **RevitAPI.dll** - główna biblioteka Revit API
- **RevitAPIUI.dll** - komponenty interfejsu użytkownika

## Uwagi i ostrzeżenia

⚠ **Operacje usuwania są nieodwracalne** - zawsze twórz backup przed testowaniem
⚠ **Transakcje muszą być zakończone** - niezakończone transakcje mogą zablokować dokument
⚠ **Wątkowość UI** - operacje UI muszą być wykonywane w głównym wątku Revit

## Kod źródłowy

```csharp
public void CreateTopo()
		{
			Document doc = this.ActiveUIDocument.Document;
			
			IList<XYZ> xyzlist = new List<XYZ>();
			xyzlist.Add(new XYZ(0,0,0));
			xyzlist.Add(new XYZ(0,20,0));
			xyzlist.Add(new XYZ(20,0,0));
			xyzlist.Add(new XYZ(10,10,10));
			using (Transaction t = new Transaction(doc,"Create Topo"))
			{
				t.Start();
				TopographySurface ts = TopographySurface.Create(doc, xyzlist);
				t.Commit();
			}
		}
		
		public void EditTopo()
		{
			Document doc = this.ActiveUIDocument.Document;
			UIDocument uidoc = this.ActiveUIDocument;
			
			TopographySurface ts = doc.GetElement(uidoc.Selection.PickObject(ObjectType.Element)) as TopographySurface;
			
			XYZ highest = null;
			
			foreach (XYZ xyz in ts.GetPoints())
			{
				if (highest == null)
				{
					highest = xyz;
					continue;
				}
				
				if (xyz.Z > highest.Z)
					highest = xyz;
			}
			
			IList<XYZ> toDelete = new List<XYZ>();
			toDelete.Add(highest);
			
			using (TopographyEditScope tes = new TopographyEditScope(doc, "Edit Topo"))
			{
				tes.Start(ts.Id);
				using (Transaction t = new Transaction(doc, "Delete Point"))
				{
					t.Start();
					ts.DeletePoints(toDelete);
					t.Commit();
				}
				tes.Commit(new iFailuresPreprocessor());
			}
		}
		
	}
	
	public class iFailuresPreprocessor : IFailuresPreprocessor
    {
        public FailureProcessingResult PreprocessFailures(FailuresAccessor failuresAccessor)
        {
            return FailureProcessingResult.Continue;
        }
    }
```

---

**Data aktualizacji:** 2025-11-12
**Wersja dokumentacji:** 1.0
