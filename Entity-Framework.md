Проект на .Net7, а модель в Visual Studio поддерживает только .Net Framework, поэтому для использования DB-First использовал следующую команду
```
PM> Scaffold-DbContext "Server=THINKBOOK;Database=DEADLINER;Trusted_Connection=True;TrustServerCertificate=true;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir ModelsDB -Force
```