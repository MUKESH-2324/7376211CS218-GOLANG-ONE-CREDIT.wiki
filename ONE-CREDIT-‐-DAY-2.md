CODE TO RUN IN LOCALHOST:
```
package main
import (
	"fmt"
	"log"
	"net/http"
)
func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Mukesh")
	})
	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "CSE")
	})
	http.HandleFunc("/reg-number", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376211CS218")
	})
	http.HandleFunc("/favourite-colour", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Black")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
```
OUTPUT:

![Screenshot (26)](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/0d38f836-d00b-43a0-beb9-52207facb156)


DOCKER COMMANDS:

![12](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/2c57c684-6854-4ed4-a3f0-c6b75a083c9b)

![11](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/e348170d-5e14-471e-a5ff-8d2dfdab2c6a)

OUTPUT:

![WhatsApp Image 2024-05-05 at 13](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/c7cae3c4-d174-4e5e-b4c4-bd1ddb3f2086)

DOCKER:
```
# Create build stage based on buster image
FROM golang:1.16-buster AS builder

# Create working directory under /app
WORKDIR /app

# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./

# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./

# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http

# Make sure to expose the port the HTTP server is using
EXPOSE 8080

# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]
```

OUTPUT:
![Screenshot (28)](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/cd0b7b09-c25c-48be-9725-b802c393474f)

![Screenshot (29)](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/ea754393-df23-48fa-89bb-2ffabbdf5688)


DOCKER IMAGES:

![Screenshot (30)](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/40cd47d4-4eb3-424f-bd1e-b1d3134efc0c)

DOCKER:

![Screenshot (31)](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/e13bc553-9761-42ee-a6c9-7d2af4daca8e)

![Screenshot (32)](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/0b941cbd-b97c-4f6d-bafa-352fde45f9e9)

DOCKER HUB IMAGES:

![Screenshot (33)](https://github.com/MUKESH-2324/7376211CS218-GOLANG-ONE-CREDIT/assets/168955058/87dc29b5-d6ef-4b89-898f-b2ee4bf7e0f9)

