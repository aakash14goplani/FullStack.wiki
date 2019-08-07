A service is basically just another class you can add which acts as a central repository, something where you can store, where you can centralize your code in. Services in Angular is used to avoid:
1. Duplication of code
   * where multiple components are performing same logic, we can share data instead of copying same code to multiple components
2. Data Storage
   * It provides central storage system to store data. This is useful when multiple components want to access centralized data.