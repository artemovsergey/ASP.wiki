# Пакет

`Microsoft.AspNetCore.Authentication.JwtBearer`


# Jwt for develop only

Это не подойдет для нормальной авторизации, только для проверки точек

- создать appsettings.Development.json
- настроить в Program

```Csharp
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddAuthorization();
...

app.UseAuthentication();
app.UseAuthorization();

```
- dotnet user-jwts
- dotnet user-jwts create --name "VendingApp"
- dotnet user-jwts list
- dotnet user-jwts print id
- защитить endpoint атрибутом [Autothize]
- тестировать через POSTMAN