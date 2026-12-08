# SpringSecurity (spring-security-db-us)

Projekt szkoleniowy (2018–2022): rejestracja i logowanie użytkowników ze Spring Security, użytkownicy i role w bazie MySQL (Spring Data JPA, Thymeleaf).

## Konfiguracja bazy

Połączenie konfigurowane zmiennymi środowiskowymi (wartości domyślne w nawiasach):

| Zmienna | Domyślnie |
| --- | --- |
| `DB_URL` | `jdbc:mysql://localhost:3306/test?useSSL=false` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | (puste) |

Uwaga: `spring.jpa.hibernate.ddl-auto=create-drop` – schemat jest kasowany przy każdym starcie.

## Uruchomienie

```bash
export DB_PASSWORD=...
./mvnw spring-boot:run
```
