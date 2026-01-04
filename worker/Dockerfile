FROM mcr.microsoft.com/dotnet/sdk:7.0-alpine AS build

WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/runtime:7.0-alpine

WORKDIR /app

RUN adduser -D appuser
USER appuser

COPY --from=build --chown=appuser:appuser /app .

CMD ["dotnet", "Worker.dll"]
