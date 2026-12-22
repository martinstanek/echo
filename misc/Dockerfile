FROM mcr.microsoft.com/dotnet/runtime-deps:11.0-noble-chiseled
EXPOSE 80
ENV ASPNETCORE_URLS=http://*:80

WORKDIR /app
COPY . .

ENTRYPOINT ["./Echo.Host"]