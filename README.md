# מערכת לניהול בקשות חופשה

מערכת Full‑Stack לניהול בקשות חופשה של עובדים. היא מאפשרת להגיש בקשות, לעקוב אחר הסטטוס שלהן ולאשר אותן, תוך בדיקת יתרת ימי החופשה ושמירה על עקביות הנתונים.

## יכולות מרכזיות

- הגשת בקשות חופשה עם סוג חופשה ותאריכים.
- בדיקת תקינות הנתונים ויתרת ימי החופשה.
- הצגת בקשות והסטטוס שלהן.
- אישור בקשות באמצעות API.
- טיפול בבקשות שכבר אושרו או נדחו.
- הגנה מפני אישורים מקבילים שעלולים לחרוג ממכסת החופשה.
- טופס Angular עם validation והודעות שגיאה ברורות.
- הצגת מצבי טעינה, הצלחה ושגיאה בעת אישור בקשה.

## טכנולוגיות

- **Backend:** Java 21, Spring Boot 3, Spring Data JPA
- **Frontend:** Angular 17, standalone components, RxJS
- **Database:** PostgreSQL
- **Testing:** JUnit 5, Testcontainers
- **Environment:** Docker Compose

## מבנה הפרויקט

```text
backend/              Java Spring Boot REST API
frontend/             Angular application
docker-compose.yml    PostgreSQL and backend services
