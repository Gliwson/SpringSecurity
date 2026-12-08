# SpringSecurity

Przykład Spring Security z użytkownikami i rolami w bazie (JPA + MySQL, Thymeleaf, rejestracja, `DelegatingPasswordEncoder`). Projekt szkoleniowy (JavaStart), Spring Boot 2.0.

## Konfiguracja
Zmienne środowiskowe: `DB_URL` (domyślnie `jdbc:mysql://localhost:3306/test?useSSL=false`), `DB_USERNAME` (domyślnie `root`), `DB_PASSWORD` (puste).
`ddl-auto=create-drop` kasuje schemat przy starcie, a role startowe ładuje `data.sql`.

## Uruchomienie
```bash
DB_PASSWORD=... ./mvnw spring-boot:run
```
