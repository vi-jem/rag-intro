# RAG - Tutorial krok po kroku

Retrieval-Augmented Generation = generowanie wspomagane wyszukiwaniem.

**Problem:** LLM-y halucynują. Wymyślają rzeczy, bo nie mają dostępu do Twoich konkretnych danych.

**Rozwiązanie:** Daj im odpowiedni kontekst przed zadaniem pytania.

To wszystko. RAG to po prostu "znajdź relevantne info, wrzuć do promptu".

## Notebooki

Ten repo zawiera 4 notebooki Jupyter które krok po kroku pokazują jak działa RAG:

1. **01_LLM.ipynb** - Podstawy RAG z dopasowaniem po słowach kluczowych
2. **02_LLM.ipynb** - Embeddingi wektorowe i semantyczne wyszukiwanie
3. **03_LLM.ipynb** - Dzielenie długich dokumentów i ulepszanie zapytań
4. **04_LLM.ipynb** - RAG z biblioteką LangChain

Każdy notebook buduje na poprzednim. Zaczynamy od prostego dopasowania słów, kończymy na "prawdziwym" RAG z wektorami.

## Wymagania

- **uv** - package manager ([instalacja](https://docs.astral.sh/uv/getting-started/installation/))
  - uv sam ściągnie Pythona 3.12+ jeśli go nie masz
- **Klucz API** do OpenRouter ([zarejestruj się](https://openrouter.ai/))

## Instalacja

```bash
# Sklonuj repo
git clone <repo-url>
cd RAG

# Zainstaluj zależności
uv sync

# Skonfiguruj klucz API
cp .env.example .env
# Edytuj .env i wpisz swój klucz: MY_API_KEY=twoj-klucz-tutaj
```

## Uruchomienie

**Opcja 1: VSCode** (wymaga zainstalowanego Pythona)
- Otwórz folder w VSCode
- Zainstaluj rozszerzenie Jupyter
- Otwórz dowolny `.ipynb` i uruchom

**Opcja 2: Jupyter Notebook** (uv ogarnie Pythona)
```bash
uv run jupyter notebook
```

**Opcja 3: Jupyter Lab** (uv ogarnie Pythona)
```bash
uv run jupyter lab
```

## Embeddings? Wektory?

Dokumenty tekstowe przekształcane są w wektory numeryczne (embeddings) za pomocą modeli językowych.

**Dlaczego wektory?**
- Matematyka + lingwistyka = relacje semantyczne
- Klasyczny przykład: `king - man + woman ≈ queen`
- Język-niezależne (z odpowiednim modelem)

**Przykład:** Wektory mają setki/tysiące liczb, załóżmy kilka pierwszych:
- "tanie samochody" → `[0.21, -0.43, 0.81, ...]`
- "niedrogie auta" → `[0.24, -0.44, 0.79, ...]`
- "cheap vehicles" → `[0.23, -0.45, 0.78, ...]`

Wektory są podobne, więc nie ważne którego słowa użyje użytkownik - system znajdzie relevantne dokumenty.

## Po co to?

Żeby AI mniej halucynowało i dawało odpowiedzi zgodne z prawdą, a nie wymyślało na podstawie wzorców z treningu.

## Troubleshooting

**Windows - PowerShell Execution Policy:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
Albo uruchom w cmd.exe zamiast PowerShell.

**Windows - `uv` nie działa:**
```bash
python -m uv sync
python -m uv run jupyter notebook
```

**Błąd z kluczem API:**
- Sprawdź czy `.env` istnieje i zawiera `MY_API_KEY=...`
- Sprawdź czy klucz jest ważny na [OpenRouter](https://openrouter.ai/)

**ModuleNotFoundError:**
```bash
uv sync  # Zainstaluj wszystkie zależności ponownie
```

## Licencja

MIT