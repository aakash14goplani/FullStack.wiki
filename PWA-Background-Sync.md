### When network is online

```mermaid
graph TD;
   A(Request Initiated) --> B(Service Worker is Ready);
   B --> C(Write data in indexedDB);
   C --> D(Read data from indexedDB);
   D --> E(Make fetch Request);
   E --> F(Service Worker deletes data from indexedDB);
   F --> G(Done);
```