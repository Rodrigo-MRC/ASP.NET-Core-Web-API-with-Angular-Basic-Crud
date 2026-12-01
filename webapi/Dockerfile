FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build

WORKDIR /src

COPY . .

RUN rm -rf bin obj

RUN dotnet restore webapi.csproj --force --no-cache

RUN dotnet publish webapi.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:3.1

WORKDIR /app

COPY --from=build /app/publish .

ENV ASPNETCORE_URLS=http://+:5000

EXPOSE 5000

ENTRYPOINT ["dotnet", "webapi.dll"]
