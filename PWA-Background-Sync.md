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

![online](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/PWA/bg_sync_nw_online.png)

---

### When network is offline

![offline](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/PWA/bg_sync_nw_offline.png)