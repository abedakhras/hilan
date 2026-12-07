# מערכת לניהול בקשות חופשה

> פרויקט זה פותח במסגרת קורס **Full‑Stack ב‑Java וב‑Angular**, ומיישם באופן מעשי פיתוח מערכת Web מקצה לקצה.

המערכת מיועדת לניהול בקשות חופשה של עובדים. היא מאפשרת להגיש בקשות, לצפות בסטטוס שלהן ולאשר אותן, תוך בדיקת תקינות הנתונים ויתרת ימי החופשה.

## יכולות מרכזיות

- הגשת בקשות חופשה עם סוג חופשה ותאריכים.
- בדיקת תקינות פרטי הבקשה.
- בדיקת יתרת ימי החופשה לפני הגשת בקשה.
- צפייה ברשימת הבקשות ובסטטוס של כל בקשה.
- אישור בקשה באמצעות API.
- טיפול בבקשות שכבר אושרו או נדחו.
- מניעת חריגה ממכסת החופשה גם במקרים של אישורים מקבילים.
- טופס Angular עם validation והודעות שגיאה ברורות.
- הצגת מצבי טעינה, הצלחה ושגיאה בעת אישור בקשה.

## טכנולוגיות

### Backend

- Java 21
- Spring Boot 3
- Spring Data JPA
- Maven

### Frontend

- Angular 17
- Standalone Components
- RxJS
- Node.js 18 ומעלה

### Database ובדיקות

- PostgreSQL
- JUnit 5
- Testcontainers
- Docker Compose

## מבנה הפרויקט

```text
backend/              קוד ה‑Backend ב‑Java וב‑Spring Boot
frontend/             קוד ה‑Frontend ב‑Angular
docker-compose.yml    הגדרות להפעלת PostgreSQL וה‑Backend
```

## דרישות מקדימות

כדי להריץ את הפרויקט באופן מקומי, התקינו:

- Docker ו‑Docker Compose
- JDK 21
- Maven
- Node.js 18 ומעלה
- npm

אפשר להריץ את ה‑Backend ואת PostgreSQL יחד באמצעות Docker Compose. את ה‑Frontend מריצים בנפרד.

## התקנה והרצה באמצעות Docker

מתיקיית הפרויקט הראשית, הפעילו:

```bash
docker compose up --build
```

הפקודה מפעילה את PostgreSQL ואת ה‑Backend.

ממשק Swagger של ה‑API זמין בכתובת:

```text
http://localhost:5080/swagger-ui.html
```

לעצירת השירותים:

```bash
docker compose down
```

## הרצת ה‑Backend באופן מקומי

תחילה הפעילו את PostgreSQL באמצעות Docker Compose, מתיקיית הפרויקט הראשית:

```bash
docker compose up db
```

לאחר מכן, בטרמינל נוסף, עברו לתיקיית ה‑Backend והפעילו אותו:

```bash
cd backend
mvn spring-boot:run
```

## הרצת ה‑Frontend

בטרמינל חדש, עברו לתיקיית ה‑Frontend והתקינו את החבילות:

```bash
cd frontend
npm install
```

הפעילו את סביבת הפיתוח:

```bash
npm start
```

האפליקציה תהיה זמינה בכתובת:

```text
http://localhost:4200
```

## הרצת בדיקות

בדיקות ה‑Backend משתמשות ב‑Testcontainers ומצריכות Docker פעיל.

מתיקיית ה‑Backend, הריצו:

```bash
cd backend
mvn test
```

## API

ה‑Backend חושף REST API לניהול בקשות חופשה.

נקודת קצה לאישור בקשה:

```http
POST /api/leave-requests/{id}/approve
```

המערכת מחזירה שגיאה מתאימה כאשר הבקשה לא קיימת, או כאשר היא כבר אושרה או נדחתה.

אפשר לעיין בנקודות הקצה ובמודלים דרך Swagger:

```text
http://localhost:5080/swagger-ui.html
```

## ארכיטקטורה

המערכת מחלקת את האחריות בין שכבות:

- **Controller** — קבלת בקשות HTTP והחזרת תגובות.
- **Service** — מימוש הלוגיקה העסקית וכללי ניהול החופשות.
- **Repository** — גישה למסד הנתונים באמצעות Spring Data JPA.

חלוקה זו מסייעת לשמור על קוד ברור, בדיק וקל יותר לתחזוקה.

## החלטות תכנון

החלטות ארכיטקטוניות, שיקולים לגבי טרנזקציות, מגבלות ידועות ורעיונות להמשך מתועדים בקובץ [`DECISIONS.md`](DECISIONS.md).
