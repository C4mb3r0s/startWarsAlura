# Star Wars API

Plain Java application that queries the Star Wars API (SWAPI), maps the response to a Java object, and generates a local JSON file with the results.

---

## Technologies

| Technology | Detail |
|---|---|
| Java | 11+ |
| Java HttpClient (built-in) | HTTP calls to SWAPI |
| Gson (Google) | JSON parsing and file generation |
| SWAPI | Star Wars data source |

---

## Project Structure

```
src/
├── Principal.java
├── ConsultaApi.java
├── Pelicula.java
└── GeneradorDeArchivo.java
```

---

## Features

- `ConsultaApi` fetches data from the Star Wars API
- `Pelicula` models a Star Wars film
- `GeneradorDeArchivo` serializes the result to a local `.json` file
- Generates `A New Hope.json` as sample output

---

## Getting Started

### Prerequisites

- Java 11+
- Gson JAR

### Run

```bash
javac -cp gson.jar -d out src/Principal.java src/ConsultaApi.java src/Pelicula.java src/GeneradorDeArchivo.java
java -cp out:gson.jar Principal
```

---

## Author

**C4mb3r0s** — [github.com/C4mb3r0s](https://github.com/C4mb3r0s)
