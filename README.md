# Samir Koziyev

**Backend Software Engineering Student**

I build database-backed applications with an emphasis on reliable transactions, access control, and reproducible engineering decisions.

Python · Java · C# · PostgreSQL · FastAPI · Spring Boot · ASP.NET Core

Based in Tashkent, Uzbekistan. Interested in backend engineering, collaborative projects and future opportunities in South Korea, subject to work authorization.

## Portfolio website (source preview)

[English HTML](portfolio/index.html) · [한국어 HTML](portfolio/ko.html) · [Local preview instructions](portfolio/README.md)

A static bilingual portfolio is included in this branch. Download the files and open the HTML locally; this is not a live deployment.

## Start here

| Project | Engineering focus | Evidence |
| --- | --- | --- |
| [Inventory & Order API](https://github.com/kurapikac2/inventory-order-api) | Atomic reservations, concurrent stock updates, order lifecycle | [Walkthrough](https://github.com/kurapikac2/inventory-order-api/blob/main/docs/DEMO.md) · [CI](https://github.com/kurapikac2/inventory-order-api/actions) |
| [IssueBoard](https://github.com/kurapikac2/IssueBoard) | Ownership, secure sessions, transactional issue history | [Screenshots and setup](https://github.com/kurapikac2/IssueBoard#readme) · [CI](https://github.com/kurapikac2/IssueBoard/actions) |
| [AI Photo Checker](https://github.com/kurapikac2/ai-photo-checker) | Image processing, privacy boundaries, optional AI integration | [Screenshots and setup](https://github.com/kurapikac2/ai-photo-checker#readme) · [Verification](https://github.com/kurapikac2/ai-photo-checker/blob/main/docs/VERIFICATION.md) |

## Selected engineering work

### Inventory & Order API

**C# · ASP.NET Core · EF Core · PostgreSQL · xUnit**

A stock reservation API designed to prevent overselling. The demo starts with five units in stock: reserving four leaves one available, and another request for four returns HTTP 409. Cancelling the reservation releases the stock. An independent PostgreSQL test exercises competing reservations.

[Source and setup](https://github.com/kurapikac2/inventory-order-api#readme) · [Executable demo](https://github.com/kurapikac2/inventory-order-api/blob/main/scripts/demo.ps1) · [Architecture](https://github.com/kurapikac2/inventory-order-api/blob/main/docs/ARCHITECTURE.md)

### IssueBoard

**Python · FastAPI · SQLite · JavaScript · pytest · Playwright**

A personal issue tracker with session authentication, per-user project access, CSRF protection and transactional status history. Includes desktop and mobile screenshots and browser tests for core workflows.

[Source and screenshots](https://github.com/kurapikac2/IssueBoard#readme) · [Verification scope](https://github.com/kurapikac2/IssueBoard/blob/main/docs/MANUAL_QA.md)

### AI Photo Checker

**Python · Django · Pillow · OpenCV · SQLite**

An image-analysis prototype combining local heuristics with optional external AI review. Its privacy model uses session-owned uploads and results. The displayed scores are **uncalibrated indicators, not probabilities or proof of image authenticity**.

[Source and screenshots](https://github.com/kurapikac2/ai-photo-checker#readme) · [Evaluation plan](https://github.com/kurapikac2/ai-photo-checker/blob/main/CALIBRATION.md)

## Private portfolio projects

The following repositories are private. Their source code, screenshots and CI evidence are not available to anonymous visitors.

- **SeatFlow — Java 21, Spring Boot, PostgreSQL:** study-space booking with concurrent capacity protection, FIFO waitlists, expiring offers and English/Korean interfaces.
- **DataFlow — Python, FastAPI, SQLAlchemy, PostgreSQL:** sales analytics and CSV import validation, idempotent replay, transactional coordination and SQL reporting.

These are portfolio applications, not claims of university affiliation or commercial adoption.

## Engineering practices

- **Data integrity:** database constraints, atomic state transitions, concurrency and idempotency.
- **Security:** authentication, ownership boundaries, CSRF and explicit deployment limitations.
- **Verification:** automated tests, database integration tests, reproducible walkthroughs and GitHub Actions.
- **Communication:** architecture notes, honest limitations and documented trade-offs.

| Area | Project experience |
| --- | --- |
| Languages | Python, Java, C#, SQL, JavaScript |
| Backend | FastAPI, Django, Spring Boot, ASP.NET Core |
| Databases | PostgreSQL, SQLite, SQLAlchemy, EF Core, Alembic, Flyway |
| Testing | pytest, Django tests, JUnit, xUnit, Playwright |
| Tooling | Git, GitHub Actions, Docker Compose |

I am continuing to deepen my fundamentals through practical development and code review.

## 한국어 소개

안녕하세요. 우즈베키스탄 타슈켄트에서 소프트웨어 공학을 공부하고 있는 Samir Koziyev입니다.

백엔드 개발, 데이터베이스 설계, API 개발에 관심이 있습니다. Python, Java, C#과 PostgreSQL을 활용한 프로젝트를 진행하고 있으며, 데이터의 정확성과 보안, 테스트를 중요하게 생각합니다.

한국의 개발자 및 학생들과 기술을 배우고 프로젝트를 함께할 기회에 관심이 있습니다.

## Contact

GitHub: [@kurapikac2](https://github.com/kurapikac2)

Open to constructive feedback, technical conversations and collaborative learning.
