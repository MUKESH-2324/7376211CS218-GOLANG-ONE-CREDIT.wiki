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

