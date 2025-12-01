FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base
WORKDIR /app
EXPOSE 8080
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore "Presentation.Application.csproj"
RUN dotnet build "Presentation.Application.csproj" -c Release -o /app/build
FROM build AS publish
RUN dotnet publish "Presentation.Application.csproj" -c Release -o /app/publish
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet","Presentation.Application.dll"]