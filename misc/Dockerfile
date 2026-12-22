FROM mcr.microsoft.com/dotnet/aspnet:11.0-resolute-chiseled-extra
EXPOSE 80
ENV ASPNETCORE_URLS=http://*:80

WORKDIR /app
COPY . .

ENTRYPOINT ["./Echo.Host"]